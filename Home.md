Welcome to the UltraMix-app wiki!
workflows:
  android_release:
    name: Android Release (APK + AAB)
    max_build_duration: 60
    instance_type: mac_mini_m1
    environment:
      groups:
        # أنشئ هذه المتغيرات في Codemagic > Settings > Environment variables (Project variables)
        # CM_API_BASE : رابط واجهة الـBackend (Cloud Run) مثل https://metafuel-api-xxxxx-ew.a.run.app
        # ANDROID_KEYSTORE     : (اختياري) Keystore بصيغة base64 إذا أردت توقيع تلقائي
        # ANDROID_KEYSTORE_PASSWORD : (اختياري)
        # ANDROID_KEY_ALIAS         : (اختياري)
        # ANDROID_KEY_PASSWORD      : (اختياري)
        - android_release_env
      vars:
        # نسخة Flutter المستقرة
        FLUTTER_VERSION: "stable"
      flutter: $FLUTTER_VERSION
      xcode: latest
      cocoapods: default
    triggering:
      events:
        - push
      branch_patterns:
        - pattern: "main"
          include: true
          source: true
    cache:
      cache_paths:
        - ~/.pub-cache
        - .gradle
        - android/.gradle
    scripts:
      # 1) جلب الاعتماديات
      - name: Flutter pub get
        script: |
          flutter --version
          flutter pub get

      # 2) حقن API_BASE في lib/config.dart بدون تعديل يدوي
      - name: Inject API_BASE into lib/config.dart
        script: |
          echo "Using API_BASE: ${CM_API_BASE}"
          # استبدل السطر الذي يبدأ بـ const String API_BASE
          perl -0777 -pe "s|const String API_BASE = \".*?\";|const String API_BASE = \"${CM_API_BASE}\";|g" -i lib/config.dart
          echo "----- lib/config.dart -----"
          grep -n "API_BASE" lib/config.dart || true

      # 3) بناء AAB (لـ Google Play) + APK (للتثبيت المباشر)
      - name: Build AAB
        script: |
          flutter build appbundle --release
      - name: Build APK
        script: |
          flutter build apk --release

      # 4) (اختياري) توقيع Android تلقائيًا إذا وفّرت keystore كمتغيرات
      # إذا لم تضِف متغيرات التوقيع في Codemagic سيتخطّى هذا القسم تلقائيًا
      - name: Sign APK (optional)
        script: |
          if [ -n "${ANDROID_KEYSTORE}" ]; then
            echo "Keystore detected. Signing APK…"
            echo "${ANDROID_KEYSTORE}" | base64 --decode > keystore.jks
            ${ANDROID_HOME}/build-tools/*/apksigner sign \
              --ks keystore.jks --ks-pass pass:${ANDROID_KEYSTORE_PASSWORD} \
              --ks-key-alias ${ANDROID_KEY_ALIAS} --key-pass pass:${ANDROID_KEY_PASSWORD} \
              build/app/outputs/flutter-apk/app-release.apk
          else
            echo "No keystore vars set. Skipping signing."
          fi

    artifacts:
      - build/app/outputs/flutter-apk/app-release.apk
      - build/app/outputs/bundle/release/*.aab

    publishing:
      email:
        recipients:
          - you@example.com
        notify:
          success: true
          failure: true