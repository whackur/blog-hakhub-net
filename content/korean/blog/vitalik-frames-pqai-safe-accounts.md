---
title: "이더리움 Frames의 양자내성 계정 전환"
meta_title: ""
description: "기존 이더리움 주소를 유지하며 양자내성 키로 바꾸는 EIP-8141의 방식과 Keystore, permit 호환성에 남은 쟁점을 짚습니다."
date: 2027-01-01T00:34:12Z
lastmod: 2027-01-01T00:34:12Z
image: "/images/posts/vitalik-frames-pqai-safe-accounts/cover.webp"
categories: ["Blockchain"]
tags: ["ethereum", "account-abstraction", "post-quantum-cryptography", "eip-8141"]
author: "whackur"
translationKey: "vitalik-frames-pqai-safe-accounts"
draft: false
---
EIP-8141(Frames) 전환안에서는 기존 외부 소유 계정(EOA)의 주소를 유지한 채 양자내성 키로 바꿀 수 있습니다. 지갑은 옛 ECDSA(타원곡선 디지털 서명 알고리즘) 키와 새 leanSPHINCS 키로 각각 서명해 두 서명을 한 거래에 넣고, 전환 뒤에는 새 키가 그 체인의 계정을 제어합니다.

2027-01-01 UTC 기준 Frames는 메인넷에서 쓸 수 없는 초안입니다. 병합된 초안은 키를 계정에 직접 저장하며, 비탈릭 부테린이 2026-12-30 UTC에 소개한 공용 Keystore, 기본 계정의 ERC-1271 지원, 릴레이어용 vouch는 열린 PR #13025에 있습니다. 이 변경안의 채택 여부와 메인넷 활성화 시점은 아직 정해지지 않았습니다. [비탈릭의 스레드](https://x.com/VitalikButerin/status/2138304053960679587) · [EIP-8141 고정본](https://github.com/ethereum/EIPs/blob/13161a65002e280aa3de6bf331b3dd32a3c25258/EIPS/eip-8141.md) · [PR #13025](https://github.com/ethereum/EIPs/pull/13025)

## 거래 안에서 프레임이 하는 일

Frames 거래에는 순서대로 처리할 호출이 들어갑니다. 비탈릭이 PQAI-safe라고 부른 계정 설계에서는 서명 검증과 실행 권한을 나눕니다. 지정한 검증기가 서명을 검사합니다. 계정은 그 결과를 보고 거래를 승인합니다. [프레임 설명](https://x.com/VitalikButerin/status/2138304057341317439) · [EIP-8141 규격](https://github.com/ethereum/EIPs/blob/13161a65002e280aa3de6bf331b3dd32a3c25258/EIPS/eip-8141.md#frame-transaction)

| 프레임 | 하는 일 |
| --- | --- |
| `PROOF` | 격리된 환경에서 서명 같은 증명을 검사하고 검증 결과인 클레임을 남깁니다. |
| `VERIFY` | 클레임 등을 확인해 계정 명의로 실행할 권한이나 수수료를 지불할 권한을 승인합니다. |
| `DEFAULT` | 계정 명의 없이 이더리움 가상 머신(EVM)에서 호출합니다. 계정 배포에 쓸 수 있습니다. |
| `SENDER` | 승인받은 계정 명의로 송금이나 컨트랙트 호출을 실행합니다. |

## 기본 계정과 맞춤 설정

기본 계정은 프로토콜이 정한 코드를 사용합니다. 병합본에서 예약 주소 `DEFAULT_ACCOUNT` 자체에는 코드가 없습니다. 클라이언트가 프레임을 처리할 때 기본 동작을 실행합니다. 기본 계정으로 위임한 뒤에는 등록된 검증기와 키로 거래를 승인합니다. 필요하면 키를 교체하거나 지갑 코드로 위임을 바꿉니다. 비탈릭의 구상에서는 인증에 leanSPHINCS를 쓰면서 실행은 맞춤 지갑에 맡기거나, 맞춤 검증기를 쓰면서 실행은 기본 코드에 맡길 수 있습니다. 거래 구성도 따로 고릅니다. 여러 호출을 묶거나 수수료를 대납하는 기능이 여기에 속합니다. [기본 계정 규격](https://github.com/ethereum/EIPs/blob/13161a65002e280aa3de6bf331b3dd32a3c25258/EIPS/eip-8141.md#default-code) · [인증과 실행을 나눈 설명](https://x.com/VitalikButerin/status/2138304067311227154)

![인증 코드는 leanSPHINCS와 EVM 검증기, 실행 코드는 기본 계정과 맞춤 지갑으로 나눈 도표](/images/posts/vitalik-frames-pqai-safe-accounts/vitalik-default-account.jpg)

그림: Vitalik Buterin, [X](https://x.com/VitalikButerin/status/2138304053960679587)

## 기존 EOA의 주소를 유지하는 전환

스레드의 첫 거래에는 옛 ECDSA 서명과 새 leanSPHINCS 서명을 담은 `PROOF` 프레임이 하나씩 들어갑니다. `VERIFY`가 옛 키의 클레임을 보고 거래를 승인하면 뒤의 호출이 새 키를 Keystore에 등록하고 계정 코드에 `0xef0101 || DEFAULT_ACCOUNT`를 기록합니다. 병합본의 예시는 두 저장 작업을 하나의 `SENDER` 프레임에서 `set-key`로 처리합니다. 위임 표식을 기록하고 계정 자체의 `KEY_SLOT`에 검증기와 공개키를 저장합니다. 다음 거래부터 기본 흐름에는 새 키 증명, 승인, 실행 프레임이 하나씩 들어갑니다. [스레드의 전환 예시](https://x.com/VitalikButerin/status/2138304061967667611) · [병합본의 전환 예시](https://github.com/ethereum/EIPs/blob/13161a65002e280aa3de6bf331b3dd32a3c25258/EIPS/eip-8141.md#example-1d-moving-an-account-without-code-to-a-post-quantum-key)

![옛 키와 새 키가 모두 서명하는 전환 거래와 새 키만 쓰는 다음 거래. 스레드의 설계에서는 첫 거래가 Keystore에 키를 등록하고 위임 표식을 남깁니다.](/images/posts/vitalik-frames-pqai-safe-accounts/vitalik-eoa-upgrade.jpg)

그림: Vitalik Buterin, [X](https://x.com/VitalikButerin/status/2138304061967667611)

부테린은 2026-12-04 UTC 글에서 계정 코드를 설정하는 수단으로 `SETCODEFROM`을 예로 들었습니다. 당시에는 대부분의 사용자가 지원 지갑을 기다렸다가 전환하면 된다고 봤습니다. 지금 비교하는 두 설계는 EIP-7851의 위임 표식을 사용합니다. [초기 전환 구상](https://x.com/VitalikButerin/status/2128671226604495203) · [EIP-7851](https://eips.ethereum.org/EIPS/eip-7851)

부테린은 2026-12-22 UTC 답글에서 전환하면 옛 키가 완전히 꺼진다고 했습니다. 규격에서 꺼지는 것은 **전환한 체인의 프로토콜 권한**입니다. 그 키로 기존 유형의 거래를 보내거나 EIP-7702 위임에 서명하는 권한이 사라집니다. 다른 체인에서 전환하지 않은 같은 주소에는 키의 권한이 남습니다. 같은 체인이라도 secp256k1 클레임을 직접 검사하는 컨트랙트는 여전히 옛 키를 받아들입니다. [비탈릭의 답글](https://x.com/VitalikButerin/status/2135396909913452755) · [병합본의 키 권한 규정](https://github.com/ethereum/EIPs/blob/13161a65002e280aa3de6bf331b3dd32a3c25258/EIPS/eip-8141.md#keyed-accounts)

## 처음부터 양자내성 키를 쓰는 계정

이 신규 기본 계정 예시에서는 처음부터 ECDSA 키를 쓰지 않습니다. 고정 배포 코드(initcode)에 기본 계정 주소, 검증기 주소, 새 공개키를 넣습니다. 이 코드로 배포 전에 계정 주소를 계산합니다. 도표와 PR #13025에서는 같은 `DEFAULT` 프레임에서 EIP-7997 팩토리로 계정을 배포하고, 배포 코드가 Keystore에 키를 등록합니다. 병합본의 배포 코드 예시는 키를 새 계정의 `KEY_SLOT`에 쓰고 EIP-7851의 `SETSELFDELEGATE`로 기본 코드를 지정합니다. 부테린은 같은 배포 규칙을 따르는 Frames 호환 체인에서 같은 주소를 계산할 수 있다고 설명했습니다. [신규 계정 도표 설명](https://x.com/VitalikButerin/status/2138304064673005839) · [병합본의 주소 도출 예시](https://github.com/ethereum/EIPs/blob/13161a65002e280aa3de6bf331b3dd32a3c25258/EIPS/eip-8141.md#delegating-to-the-default-code) · [EIP-7851](https://eips.ethereum.org/EIPS/eip-7851)

![기본 코드와 검증기 주소, 양자내성 공개키로 새 주소를 정하고 첫 거래에서 배포하는 스레드의 설계](/images/posts/vitalik-frames-pqai-safe-accounts/vitalik-new-account.jpg)

그림: Vitalik Buterin, [X](https://x.com/VitalikButerin/status/2138304064673005839)

## 맞춤 계정과 재위임

부테린은 2-of-3 다중서명을 맞춤 계정의 예로 들었습니다. leanSPHINCS, SLH-DSA, ML-DSA를 쓰는 키가 하나씩 있고 그중 두 키의 서명으로 승인합니다. 기본 계정과 마찬가지로 `PROOF`, `VERIFY`, `SENDER` 프레임을 쓰며 첫 거래에만 계정을 배포하고 서명자를 저장하는 `DEFAULT` 프레임이 추가됩니다. 맞춤 지갑 코드는 `VERIFY`에서 검증 결과를 확인해 거래를 승인합니다. 도표 속 지갑은 계정 자체에 서명자를 저장하며 공용 Keystore도 선택지로 제시됩니다. 병합본이 기본 계정에 정한 `KEY_SLOT`은 맞춤 지갑의 저장 방식을 정하지 않습니다. 부테린은 자체 배포기를 쓰면 첫 배포를 공개 멤풀 밖에서 처리해야 할 수 있다고 설명했습니다. [맞춤 계정 예시](https://x.com/VitalikButerin/status/2138304069957779495) · [병합본의 공개 멤풀 범위](https://github.com/ethereum/EIPs/blob/13161a65002e280aa3de6bf331b3dd32a3c25258/EIPS/eip-8141.md#public-mempool-scope)

![첫 거래의 DEFAULT 프레임은 계정을 배포하고, 맞춤 지갑은 첫 거래와 후속 거래 모두에서 등록된 서명자 세 명 중 두 명의 서명 증명을 확인해 거래를 승인합니다.](/images/posts/vitalik-frames-pqai-safe-accounts/vitalik-custom-account.jpg)

그림: Vitalik Buterin, [X](https://x.com/VitalikButerin/status/2138304069957779495)

2026-12-22 15:29 UTC에 pcaversaccio는 맞춤 지갑에 위임하면 특정 구현에 묶일 수 있다고 지적했습니다. 프로토콜이 독립적인 재위임 경로를 보장하지 않기 때문입니다. 부테린은 2026-12-23 UTC 답글에서 프로토콜이 단일 키로 언제든 위임을 취소하게 하면 모든 계정에 우회 권한이 생긴다고 답했습니다. 재위임 조건은 지갑의 EVM 코드에 두자는 입장입니다. 병합본에서도 지갑에 재위임을 실행할 경로가 없으면 위임을 바꿀 수 없습니다. [pcaversaccio의 지적](https://x.com/pcaversaccio/status/2135397353213530426) · [비탈릭의 답변](https://x.com/VitalikButerin/status/2135664002202300742) · [병합본의 위임 후 동작](https://github.com/ethereum/EIPs/blob/13161a65002e280aa3de6bf331b3dd32a3c25258/EIPS/eip-8141.md#accounts-after-set-delegate)

## 오프체인 permit과 거래 안의 vouch

`permit`은 사용자가 오프체인에서 서명하고 릴레이어가 그 서명을 제출해 온체인 권한을 얻는 방식입니다. 오래된 컨트랙트 중에는 `ecRecover`로만 서명을 확인하는 곳이 있습니다. ERC-1271을 쓰는 경로는 계정 컨트랙트에 직접 서명이 유효한지 묻습니다. 스레드와 PR #13025에서는 기본 계정이 ERC-1271에 응답합니다. PR의 기본 계정은 자체 `SENDER` 프레임에서 특정 해시를 보증(vouch)할 수 있고, 릴레이어도 계정이 승인한 보증 호출을 제출할 수 있습니다. 릴레이어 경로가 기존 컨트랙트에서 동작하려면 컨트랙트가 더미 서명 입력을 그대로 `ecRecover`에 전달해야 합니다. PR은 `ecRecover`가 더미 서명 입력을 받을 수 있도록 바뀐다는 전제입니다. 이 더미 입력으로 `ecRecover`를 호출하면, 계정이 같은 거래에서 앞서 해당 해시를 보증한 경우 계정 주소를 반환합니다. [permit 스레드](https://x.com/VitalikButerin/status/2138304072730157096) · [PR #13025](https://github.com/ethereum/EIPs/pull/13025)

![릴레이어가 기본 계정에 vouch를 제출해 DAI의 permit을 호출하는 경로와 맞춤 지갑이 Permit2에 ERC-1271로 응답하는 경로](/images/posts/vitalik-frames-pqai-safe-accounts/vitalik-permit-vouch.jpg)

그림: Vitalik Buterin, [X](https://x.com/VitalikButerin/status/2138304072730157096)

병합본에서는 기본 계정 자신이 `SENDER` 프레임에서 보증을 기록합니다. 이 경로가 참조하는 EIP-8565 고정본은 주소 복구에 성공한 서명을 전제로 합니다. 복구한 주소가 EIP-8151의 계정 코드 검사를 통과하지 못하면, EIP-8565도 활성화돼 있고 같은 거래에서 정확히 그 입력에 대한 유효한 보증을 미리 기록한 경우에만 `ecRecover`가 주소를 반환합니다. 도표의 릴레이어 호출과 PR의 더미 서명 경로는 이 동작과 다릅니다. EIP-8151이 활성화되지 않으면 코드 검사로 옛 서명을 차단하는 효과도 없습니다. [병합본의 vouch 규격](https://github.com/ethereum/EIPs/blob/13161a65002e280aa3de6bf331b3dd32a3c25258/EIPS/eip-8141.md#vouch-operation) · [EIP-8565 고정본](https://github.com/ethereum/EIPs/blob/13161a65002e280aa3de6bf331b3dd32a3c25258/EIPS/eip-8565.md#ecrecover) · [EIP-8151 고정본](https://github.com/ethereum/EIPs/blob/13161a65002e280aa3de6bf331b3dd32a3c25258/EIPS/eip-8151.md#backwards-compatibility)

## 스레드와 병합 초안의 차이

EIP-8571은 공용 Keystore를 제안합니다. 2027-01-01 UTC 기준 작업 중인 초안입니다. PR #13025에는 Keystore 주소가 `TBD`로 남아 있습니다. [EIP-8571 고정본](https://github.com/ethereum/EIPs/blob/13161a65002e280aa3de6bf331b3dd32a3c25258/EIPS/eip-8571.md) · [EIP-8141 고정본](https://github.com/ethereum/EIPs/blob/13161a65002e280aa3de6bf331b3dd32a3c25258/EIPS/eip-8141.md#default-code) · [PR #13025](https://github.com/ethereum/EIPs/pull/13025)

| 항목 | 스레드와 열린 PR #13025 | 병합된 EIP-8141 초안 |
| --- | --- | --- |
| 키 저장과 등록 | 공용 Keystore에 등록한 뒤 위임. PR은 기본 코드에서 `set-key`를 제거 | 기본 코드의 `set-key`가 계정 자체의 `KEY_SLOT`에 저장 |
| 기본 계정 호환성 | ERC-1271 서명 확인 및 ERC-721·ERC-1155 수신 훅에 응답 | 해당 인터페이스 미지원. 일반 메시지 호출은 빈 코드를 실행 |
| 기본 계정의 vouch | 계정 자체의 `SENDER` 프레임에서 기록. 릴레이어도 계정이 승인한 호출을 제출 가능 | 계정 자신의 `SENDER` 프레임에서 기록 |

## 비공개 계정 추상화

부테린이 2026-12-22 UTC에 소개한 비공개 계정 추상화(AA)는 인증 정책을 한곳에 둡니다. 여러 계정과 호환 프라이버시 프로토콜의 노트가 같은 정책을 따르는 구상입니다. 계정은 영지식 증명으로 현재 정책과 서명의 유효성을 확인합니다. 같은 정책을 쓰는 계정이나 노트의 연결을 공개하지 않고 한 번에 키를 바꾸는 것이 목표입니다. 설계는 EIP-8288과 최근 상태 루트를 참조하는 장치를 전제로 합니다. 관련 ERC는 열린 PR #2413에 있습니다. [비공개 AA 소개](https://x.com/VitalikButerin/status/2135383223748407527) · [설계 글](https://ethresear.ch/t/private-account-abstraction/26517) · [ERC PR #2413](https://github.com/ethereum/ERCs/pull/2413)

![사용자 계정 하나가 솔트와 경로를 해시해 커밋먼트를 만들고, 그 경로가 정책 저장소의 정책 해시를 가리키는 도표](/images/posts/vitalik-frames-pqai-safe-accounts/vitalik-private-aa.jpg)

그림: Vitalik Buterin, [X](https://x.com/VitalikButerin/status/2135383223748407527)

## EVM 검증기와 EIP-8288

검증기 저장소는 2026-12-30에 ML-DSA-65와 SLH-DSA-SHA2-128s 검증기를 이더리움 메인넷에 배포했다고 기록합니다. 저장소가 제시한 검증 실행 비용은 ML-DSA-65가 약 48만 9천 가스, SLH-DSA-SHA2-128s가 50만~53만 가스입니다. 두 구현 모두 공식 감사를 받기 전입니다. 이 컨트랙트의 배포와 Frames의 메인넷 활성화는 별개입니다. [검증기 저장소](https://github.com/nconsigny/evm-pq-verifiers#on-ethereum-mainnet)

EIP-8288 초안은 여러 서명과 증명을 재귀 STARK(확장 가능한 투명 지식 논증)로 집계하는 방식을 제안합니다. 부테린은 EVM 검증기를 임시 수단으로 봤습니다. EIP-8288이 6개월 안에 나오기를 기대하며 leanPCS STARK로 감싸면 서명 방식과 관계없이 2만~4만 가스에 검증할 수 있다고 전망했습니다. [EIP-8288 고정본](https://github.com/ethereum/EIPs/blob/13161a65002e280aa3de6bf331b3dd32a3c25258/EIPS/eip-8288.md) · [비탈릭의 전망](https://x.com/VitalikButerin/status/2138306835966754872)

## 일정과 전환 전 확인할 점

2026-12-29 UTC 개발자 회의가 잡은 Bogotá 목표는 2027년 1분기 말에서 2분기 초입니다. 규격은 2027년 1월 16~18일 상호운용 행사까지 동결하는 것이 목표입니다. 이더리움 공식 업데이트에 따르면 `hegota-devnet-1`은 2026-12-29 15:01 UTC에 가동됐으며 Frame 거래, `VOUCH` 명령, 양자내성 키 등록을 시험합니다. 같은 회의에서 Izar는 합의 레이어 전용으로 앞당겨졌습니다. 부테린이 비공개 AA 글에서 쓴 I*는 이후 포크를 가리키는 표기이며 EIP-8288의 적용일은 아직 정해지지 않았습니다. [개발자 회의 요약](https://raw.githubusercontent.com/ethereum/pm/master/.github/ACDbot/artifacts/acde/2026-12-29_252/tldr.json) · [이더리움 양자내성 업데이트](https://pq.ethereum.org/updates/) · [비공개 AA 소개](https://x.com/VitalikButerin/status/2135383223748407527)

병합본에서는 기본 계정에 저장된 유일한 키를 잃으면 계정 제어권을 잃습니다. PR #13025에서는 Keystore에 등록된 키 중 거래를 승인할 수 있는 키를 모두 잃었을 때 제어권을 잃습니다. 두 경우 모두 옛 ECDSA 키로는 계정을 복구할 수 없습니다. 일반형 leanSPHINCS 키에는 서명 요청 130,687회 한도가 있습니다. 프로토콜과 검증기는 이 한도를 강제하지 않으므로 지갑이 모든 기기의 요청을 합산해 관리합니다. 같은 요청을 반복하거나 서명을 반환하지 못한 경우도 세고, 한도에 닿기 전에 키를 바꿔야 합니다. 같은 주소를 계속 쓰더라도 다른 체인의 키 권한과 기존 앱의 서명 확인 방식은 각각 확인해야 합니다. [병합본의 계정 안전 조건](https://github.com/ethereum/EIPs/blob/13161a65002e280aa3de6bf331b3dd32a3c25258/EIPS/eip-8141.md#keyed-accounts) · [leanSPHINCS 요청 한도](https://github.com/ethereum/EIPs/blob/13161a65002e280aa3de6bf331b3dd32a3c25258/EIPS/eip-8141.md#leansphincs-signature-limit)

## 함께 보면 좋을 자료

- 현재 서명 체계의 양자 위험과 전환 배경을 다룬 글입니다. [비트코인과 이더리움의 양자 컴퓨터 위험](/blog/bitcoin-ethereum-quantum-computing-risk/)
- 거래 한 건 동안 실행 코드를 빌리는 별도 제안입니다. [Borrowing code for one transaction](https://ethresear.ch/t/borrowing-code-for-one-transaction/26534)

## 참고 자료

아래 자료의 상태 확인일은 2027-01-01 UTC입니다.

도표 6장은 원본 그대로 인용했으며 저작권은 원저작자에게 있습니다. 게시물에는 별도 라이선스 표시가 없습니다.

- [Vitalik Buterin의 Frames 계정 전환 스레드](https://x.com/VitalikButerin/status/2138304053960679587) · [2026-12-04 UTC 초기 전환 구상](https://x.com/VitalikButerin/status/2128671226604495203)
- [병합된 EIP-8141 고정본](https://github.com/ethereum/EIPs/blob/13161a65002e280aa3de6bf331b3dd32a3c25258/EIPS/eip-8141.md) · [열린 PR #13025](https://github.com/ethereum/EIPs/pull/13025) · [EIP-8571](https://github.com/ethereum/EIPs/blob/13161a65002e280aa3de6bf331b3dd32a3c25258/EIPS/eip-8571.md)
- [EIP-7851](https://eips.ethereum.org/EIPS/eip-7851) · [EIP-8151 고정본](https://github.com/ethereum/EIPs/blob/13161a65002e280aa3de6bf331b3dd32a3c25258/EIPS/eip-8151.md) · [EIP-8565 고정본](https://github.com/ethereum/EIPs/blob/13161a65002e280aa3de6bf331b3dd32a3c25258/EIPS/eip-8565.md)
- [비공개 AA 설계](https://ethresear.ch/t/private-account-abstraction/26517) · [ERC PR #2413](https://github.com/ethereum/ERCs/pull/2413) · [재위임 논쟁](https://x.com/VitalikButerin/status/2135664002202300742)
- [EIP-8288 고정본](https://github.com/ethereum/EIPs/blob/13161a65002e280aa3de6bf331b3dd32a3c25258/EIPS/eip-8288.md) · [EVM 검증기 저장소](https://github.com/nconsigny/evm-pq-verifiers) · [개발자 회의 요약](https://raw.githubusercontent.com/ethereum/pm/master/.github/ACDbot/artifacts/acde/2026-12-29_252/tldr.json)
