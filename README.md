# fit-mobile

모바일 앱 리포지토리 — iOS Universal App (iPhone + iPad) 및 Android App

## 구조

```
fit-mobile/
├── ios/                  # iOS Universal App (SwiftUI)
│   └── FitApp/           # Xcode 프로젝트
├── android/              # Android App (Jetpack Compose)
│   └── app/
├── docs/                 # 모바일 API 계약 문서
└── README.md
```

## iOS

- **Swift 6.1**, Xcode 16.4+
- 최소 배포 타겟: iOS 17.0 (iPhone + iPad 동시 지원)
- UI: SwiftUI (adaptive layout)
- 단일 Xcode 프로젝트, 단일 타깃, 단일 바이너리

## Android

- **Kotlin 2.1.x**
- Android Gradle Plugin 8.11.x
- Jetpack Compose BOM 2025.06.01
- 최소 SDK: 26 (Android 8.0)
- 타겟 SDK: 35 (Android 15)
- 네트워크: Retrofit 2.11.x + OkHttp 4.12.x

## 배포

- 앱스토어 / 플레이스토어 릴리즈 파이프라인 분리 운영
- 서버 배포 대상 아님

## API Base URL

- Production: `https://fit-system.net/api`
- Development: (환경 설정에 따라 변경)
