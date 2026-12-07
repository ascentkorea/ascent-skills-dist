# 가격 예시

가격 예시는 **자가진단이 만듭니다.** 따로 재지 않습니다 — 평가보고서와
같은 실행 기록에서 나오므로 숫자가 어긋나지 않습니다.

```bash
EVAL_DIR=<평가 폴더> python3 <자가진단>/scripts/make_price.py
# → <평가 폴더>/grading/가격예시.html
```

설정은 `cases.json` 의 `spec.pricing` 입니다. 쓰는 법과 **비용이 정해지는
방식의 근거**는 아래에 있습니다.

    ../4-selfcheck/lm-skill-selfcheck/references/pricing.md

한 줄로 말하면 — 리스닝마인드 과금은 **호출당 상수**라, 큰 카테고리의
비용을 알려고 큰 카테고리를 실제로 살 필요가 없습니다. 단가만 실측으로
확정하면 나머지는 산수입니다.
