Last updated: 2026-12-06

# مكتبة ha_garmin للغة APL

مكتبة ha_garmin للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `ha_garmin`.

## التثبيت

```
عمار مكتبة تحميل ha_garmin
```

أو من داخل مشروعك:

```apl
استورد ha_garmin
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `ha_garmin`، فلازم تكون متسطبة:

```
pip install ha-garmin
```

## الكلمات اللي بتضيفها

**247 عنصراً عربياً** (الدوال: 126، الثوابت: 121).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `ها_جارمين_اوث_توكين_ملف_مسار` | `ha_garmin.auth.token_file_path` | دالة |
| `ها_جارمين_اوث_جارمين_اوث` | `ha_garmin.auth.GarminAuth` | دالة |
| `ها_جارمين_اوث_جارمين_اوث_جلب_ابي_هيديرس` | `ha_garmin.auth.GarminAuth.get_api_headers` | دالة |
| `ها_جارمين_اوث_جارمين_اوث_حمّل_سيسيون` | `ha_garmin.auth.GarminAuth.load_session` | دالة |
| `ها_جارمين_اوث_جارمين_اوث_ريفريش_سيسيون` | `ha_garmin.auth.GarminAuth.refresh_session` | دالة |
| `ها_جارمين_اوث_جارمين_اوث_ريفريش_يف_يكسبيرينج` | `ha_garmin.auth.GarminAuth.refresh_if_expiring` | دالة |
| `ها_جارمين_اوث_جارمين_اوث_ساف_سيسيون` | `ha_garmin.auth.GarminAuth.save_session` | دالة |
| `ها_جارمين_اوث_جارمين_اوث_كانسيل_مفا` | `ha_garmin.auth.GarminAuth.cancel_mfa` | دالة |
| `ها_جارمين_اوث_جارمين_اوث_كومبليت_مفا` | `ha_garmin.auth.GarminAuth.complete_mfa` | دالة |
| `ها_جارمين_اوث_جارمين_اوث_لوجاوت` | `ha_garmin.auth.GarminAuth.logout` | دالة |
| `ها_جارمين_اوث_جارمين_اوث_لوجين` | `ha_garmin.auth.GarminAuth.login` | دالة |
| `ها_جارمين_اوث_جارمين_اوث_لوجين_ويث_ستراتيجي` | `ha_garmin.auth.GarminAuth.login_with_strategy` | دالة |
| `ها_جارمين_فيت_فيت` | `ha_garmin.fit.Fit` | دالة |
| `ها_جارمين_فيت_فيت_أساس_نوع` | `ha_garmin.fit.FitBaseType` | دالة |
| `ها_جارمين_فيت_فيت_أساس_نوع_باك` | `ha_garmin.fit.FitBaseType.pack` | دالة |
| `ها_جارمين_فيت_فيت_أساس_نوع_جلب_فورمات` | `ha_garmin.fit.FitBaseType.get_format` | دالة |
| `ها_جارمين_فيت_فيت_ينكودير` | `ha_garmin.fit.FitEncoder` | دالة |
| `ها_جارمين_فيت_فيت_ينكودير_اكتب_ديفيك_معلومات` | `ha_garmin.fit.FitEncoder.write_device_info` | دالة |
| `ها_جارمين_فيت_فيت_ينكودير_اكتب_ملف_كريتور` | `ha_garmin.fit.FitEncoder.write_file_creator` | دالة |
| `ها_جارمين_فيت_فيت_ينكودير_اكتب_ملف_معلومات` | `ha_garmin.fit.FitEncoder.write_file_info` | دالة |
| `ها_جارمين_فيت_فيت_ينكودير_اكتب_هيدير` | `ha_garmin.fit.FitEncoder.write_header` | دالة |
| `ها_جارمين_فيت_فيت_ينكودير_تيميستامب` | `ha_garmin.fit.FitEncoder.timestamp` | دالة |
| `ها_جارمين_فيت_فيت_ينكودير_جلب_حجم` | `ha_garmin.fit.FitEncoder.get_size` | دالة |
| `ها_جارمين_فيت_فيت_ينكودير_جيتفالوي` | `ha_garmin.fit.FitEncoder.getvalue` | دالة |
| `ها_جارمين_فيت_فيت_ينكودير_ريكورد_هيدير` | `ha_garmin.fit.FitEncoder.record_header` | دالة |
| `ها_جارمين_فيت_فيت_ينكودير_فينيش` | `ha_garmin.fit.FitEncoder.finish` | دالة |
| `ها_جارمين_فيت_فيت_ينكودير_كرك` | `ha_garmin.fit.FitEncoder.crc` | دالة |
| `ها_جارمين_فيت_فيت_ينكودير_ويغت` | `ha_garmin.fit.FitEncoderWeight` | دالة |
| `ها_جارمين_فيت_فيت_ينكودير_ويغت_اكتب_ويغت_سكال` | `ha_garmin.fit.FitEncoderWeight.write_weight_scale` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت` | `ha_garmin.client.GarminClient` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_أضف_بودي_كومبوسيتيون` | `ha_garmin.client.GarminClient.add_body_composition` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_أضف_جير_إلى_اكتيفيتي` | `ha_garmin.client.GarminClient.add_gear_to_activity` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_أضف_دوجس_إلى_اكتيفيتي` | `ha_garmin.client.GarminClient.add_dogs_to_activity` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_أضف_نوتريتيون_سجل` | `ha_garmin.client.GarminClient.add_nutrition_log` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_أغلق` | `ha_garmin.client.GarminClient.close` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_إنشاء_اكتيفيتي` | `ha_garmin.client.GarminClient.create_activity` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_إنشاء_وركاوت` | `ha_garmin.client.GarminClient.create_workout` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_احذف_دوجس_فروم_اكتيفيتي` | `ha_garmin.client.GarminClient.remove_dogs_from_activity` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_احذف_وركاوت` | `ha_garmin.client.GarminClient.delete_workout` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_تودي` | `ha_garmin.client.GarminClient.today` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_جلب_ادابتيف_ترينينج_بلان_حسب_يد` | `ha_garmin.client.GarminClient.get_adaptive_training_plan_by_id` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_جلب_اكتيفيتي` | `ha_garmin.client.GarminClient.get_activity` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_جلب_اكتيفيتي_ديتيلس` | `ha_garmin.client.GarminClient.get_activity_details` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_جلب_اكتيفيتي_كونيكت_يق_ديسبلي_معلومات` | `ha_garmin.client.GarminClient.get_activity_connect_iq_display_info` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_جلب_اكتيفيتي_هر_ين_تيميزونيس` | `ha_garmin.client.GarminClient.get_activity_hr_in_timezones` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_جلب_اكتيفيتيس` | `ha_garmin.client.GarminClient.get_activities` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_جلب_بلود_بريسور` | `ha_garmin.client.GarminClient.get_blood_pressure` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_جلب_بودي_كومبوسيتيون` | `ha_garmin.client.GarminClient.get_body_composition` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_جلب_بوير_إلى_ويغت` | `ha_garmin.client.GarminClient.get_power_to_weight` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_جلب_ترينينج_بلانس` | `ha_garmin.client.GarminClient.get_training_plans` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_جلب_ترينينج_ريدينيس` | `ha_garmin.client.GarminClient.get_training_readiness` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_جلب_ترينينج_ستاتوس` | `ha_garmin.client.GarminClient.get_training_status` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_جلب_جولس` | `ha_garmin.client.GarminClient.get_goals` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_جلب_جير_ديتيلس` | `ha_garmin.client.GarminClient.get_gear_details` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_جلب_جير_ديفاولتس` | `ha_garmin.client.GarminClient.get_gear_defaults` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_جلب_جير_قائمة` | `ha_garmin.client.GarminClient.get_gear_list` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_جلب_دوجس` | `ha_garmin.client.GarminClient.get_dogs` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_جلب_ديفيسيس` | `ha_garmin.client.GarminClient.get_devices` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_جلب_ديفيك_آخر_وسيد` | `ha_garmin.client.GarminClient.get_device_last_used` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_جلب_ديفيك_الارمس` | `ha_garmin.client.GarminClient.get_device_alarms` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_جلب_ديفيك_سولار_بيانات` | `ha_garmin.client.GarminClient.get_device_solar_data` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_جلب_ديفيك_سيتينجس` | `ha_garmin.client.GarminClient.get_device_settings` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_جلب_ديلي_ستيبس` | `ha_garmin.client.GarminClient.get_daily_steps` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_جلب_ديلي_سوماري` | `ha_garmin.client.GarminClient.get_daily_summary` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_جلب_ديلي_هيرت_معدل` | `ha_garmin.client.GarminClient.get_daily_heart_rate` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_جلب_ستشيدوليد_وركاوتس` | `ha_garmin.client.GarminClient.get_scheduled_workouts` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_جلب_سينسورس` | `ha_garmin.client.GarminClient.get_sensors` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_جلب_فيتنيس_اج` | `ha_garmin.client.GarminClient.get_fitness_age` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_جلب_لاتيست_هيرت_معدل` | `ha_garmin.client.GarminClient.get_latest_heart_rate` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_جلب_لاكتات_ثريشولد` | `ha_garmin.client.GarminClient.get_lactate_threshold` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_جلب_ليفيتيم_توتالس` | `ha_garmin.client.GarminClient.get_lifetime_totals` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_جلب_مورنينج_ترينينج_ريدينيس` | `ha_garmin.client.GarminClient.get_morning_training_readiness` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_جلب_مينستروال_بيانات` | `ha_garmin.client.GarminClient.get_menstrual_data` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_جلب_مينستروال_كاليندار` | `ha_garmin.client.GarminClient.get_menstrual_calendar` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_جلب_نوتريتيون_سجل` | `ha_garmin.client.GarminClient.get_nutrition_log` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_جلب_هيدراتيون_بيانات` | `ha_garmin.client.GarminClient.get_hydration_data` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_جلب_هيل_سكور` | `ha_garmin.client.GarminClient.get_hill_score` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_جلب_وبكومينج_يفينتس` | `ha_garmin.client.GarminClient.get_upcoming_events` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_جلب_وركاوت` | `ha_garmin.client.GarminClient.get_workout` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_جلب_وركاوتس` | `ha_garmin.client.GarminClient.get_workouts` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_جلب_وسير_بروفيل` | `ha_garmin.client.GarminClient.get_user_profile` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_جلب_وسير_سيتينجس` | `ha_garmin.client.GarminClient.get_user_settings` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_جلب_يرنيد_بادجيس` | `ha_garmin.client.GarminClient.get_earned_badges` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_جلب_يندورانك_سكور` | `ha_garmin.client.GarminClient.get_endurance_score` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_حدّث_وركاوت` | `ha_garmin.client.GarminClient.update_workout` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_دونلود_اكتيفيتي` | `ha_garmin.client.GarminClient.download_activity` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_ستشيدول_وركاوت` | `ha_garmin.client.GarminClient.schedule_workout` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_ضبط_اكتيف_جير` | `ha_garmin.client.GarminClient.set_active_gear` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_ضبط_اكتيفيتي_دوجس` | `ha_garmin.client.GarminClient.set_activity_dogs` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_ضبط_بلود_بريسور` | `ha_garmin.client.GarminClient.set_blood_pressure` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_ضبط_هيدراتيون` | `ha_garmin.client.GarminClient.set_hydration` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_فيتش_اكتيفيتي_بيانات` | `ha_garmin.client.GarminClient.fetch_activity_data` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_فيتش_بلود_بريسور_بيانات` | `ha_garmin.client.GarminClient.fetch_blood_pressure_data` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_فيتش_بودي_بيانات` | `ha_garmin.client.GarminClient.fetch_body_data` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_فيتش_ترينينج_بيانات` | `ha_garmin.client.GarminClient.fetch_training_data` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_فيتش_جولس_بيانات` | `ha_garmin.client.GarminClient.fetch_goals_data` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_فيتش_جير_بيانات` | `ha_garmin.client.GarminClient.fetch_gear_data` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_فيتش_كور_بيانات` | `ha_garmin.client.GarminClient.fetch_core_data` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_فيتش_مينستروال_بيانات` | `ha_garmin.client.GarminClient.fetch_menstrual_data` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_فيتش_نوتريتيون_بيانات` | `ha_garmin.client.GarminClient.fetch_nutrition_data` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_نو` | `ha_garmin.client.GarminClient.now` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_وبلود_اكتيفيتي` | `ha_garmin.client.GarminClient.upload_activity` | دالة |
| `ها_جارمين_كلينت_جارمين_كلينت_ونستشيدول_وركاوت` | `ha_garmin.client.GarminClient.unschedule_workout` | دالة |
| `ها_جارمين_موديلس_اوث_نتيجة` | `ha_garmin.models.AuthResult` | دالة |
| `ها_جارمين_موديلس_جارمين_موديل` | `ha_garmin.models.GarminModel` | دالة |
| `ها_جارمين_موديلس_وسير_بروفيل` | `ha_garmin.models.UserProfile` | دالة |
| `ها_جارمين_هتب_ابي_ترانسبورت` | `ha_garmin.http.ApiTransport` | دالة |
| `ها_جارمين_هتب_ابي_ترانسبورت_أغلق` | `ha_garmin.http.ApiTransport.close` | دالة |
| `ها_جارمين_هتب_ابي_ترانسبورت_ريكويست` | `ha_garmin.http.ApiTransport.request` | دالة |
| `ها_جارمين_هتب_ترانسبورت_خطأ` | `ha_garmin.http.transport_error` | دالة |
| `ها_جارمين_هتب_سيرت_فيريفيكاتيون_فيلور` | `ha_garmin.http.cert_verification_failure` | دالة |
| `ها_جارمين_هتب_لوجين_سيسيون` | `ha_garmin.http.LoginSession` | دالة |
| `ها_جارمين_هتب_لوجين_سيسيون_أغلق` | `ha_garmin.http.LoginSession.close` | دالة |
| `ها_جارمين_هتب_لوجين_سيسيون_بوست` | `ha_garmin.http.LoginSession.post` | دالة |
| `ها_جارمين_هتب_لوجين_سيسيون_جلب` | `ha_garmin.http.LoginSession.get` | دالة |
| `ها_جارمين_هتب_لوجين_سيسيون_ريكويست` | `ha_garmin.http.LoginSession.request` | دالة |
| `ها_جارمين_هتب_هتب_ريسبونس` | `ha_garmin.http.HttpResponse` | دالة |
| `ها_جارمين_هتب_هتب_ريسبونس_جسون` | `ha_garmin.http.HttpResponse.json` | دالة |
| `ها_جارمين_هتب_يمبيرسوناتيد_ريكويست` | `ha_garmin.http.impersonated_request` | دالة |
| `ها_جارمين_يكسيبتيونس_جارمين_API_خطأ` | `ha_garmin.exceptions.GarminAPIError` | دالة |
| `ها_جارمين_يكسيبتيونس_جارمين_MFA_ريكويريد` | `ha_garmin.exceptions.GarminMFARequired` | دالة |
| `ها_جارمين_يكسيبتيونس_جارمين_TLS_خطأ` | `ha_garmin.exceptions.GarminTLSError` | دالة |
| `ها_جارمين_يكسيبتيونس_جارمين_اوث_خطأ` | `ha_garmin.exceptions.GarminAuthError` | دالة |
| `ها_جارمين_يكسيبتيونس_جارمين_كونيكت_خطأ` | `ha_garmin.exceptions.GarminConnectError` | دالة |
| `ها_جارمين_يكسيبتيونس_جارمين_كونيكتيون_خطأ` | `ha_garmin.exceptions.GarminConnectionError` | دالة |
| `ها_جارمين_يكسيبتيونس_جارمين_معدل_حد_خطأ` | `ha_garmin.exceptions.GarminRateLimitError` | دالة |
| `ها_جارمين_اوث_DI_GRANT_TYPE` | `ha_garmin.auth.DI_GRANT_TYPE` | ثابت |
| `ها_جارمين_اوث_HAS_UA_GEN` | `ha_garmin.auth.HAS_UA_GEN` | ثابت |
| `ها_جارمين_اوث_IOS_LOGIN_UA` | `ha_garmin.auth.IOS_LOGIN_UA` | ثابت |
| `ها_جارمين_اوث_IOS_SSO_كلينت_ID` | `ha_garmin.auth.IOS_SSO_CLIENT_ID` | ثابت |
| `ها_جارمين_اوث_IOS_سيرفيك_URL` | `ha_garmin.auth.IOS_SERVICE_URL` | ثابت |
| `ها_جارمين_اوث_LOGIN_DELAY_MAX_S` | `ha_garmin.auth.LOGIN_DELAY_MAX_S` | ثابت |
| `ها_جارمين_اوث_LOGIN_DELAY_MIN_S` | `ha_garmin.auth.LOGIN_DELAY_MIN_S` | ثابت |
| `ها_جارمين_اوث_بورتال_SSO_كلينت_ID` | `ha_garmin.auth.PORTAL_SSO_CLIENT_ID` | ثابت |
| `ها_جارمين_اوث_ديسكتوب_USER_AGENT` | `ha_garmin.auth.DESKTOP_USER_AGENT` | ثابت |
| `ها_جارمين_اوث_موبيل_DELAY_MAX_S` | `ha_garmin.auth.MOBILE_DELAY_MAX_S` | ثابت |
| `ها_جارمين_اوث_موبيل_DELAY_MIN_S` | `ha_garmin.auth.MOBILE_DELAY_MIN_S` | ثابت |
| `ها_جارمين_اوث_ناتيف_API_USER_AGENT` | `ha_garmin.auth.NATIVE_API_USER_AGENT` | ثابت |
| `ها_جارمين_اوث_ناتيف_X_جارمين_USER_AGENT` | `ha_garmin.auth.NATIVE_X_GARMIN_USER_AGENT` | ثابت |
| `ها_جارمين_اوث_ويدجيت_DELAY_MAX_S` | `ha_garmin.auth.WIDGET_DELAY_MAX_S` | ثابت |
| `ها_جارمين_اوث_ويدجيت_DELAY_MIN_S` | `ha_garmin.auth.WIDGET_DELAY_MIN_S` | ثابت |
| `ها_جارمين_فيت_فيت_هيدير_SIZE` | `ha_garmin.fit.Fit.HEADER_SIZE` | ثابت |
| `ها_جارمين_فيت_فيت_ينكودير_FILE_TYPE` | `ha_garmin.fit.FitEncoder.FILE_TYPE` | ثابت |
| `ها_جارمين_فيت_فيت_ينكودير_LMSG_TYPE_FILE_INFO` | `ha_garmin.fit.FitEncoder.LMSG_TYPE_FILE_INFO` | ثابت |
| `ها_جارمين_فيت_فيت_ينكودير_LMSG_TYPE_FILE_كريتور` | `ha_garmin.fit.FitEncoder.LMSG_TYPE_FILE_CREATOR` | ثابت |
| `ها_جارمين_فيت_فيت_ينكودير_LMSG_TYPE_ديفيك_INFO` | `ha_garmin.fit.FitEncoder.LMSG_TYPE_DEVICE_INFO` | ثابت |
| `ها_جارمين_فيت_فيت_ينكودير_ويغت_LMSG_TYPE_ويغت_SCALE` | `ha_garmin.fit.FitEncoderWeight.LMSG_TYPE_WEIGHT_SCALE` | ثابت |
| `ها_جارمين_كلينت_BLOOD_بريسور_SET_URL` | `ha_garmin.client.BLOOD_PRESSURE_SET_URL` | ثابت |
| `ها_جارمين_كلينت_BLOOD_بريسور_URL` | `ha_garmin.client.BLOOD_PRESSURE_URL` | ثابت |
| `ها_جارمين_كلينت_BODY_كومبوسيتيون_URL` | `ha_garmin.client.BODY_COMPOSITION_URL` | ثابت |
| `ها_جارمين_كلينت_DAILY_HEART_RATE_URL` | `ha_garmin.client.DAILY_HEART_RATE_URL` | ثابت |
| `ها_جارمين_كلينت_DAILY_STEPS_URL` | `ha_garmin.client.DAILY_STEPS_URL` | ثابت |
| `ها_جارمين_كلينت_GEAR_BASE_URL` | `ha_garmin.client.GEAR_BASE_URL` | ثابت |
| `ها_جارمين_كلينت_GEAR_LINK_URL` | `ha_garmin.client.GEAR_LINK_URL` | ثابت |
| `ها_جارمين_كلينت_GEAR_ديفاولتس_URL` | `ha_garmin.client.GEAR_DEFAULTS_URL` | ثابت |
| `ها_جارمين_كلينت_GOALS_URL` | `ha_garmin.client.GOALS_URL` | ثابت |
| `ها_جارمين_كلينت_HILL_SCORE_URL` | `ha_garmin.client.HILL_SCORE_URL` | ثابت |
| `ها_جارمين_كلينت_HRV_URL` | `ha_garmin.client.HRV_URL` | ثابت |
| `ها_جارمين_كلينت_POWER_TO_ويغت_URL` | `ha_garmin.client.POWER_TO_WEIGHT_URL` | ثابت |
| `ها_جارمين_كلينت_SLEEP_URL` | `ha_garmin.client.SLEEP_URL` | ثابت |
| `ها_جارمين_كلينت_TYPE_تشيكينج` | `ha_garmin.client.TYPE_CHECKING` | ثابت |
| `ها_جارمين_كلينت_USER_بروفيل_URL` | `ha_garmin.client.USER_PROFILE_URL` | ثابت |
| `ها_جارمين_كلينت_USER_سوماري_URL` | `ha_garmin.client.USER_SUMMARY_URL` | ثابت |
| `ها_جارمين_كلينت_USER_سيتينجس_URL` | `ha_garmin.client.USER_SETTINGS_URL` | ثابت |
| `ها_جارمين_كلينت_ادابتيف_ترينينج_PLAN_URL` | `ha_garmin.client.ADAPTIVE_TRAINING_PLAN_URL` | ثابت |
| `ها_جارمين_كلينت_اكتيفيتي_إنشاء_URL` | `ha_garmin.client.ACTIVITY_CREATE_URL` | ثابت |
| `ها_جارمين_كلينت_اكتيفيتي_دونلود_URL` | `ha_garmin.client.ACTIVITY_DOWNLOAD_URL` | ثابت |
| `ها_جارمين_كلينت_اكتيفيتي_ديتيلس_URL` | `ha_garmin.client.ACTIVITY_DETAILS_URL` | ثابت |
| `ها_جارمين_كلينت_اكتيفيتي_يكسبورت_URL` | `ha_garmin.client.ACTIVITY_EXPORT_URL` | ثابت |
| `ها_جارمين_كلينت_اكتيفيتيس_URL` | `ha_garmin.client.ACTIVITIES_URL` | ثابت |
| `ها_جارمين_كلينت_انيمال_URL` | `ha_garmin.client.ANIMAL_URL` | ثابت |
| `ها_جارمين_كلينت_بادجيس_URL` | `ha_garmin.client.BADGES_URL` | ثابت |
| `ها_جارمين_كلينت_ترينينج_PLANS_URL` | `ha_garmin.client.TRAINING_PLANS_URL` | ثابت |
| `ها_جارمين_كلينت_ترينينج_ريدينيس_URL` | `ha_garmin.client.TRAINING_READINESS_URL` | ثابت |
| `ها_جارمين_كلينت_ترينينج_ستاتوس_URL` | `ha_garmin.client.TRAINING_STATUS_URL` | ثابت |
| `ها_جارمين_كلينت_جارمين_كونيكت_API` | `ha_garmin.client.GARMIN_CONNECT_API` | ثابت |
| `ها_جارمين_كلينت_ديفيسيس_URL` | `ha_garmin.client.DEVICES_URL` | ثابت |
| `ها_جارمين_كلينت_ديفيك_LAST_USED_URL` | `ha_garmin.client.DEVICE_LAST_USED_URL` | ثابت |
| `ها_جارمين_كلينت_ديفيك_SOLAR_URL` | `ha_garmin.client.DEVICE_SOLAR_URL` | ثابت |
| `ها_جارمين_كلينت_سينسورس_URL` | `ha_garmin.client.SENSORS_URL` | ثابت |
| `ها_جارمين_كلينت_فيتنيس_AGE_URL` | `ha_garmin.client.FITNESS_AGE_URL` | ثابت |
| `ها_جارمين_كلينت_كاليندار_URL` | `ha_garmin.client.CALENDAR_URL` | ثابت |
| `ها_جارمين_كلينت_كاليندار_يفينتس_URL` | `ha_garmin.client.CALENDAR_EVENTS_URL` | ثابت |
| `ها_جارمين_كلينت_لاكتات_ثريشولد_URL` | `ha_garmin.client.LACTATE_THRESHOLD_URL` | ثابت |
| `ها_جارمين_كلينت_ليفيتيم_توتالس_URL` | `ha_garmin.client.LIFETIME_TOTALS_URL` | ثابت |
| `ها_جارمين_كلينت_مينستروال_URL` | `ha_garmin.client.MENSTRUAL_URL` | ثابت |
| `ها_جارمين_كلينت_مينستروال_كاليندار_URL` | `ha_garmin.client.MENSTRUAL_CALENDAR_URL` | ثابت |
| `ها_جارمين_كلينت_نوتريتيون_LOGS_URL` | `ha_garmin.client.NUTRITION_LOGS_URL` | ثابت |
| `ها_جارمين_كلينت_نوتريتيون_QUICK_ADD_URL` | `ha_garmin.client.NUTRITION_QUICK_ADD_URL` | ثابت |
| `ها_جارمين_كلينت_هيدراتيون_LOG_URL` | `ha_garmin.client.HYDRATION_LOG_URL` | ثابت |
| `ها_جارمين_كلينت_هيدراتيون_URL` | `ha_garmin.client.HYDRATION_URL` | ثابت |
| `ها_جارمين_كلينت_وبلود_URL` | `ha_garmin.client.UPLOAD_URL` | ثابت |
| `ها_جارمين_كلينت_وركاوت_URL` | `ha_garmin.client.WORKOUT_URL` | ثابت |
| `ها_جارمين_كلينت_وركاوت_ستشيدول_URL` | `ha_garmin.client.WORKOUT_SCHEDULE_URL` | ثابت |
| `ها_جارمين_كلينت_وركاوتس_URL` | `ha_garmin.client.WORKOUTS_URL` | ثابت |
| `ها_جارمين_كلينت_ويغت_لاتيست_URL` | `ha_garmin.client.WEIGHT_LATEST_URL` | ثابت |
| `ها_جارمين_كلينت_يندورانك_SCORE_URL` | `ha_garmin.client.ENDURANCE_SCORE_URL` | ثابت |
| `ها_جارمين_كونست_BLOOD_بريسور_SET_URL` | `ha_garmin.const.BLOOD_PRESSURE_SET_URL` | ثابت |
| `ها_جارمين_كونست_BLOOD_بريسور_URL` | `ha_garmin.const.BLOOD_PRESSURE_URL` | ثابت |
| `ها_جارمين_كونست_BODY_كومبوسيتيون_URL` | `ha_garmin.const.BODY_COMPOSITION_URL` | ثابت |
| `ها_جارمين_كونست_DAILY_HEART_RATE_URL` | `ha_garmin.const.DAILY_HEART_RATE_URL` | ثابت |
| `ها_جارمين_كونست_DAILY_STEPS_URL` | `ha_garmin.const.DAILY_STEPS_URL` | ثابت |
| `ها_جارمين_كونست_GEAR_BASE_URL` | `ha_garmin.const.GEAR_BASE_URL` | ثابت |
| `ها_جارمين_كونست_GEAR_LINK_URL` | `ha_garmin.const.GEAR_LINK_URL` | ثابت |
| `ها_جارمين_كونست_GEAR_ديفاولتس_URL` | `ha_garmin.const.GEAR_DEFAULTS_URL` | ثابت |
| `ها_جارمين_كونست_GOALS_URL` | `ha_garmin.const.GOALS_URL` | ثابت |
| `ها_جارمين_كونست_HILL_SCORE_URL` | `ha_garmin.const.HILL_SCORE_URL` | ثابت |
| `ها_جارمين_كونست_HRV_URL` | `ha_garmin.const.HRV_URL` | ثابت |
| `ها_جارمين_كونست_POWER_TO_ويغت_URL` | `ha_garmin.const.POWER_TO_WEIGHT_URL` | ثابت |
| `ها_جارمين_كونست_SLEEP_URL` | `ha_garmin.const.SLEEP_URL` | ثابت |
| `ها_جارمين_كونست_USER_بروفيل_URL` | `ha_garmin.const.USER_PROFILE_URL` | ثابت |
| `ها_جارمين_كونست_USER_سوماري_URL` | `ha_garmin.const.USER_SUMMARY_URL` | ثابت |
| `ها_جارمين_كونست_USER_سيتينجس_URL` | `ha_garmin.const.USER_SETTINGS_URL` | ثابت |
| `ها_جارمين_كونست_ادابتيف_ترينينج_PLAN_URL` | `ha_garmin.const.ADAPTIVE_TRAINING_PLAN_URL` | ثابت |
| `ها_جارمين_كونست_اكتيفيتي_إنشاء_URL` | `ha_garmin.const.ACTIVITY_CREATE_URL` | ثابت |
| `ها_جارمين_كونست_اكتيفيتي_دونلود_URL` | `ha_garmin.const.ACTIVITY_DOWNLOAD_URL` | ثابت |
| `ها_جارمين_كونست_اكتيفيتي_ديتيلس_URL` | `ha_garmin.const.ACTIVITY_DETAILS_URL` | ثابت |
| `ها_جارمين_كونست_اكتيفيتي_يكسبورت_URL` | `ha_garmin.const.ACTIVITY_EXPORT_URL` | ثابت |
| `ها_جارمين_كونست_اكتيفيتيس_URL` | `ha_garmin.const.ACTIVITIES_URL` | ثابت |
| `ها_جارمين_كونست_انيمال_URL` | `ha_garmin.const.ANIMAL_URL` | ثابت |
| `ها_جارمين_كونست_بادجيس_URL` | `ha_garmin.const.BADGES_URL` | ثابت |
| `ها_جارمين_كونست_ترينينج_PLANS_URL` | `ha_garmin.const.TRAINING_PLANS_URL` | ثابت |
| `ها_جارمين_كونست_ترينينج_ريدينيس_URL` | `ha_garmin.const.TRAINING_READINESS_URL` | ثابت |
| `ها_جارمين_كونست_ترينينج_ستاتوس_URL` | `ha_garmin.const.TRAINING_STATUS_URL` | ثابت |
| `ها_جارمين_كونست_جارمين_كونيكت` | `ha_garmin.const.GARMIN_CONNECT` | ثابت |
| `ها_جارمين_كونست_جارمين_كونيكت_API` | `ha_garmin.const.GARMIN_CONNECT_API` | ثابت |
| `ها_جارمين_كونست_ديفيسيس_URL` | `ha_garmin.const.DEVICES_URL` | ثابت |
| `ها_جارمين_كونست_ديفيك_LAST_USED_URL` | `ha_garmin.const.DEVICE_LAST_USED_URL` | ثابت |
| `ها_جارمين_كونست_ديفيك_SOLAR_URL` | `ha_garmin.const.DEVICE_SOLAR_URL` | ثابت |
| `ها_جارمين_كونست_سينسورس_URL` | `ha_garmin.const.SENSORS_URL` | ثابت |
| `ها_جارمين_كونست_فيتنيس_AGE_URL` | `ha_garmin.const.FITNESS_AGE_URL` | ثابت |
| `ها_جارمين_كونست_كاليندار_URL` | `ha_garmin.const.CALENDAR_URL` | ثابت |
| `ها_جارمين_كونست_كاليندار_يفينتس_URL` | `ha_garmin.const.CALENDAR_EVENTS_URL` | ثابت |
| `ها_جارمين_كونست_لاكتات_ثريشولد_URL` | `ha_garmin.const.LACTATE_THRESHOLD_URL` | ثابت |
| `ها_جارمين_كونست_ليفيتيم_توتالس_URL` | `ha_garmin.const.LIFETIME_TOTALS_URL` | ثابت |
| `ها_جارمين_كونست_مينستروال_URL` | `ha_garmin.const.MENSTRUAL_URL` | ثابت |
| `ها_جارمين_كونست_مينستروال_كاليندار_URL` | `ha_garmin.const.MENSTRUAL_CALENDAR_URL` | ثابت |
| `ها_جارمين_كونست_نوتريتيون_LOGS_URL` | `ha_garmin.const.NUTRITION_LOGS_URL` | ثابت |
| `ها_جارمين_كونست_نوتريتيون_QUICK_ADD_URL` | `ha_garmin.const.NUTRITION_QUICK_ADD_URL` | ثابت |
| `ها_جارمين_كونست_هيدراتيون_LOG_URL` | `ha_garmin.const.HYDRATION_LOG_URL` | ثابت |
| `ها_جارمين_كونست_هيدراتيون_URL` | `ha_garmin.const.HYDRATION_URL` | ثابت |
| `ها_جارمين_كونست_وبلود_URL` | `ha_garmin.const.UPLOAD_URL` | ثابت |
| `ها_جارمين_كونست_وركاوت_URL` | `ha_garmin.const.WORKOUT_URL` | ثابت |
| `ها_جارمين_كونست_وركاوت_ستشيدول_URL` | `ha_garmin.const.WORKOUT_SCHEDULE_URL` | ثابت |
| `ها_جارمين_كونست_وركاوتس_URL` | `ha_garmin.const.WORKOUTS_URL` | ثابت |
| `ها_جارمين_كونست_ويغت_لاتيست_URL` | `ha_garmin.const.WEIGHT_LATEST_URL` | ثابت |
| `ها_جارمين_كونست_يندورانك_SCORE_URL` | `ha_garmin.const.ENDURANCE_SCORE_URL` | ثابت |
