# Official Source Notes

Use this file for China-focused cancer statistics tasks. Verify current pages with browsing before relying on URLs.

## National

- National Cancer Prevention and Control Platform: https://www.chinancpcn.org.cn/
- Journal of the National Cancer Center / National Cancer Center papers. Example 2022 paper: https://pmc.ncbi.nlm.nih.gov/articles/PMC11256708/
- Global Cancer Observatory China fact sheet can supplement international comparisons, but it is not a substitute for National Cancer Center domestic reporting.

Key fields to extract:

- New cancer cases and deaths.
- Crude incidence and mortality rates per 100,000.
- Age-standardized rates, including China standard or world standard.
- Top cancer sites by incidence and mortality.
- Sex-specific counts and rates.
- Age pattern statements.

## Guangdong

- Guangdong Health Commission statistical information page: https://wsjkw.gd.gov.cn/zwgk_tjxx/mindex.html
- Guangdong Health yearbook flipbooks commonly live under `https://www.gdhealth.net.cn/ebook/...`.
- Flipbook text index pattern: `<ebook-root>/mobile/javascript/search_config.js`.

Important caution:

Guangdong statistical yearbooks often publish medical institution, inpatient, and discharge-diagnosis tables. These are useful for healthcare service burden but are not the same as population cancer registry incidence. Keep them in a separate scope unless an explicit tumor registry or death-cause surveillance table is found.

## Shenzhen

- Shenzhen Chronic Disease Prevention Center landing page: http://wjw.sz.gov.cn/mxbfzzx/
- Shenzhen Health Commission health white paper pages and prevention week releases under `wjw.sz.gov.cn`.
- Example 2023 cancer prevention week article: https://wjw.sz.gov.cn/wzx/content/post_11249206.html
- Example 2023 resident health white paper section: https://wjw.sz.gov.cn/ztzl/szsjmjkbps2023/szjmjkqk/content/post_11969013.html
- Example 2022 resident health white paper section: https://wjw.sz.gov.cn/ztzl/szsjmjkbps2022/szjmjkqk/content/post_11293709.html

Typical Shenzhen fields:

- Reported new tumor/malignant tumor cases.
- Reported incidence rate per 100,000.
- Male and female case counts.
- Top ten cancer sites.
- Age-group shares: 0-14, 15-44, 45-64, 65+.
- Leading cancer sites by age and sex when provided.

## Survival

Prefer National Cancer Center survival studies and specify the survival period. If local survival is not published under the same registry-follow-up scope, mark it unavailable rather than forcing a comparison.
