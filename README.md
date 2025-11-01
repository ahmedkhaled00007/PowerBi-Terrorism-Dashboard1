📑 GTD Columns – Usage in Project This section documents the columns from the Global Terrorism Database (GTD) used in this project. Each column is marked as:

✅ USED – included in the Power BI dashboard

❌ OMITTED – excluded from the final analysis

🆔 Event Metadata Column Description Status eventid Unique identifier for the event ✅ USED iyear Year of the incident ❌ OMITTED imonth Month of the incident ❌ OMITTED iday Day of the incident ❌ OMITTED approxdate Approximate date when the exact is unknown ❌ OMITTED extended Incident lasted more than 24 hours ✅ USED resolution Date incident was resolved (if applicable) ❌ OMITTED

🌍 Location Data Column Description Status country, country_txt Numeric and textual country ✅ USED region, region_txt Numeric and textual world region ✅ USED provstate Province or state of the incident ✅ USED city City where the incident occurred ✅ USED latitude, longitude Geo coordinates ✅ USED specificity Geographic specificity ✅ USED vicinity Incident occurred nearby vs. inside the city ✅ USED location Additional incident location info ✅ USED summary Short summary of the event ✅ USED

🛡️ Classification Criteria Column Description Status crit1, crit2, crit3 Terrorism inclusion criteria ✅ USED doubtterr Doubt about whether incident is terrorism ✅ USED alternative, alternative_txt Alternative designations ✅ USED multiple Part of a multi-incident event ✅ USED success Whether the attack was successful ✅ USED suicide Whether it was a suicide attack ✅ USED

🎯 Attack & Target Details Column Description Status attacktype1, attacktype1_txt Primary attack type ✅ USED attacktype2, attacktype2_txt Secondary attack type ✅ USED attacktype3, attacktype3_txt Tertiary attack type ❌ OMITTED targtype1, targtype1_txt Primary target type ✅ USED targsubtype1, targsubtype1_txt Subtype of primary target ✅ USED corp1, target1 Organization/Specific target ✅ USED natlty1 Nationality code of the target ✅ USED Secondary and tertiary target columns ❌ OMITTED

🔫 Weapons Information Column Description Status weaptype1, weaptype1_txt Primary weapon type ✅ USED weapsubtype1, weapsubtype1_txt Subtype of primary weapon ✅ USED Secondary, tertiary, quaternary weapon columns ❌ OMITTED

💀 Casualties Column Description Status nkill, nkillus, nkillter People killed (overall, US, terrorists) ✅ USED nwound, nwoundus, nwoundte People wounded (overall, US, terrorists) ✅ USED

💸 Property & Hostage Details Column Description Status property Was property damaged? ✅ USED propextent_txt, propvalue Damage extent and value (USD) ✅ USED Hostage-related columns (nhostkid, ransom) Number and ransom info ✅ USED Others like nhours, divert, ransomnote Hostage situation details ❌ OMITTED

👥 Attacker Information Column Description Status individual Whether the attack was carried out by an individual ✅ USED Group names, subgroup names, claim modes ❌ OMITTED

🌐 International Involvement Column Description Status dbsource Database source of the incident ✅ USED INT_LOG, INT_IDEO, INT_MISC, INT_ANY International involvement flags ✅ USED

🔁 Related Incidents Column Description Status related IDs of related incidents ✅ USED

✅ Summary This project selectively used key fields from the GTD to provide meaningful insights through Power BI, while excluding non-essential or redundant data for clarity and performance.
