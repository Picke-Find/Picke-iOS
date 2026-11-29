# App Store Connect 변경 준비 (1.1.3, 2026-11-29 갱신)

1.1.3 제출 때 반영할 항목과 현재 상태. 앱 업로드 · 심사 제출은 하지 않았다.
`bundle exec fastlane release version:'X.Y.Z'`(사용자 지시 때만)가 `fastlane/metadata`를 업로드하면 메타데이터 항목은 함께 반영된다.

| 항목                      | 이전 값                                                                   | 새 값                                | 상태                                                                                                                         |
| ------------------------- | ------------------------------------------------------------------------- | ------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------- |
| 앱 아이콘                 | 이전 아이콘(왁스 실)                                                      | 적갈색 배경 + 크림색 `PicKé` 필기체  | 새 빌드 업로드 시 반영 (`AppIcon.appiconset/1024*.png`)                                                                      |
| 개인정보처리방침 URL (ko) | `https://www.notion.so/3566effee51c81898de5f91d52ab7391?source=copy_link` | `https://picke.store/privacy-policy` | **ASC 반영 완료** — 1.1.3 편집용 앱 정보(PREPARE_FOR_SUBMISSION)의 ko 현지화. 저장소 값 `metadata/ko/privacy_url.txt`와 같다 |
| 지원 URL                  | 개인정보처리방침 Notion 링크와 같음                                       | **결정 필요**                        | `metadata/ko/support_url.txt`                                                                                                |
| 설명 · 키워드 · 부제      | 변경 없음                                                                 | 변경 없음                            | —                                                                                                                            |

## 근거

- 개인정보처리방침 · 이용약관 URL은 Android 저장소(`SWYP-Find/Picke-Android`)의 `PolicyUrls.kt` 마지막 값
  (`https://picke.store/terms`, `https://picke.store/privacy-policy`, 커밋 `af2739e6`에서 `local.properties`로 이동)과 같다.
  iOS 앱 안 링크(`TermsDocument.urlString` — 약관 동의 시트 · 설정 화면)는 이미 같은 값이라 코드는 바꾸지 않았다.
- `https://picke.store/privacy-policy` 응답 200, 제목 "PicKé 개인정보 처리방침" 확인.
- ASC 반영(2026-11-29): 기존 API 키로 앱 `io.Picke.co`의 1.1.3 편집용 앱 정보 ko 개인정보처리방침 URL 한 필드만 바꾸고 다시 읽어 확인했다.
  판매 중인 1.1.2의 앱 정보(READY_FOR_SALE)는 이전 Notion 링크이며 1.1.3 출시 때 바뀐다.
- 아이콘: Android `presentation/src/main/res/drawable/logo_picke_appicon.xml`(adaptive icon 전경, 배경 `#893825`, inset 없음,
  Android `develop` `20229b57`)을 1024×1024로 직접 렌더링했다. adaptive icon 레이어(108dp) 중 런처 마스크 기준인 가운데 72dp를 정사각형으로 잘라
  (글자는 66dp 안전 영역 안에 있다)
  알파 없는 RGB로 저장했다.

## 결정이 필요한 것

- 지원 URL: 지금은 개인정보처리방침 페이지를 가리킨다. `picke.store/support` · `/contact`는 401이라 쓸 수 없다.
  문의처가 있는 페이지(예: 문의 이메일 `picke.project@gmail.com`을 적은 페이지) URL을 정하면 `support_url.txt`를 바꾼다.
- 설명(`metadata/ko/description.txt`)에 서로 다른 소개문 두 벌이 이어 붙어 있고, 표기가 `PicKé(픽케)`와 `PICKé(피케)`로 섞여 있다.
  바꿀지 정하면 반영한다(이번 PR에서는 손대지 않음).
