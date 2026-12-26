# LAB 26 — مختبر الاهتزازات الميكانيكية وديناميكا الدوّارات | Mechanical Vibrations & Rotordynamics Lab

**MURTAZA ENGINEERING & TECHNOLOGY LABS** · المطور مرتضى / Developer Mortada · Developer: MURTAZA

- المعاينة الحية | Live preview: https://murtaza-omr.github.io/lab-mechanical-vibrations/
- المستودع | Repository: https://github.com/Murtaza-omr/lab-mechanical-vibrations
- المنصة الموحدة | Unified platform: https://murtaza-omr.github.io/murtaza-engineering-labs/
- منصة المطور مرتضى | Mortada Platform: https://murtaza-omr.github.io/

## الوصف | Description

مختبر جامعي تفاعلي ثنائي اللغة (عربي RTL / إنجليزي LTR، `?lang=ar|en`) بحسابات حقيقية لحظية ولوحة تحكم بـ14 مؤشراً حياً وسجل أحداث، ومساعدة صابونة AI داخل الصفحة تجيب محلياً عن بياناتك الحية والأسئلة العامة عبر خدمة صابونة. كل نموذج مبسط موسوم صراحة وحدوده موثقة داخل الصفحة وفي `docs/REFERENCES.md` و`docs/MODEL_LIMITS.md` — العيّنة الاصطناعية موسومة. **تعليمي فقط: ليس تصميم آلة ولا تقييم سلامة دوّار ولا بديلاً عن قياس اهتزاز معتمد (مثل ISO 20816).**

An interactive bilingual (Arabic RTL / English LTR, `?lang=ar|en`) university lab with real live calculations, a 14-indicator live dashboard with event log, and an in-page Sabouna AI assistant that answers locally from your live data and sends general questions to the Sabouna service. Every simplified model is explicitly labelled with documented limits in the page and in `docs/REFERENCES.md` and `docs/MODEL_LIMITS.md` — the synthetic sample is labelled. **Educational only: not machine design, rotor safety assessment, or a substitute for certified vibration measurement (e.g. ISO 20816).**

## الوحدات | Modules

1. **درجة حرية واحدة | SDOF** — ωn, fn, ζ, ωd, تناقص لوغاريتمي δ، زمن استقرار 2% تقريبي موسوم، استجابة حرة تحليلية للأنظمة الثلاثة (ناقص/حرج/زائد التخميد) مع غلاف اضمحلال. Exact closed-form free response for under/critically/over-damped regimes with decay envelope.
2. **إثارة توافقية وقاعدة متحركة | Harmonic & base excitation** — نسبة سعة وطور، نفاذية قوة/إزاحة، عزل عند r>√2، رنين، منحنيات مقابل r مع نقطة تشغيل معلّمة. Amplitude/phase, force/displacement transmissibility, isolation, marked operating point.
3. **درجتا حرية | 2DOF** — مصفوفتا M/K، قيم ذاتية تحليلية، ترددات وأشكال أنماط مرسومة، ممتص ديناميكي Den Hartog مبسط موسوم. Analytic eigenvalues, plotted mode shapes, labelled Den Hartog absorber.
4. **العوارض | Beams** — ترددات ثلاثة أنماط لأربعة شروط حدود بمعاملات βL الدقيقة (أويلر–برنولي)، أشكال أنماط، صلابة ساكنة مكافئة، سرعة موجة √(E/ρ). Three modes, four boundary conditions, exact βL.
5. **دوّار Jeffcott | Jeffcott rotor** — سرعة حرجة، استجابة عدم اتزان سعة/طور مقابل سرعة، هامش فصل وتحذيرات — نموذج مبسط موسوم صراحة (ليس تحليل محامل/جيروسكوبي). Labelled simplified model, not bearing/gyroscopic analysis.
6. **الموازنة | Balancing** — أحادية وثنائية المستوى بمعامل التأثير (نظام مركّب 2×2) من قياسات سعة/طور تدخلها أنت، مبسطة موسومة. Influence-coefficient method from your own amplitude/phase measurements.
7. **تحليل CSV | CSV analysis** — زمن/إزاحة أو تسارع حقيقي من المستخدم بتحقق صارم (زمن متزايد، بلا فيض/اقتباس مشوّه، 20000 صف كحد أقصى): قمم، fn من القمم وعبورات الصفر، ζ بالتناقص اللوغاريتمي، RMSE ملاءمة اضمحلال أسي، عيّنة اصطناعية موسومة وزر مسح. بياناتك تبقى على جهازك. Strict validation; your data stays on your device.

## طريقة الاستخدام | How to use

1. افتح المعاينة وابدأ بلوحة التحكم: 14 مؤشراً حياً. Open the preview and start at the dashboard: 14 live indicators.
2. غيّر أي مدخل فتتحدث النتائج والرسوم والتحذيرات فوراً. Change any input; results, plots and warnings update instantly.
3. جرّب r قرب 1 للرنين ثم r>√2 للعزل، وسرعة تشغيل قرب Nc لتحذير Jeffcott. Try r near 1 for resonance, then r>√2 for isolation, and a speed near Nc for the Jeffcott warning.
4. في CSV الصق/ارفع قياسك بعمودين `time,value` أو جرّب العيّنة الاصطناعية الموسومة. Paste/upload your two-column `time,value` measurement or try the labelled synthetic sample.
5. صدّر CSV/JSON (منظّف من حقن الصيغ، بعلم `valid` موثق)، واسأل صابونة AI من الزر الأحمر. Export CSV/JSON (formula-injection sanitised, documented `valid` flag), and ask Sabouna AI from the red button.
6. بدّل اللغة عربي/English أو استخدم `?lang=en`. Switch Arabic/English or use `?lang=en`.

## تعريف `valid` | Export `valid` definition

`valid=true` فقط عندما تكون كل المدخلات الأساسية صالحة فيزيائياً: SDOF (m>0, k>0, c≥0)، إثارة غير سالبة، 2DOF وعارضة موجبة، Jeffcott صالح، وموازنة غير مفردة. العيّنة الاصطناعية والنماذج المبسطة الموسومة تُعلَّم منفصلاً ولا تبطل وحدها.

`valid=true` only when all core inputs are physically valid: SDOF (m>0, k>0, c≥0), non-negative excitation, positive 2DOF/beam inputs, valid Jeffcott inputs, and non-singular balancing. The synthetic sample and labelled simplified models are flagged separately and do not by themselves invalidate.

## الاعتماد والتواصل | Credit & contact

المطور مرتضى / Developer Mortada · Developer: MURTAZA · MURTAZA ENGINEERING & TECHNOLOGY LABS

- Instagram: [@hd34](https://instagram.com/hd34)
- Phone: [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)

## الترخيص | License

MIT — see `LICENSE`. المراجع وحدود النموذج | References & model limits: `docs/REFERENCES.md`, `docs/MODEL_LIMITS.md`.
