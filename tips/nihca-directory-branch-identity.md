## NIHCA public office records from the advanced search

**Date:** 2026-11-15  
**Context:** Harbor, New Jersey private-duty home care directories  
**Tags:** NIHCA, accreditation, New Jersey, directory, Harbor

### Problem / Observation

The NIHCA directory defaults to a national query when the browser's hidden advanced-search field is omitted. The filter's output is a listing category; no effective or expiration dates are provided.

### Resolution / Insight

Use the form's version, country, state and directory category together. In the November snapshot the general NIHCA Accredited NJ search returned 86 card records; the national search returned 87. A public card can omit its street. The corresponding member profile repeats the category under .org-category. Match full registered office address, legal/trade name and phone; the branch link is af_directory.asp?memberid= followed by the publisher's ID. Do not confuse the separately selectable NIHCA Accredited PDN category with the general category. The current Harbor snapshot and replay exercise these checks offline.

### Commands / Code

```sh
curl -fsSL --data 'Action=&Page=1&Page2=1&version=1&keyword=&DList=4&city=&state=NJ&zip=&country=USA&Submit1=Search' https://members.nihcaccreditation.com/AF_MemberDirectory.asp -o /tmp/nihca-nj.html
python3 -B research/north-jersey/home-care-accreditation-extension/replay.py --check
```
