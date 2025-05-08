This shows the data flow for Maharashtra GRs through different
repositories in the end to land up at https://mahsummary.orgpedia.in/
where weekly sumamries of Maharashtra GRs are published.

## Workflow Diagram

```mermaid
graph LR;
  mahgetGR[mahgetGR: Get GRs] --> mahagri[mahagri: Agriculture, Dairy Development, Animal Husbandry and Fisheries Department];
  mahagri[mahagri: Agriculture, Dairy Development, Animal Husbandry and Fisheries Department] --> mahGR[mahGR: Publish GRs];
  mahgetGR[mahgetGR: Get GRs] --> mahcoop[mahcoop: Co-operation, Textiles and Marketing Department];
  mahcoop[mahcoop: Co-operation, Textiles and Marketing Department] --> mahGR[mahGR: Publish GRs];
  mahgetGR[mahgetGR: Get GRs] --> mahenv[mahenv: Environment Department];
  mahenv[mahenv: Environment Department] --> mahGR[mahGR: Publish GRs];
  mahgetGR[mahgetGR: Get GRs] --> mahfin[mahfin: Finance Department];
  mahfin[mahfin: Finance Department] --> mahGR[mahGR: Publish GRs];
  mahgetGR[mahgetGR: Get GRs] --> mahfood[mahfood: Food, Civil Supplies and Consumer Protection Department];
  mahfood[mahfood: Food, Civil Supplies and Consumer Protection Department] --> mahGR[mahGR: Publish GRs];
  mahgetGR[mahgetGR: Get GRs] --> mahadmin[mahadmin: General Administration Department];
  mahadmin[mahadmin: General Administration Department] --> mahGR[mahGR: Publish GRs];
  mahgetGR[mahgetGR: Get GRs] --> mahtech[mahtech: Higher and Technical Education Department];
  mahtech[mahtech: Higher and Technical Education Department] --> mahGR[mahGR: Publish GRs];
  mahgetGR[mahgetGR: Get GRs] --> mahhome[mahhome: Home Department];
  mahhome[mahhome: Home Department] --> mahGR[mahGR: Publish GRs];
  mahgetGR[mahgetGR: Get GRs] --> mahhouse[mahhouse: Housing Department];
  mahhouse[mahhouse: Housing Department] --> mahGR[mahGR: Publish GRs];
  mahgetGR[mahgetGR: Get GRs] --> mahind[mahind: Industries, Energy and Labour Department];
  mahind[mahind: Industries, Energy and Labour Department] --> mahGR[mahGR: Publish GRs];
  mahgetGR[mahgetGR: Get GRs] --> mahit[mahit: Information Technology Department];
  mahit[mahit: Information Technology Department] --> mahGR[mahGR: Publish GRs];
  mahgetGR[mahgetGR: Get GRs] --> mahlaw[mahlaw: Law and Judiciary Department];
  mahlaw[mahlaw: Law and Judiciary Department] --> mahGR[mahGR: Publish GRs];
  mahgetGR[mahgetGR: Get GRs] --> mahmar[mahmar: Marathi Language Department];
  mahmar[mahmar: Marathi Language Department] --> mahGR[mahGR: Publish GRs];
  mahgetGR[mahgetGR: Get GRs] --> mahmed[mahmed: Medical Education and Drugs Department];
  mahmed[mahmed: Medical Education and Drugs Department] --> mahGR[mahGR: Publish GRs];
  mahgetGR[mahgetGR: Get GRs] --> mahmin[mahmin: Minorities Development Department];
  mahmin[mahmin: Minorities Development Department] --> mahGR[mahGR: Publish GRs];
  mahgetGR[mahgetGR: Get GRs] --> mahbah[mahbah: Other Backward Bahujan Welfare Department];
  mahbah[mahbah: Other Backward Bahujan Welfare Department] --> mahGR[mahGR: Publish GRs];
  mahgetGR[mahgetGR: Get GRs] --> mahpar[mahpar: Parliamentary Affairs Department];
  mahpar[mahpar: Parliamentary Affairs Department] --> mahGR[mahGR: Publish GRs];
  mahgetGR[mahgetGR: Get GRs] --> mahdis[mahdis: Persons with Disabilities Welfare Department];
  mahdis[mahdis: Persons with Disabilities Welfare Department] --> mahGR[mahGR: Publish GRs];
  mahgetGR[mahgetGR: Get GRs] --> mahplan[mahplan: Planning Department];
  mahplan[mahplan: Planning Department] --> mahGR[mahGR: Publish GRs];
  mahgetGR[mahgetGR: Get GRs] --> mahhea[mahhea: Public Health Department];
  mahhea[mahhea: Public Health Department] --> mahGR[mahGR: Publish GRs];
  mahgetGR[mahgetGR: Get GRs] --> mahpwd[mahpwd: Public Works Department];
  mahpwd[mahpwd: Public Works Department] --> mahGR[mahGR: Publish GRs];
  mahgetGR[mahgetGR: Get GRs] --> mahrev[mahrev: Revenue and Forest Department];
  mahrev[mahrev: Revenue and Forest Department] --> mahGR[mahGR: Publish GRs];
  mahgetGR[mahgetGR: Get GRs] --> mahrural[mahrural: Rural Development Department];
  mahrural[mahrural: Rural Development Department] --> mahGR[mahGR: Publish GRs];
  mahgetGR[mahgetGR: Get GRs] --> mahedu[mahedu: School Education and Sports Department];
  mahedu[mahedu: School Education and Sports Department] --> mahGR[mahGR: Publish GRs];
  mahgetGR[mahgetGR: Get GRs] --> mahskill[mahskill: Skill Development and Entrepreneurship Department];
  mahskill[mahskill: Skill Development and Entrepreneurship Department] --> mahGR[mahGR: Publish GRs];
  mahgetGR[mahgetGR: Get GRs] --> mahsoc[mahsoc: Social Justice and Special Assistance Department];
  mahsoc[mahsoc: Social Justice and Special Assistance Department] --> mahGR[mahGR: Publish GRs];
  mahgetGR[mahgetGR: Get GRs] --> mahsoil[mahsoil: Soil and Water Conservation Department];
  mahsoil[mahsoil: Soil and Water Conservation Department] --> mahGR[mahGR: Publish GRs];
  mahgetGR[mahgetGR: Get GRs] --> mahtour[mahtour: Tourism and Cultural Affairs Department];
  mahtour[mahtour: Tourism and Cultural Affairs Department] --> mahGR[mahGR: Publish GRs];
  mahgetGR[mahgetGR: Get GRs] --> mahtrib[mahtrib: Tribal Development Department];
  mahtrib[mahtrib: Tribal Development Department] --> mahGR[mahGR: Publish GRs];
  mahgetGR[mahgetGR: Get GRs] --> mahurb[mahurb: Urban Development Department];
  mahurb[mahurb: Urban Development Department] --> mahGR[mahGR: Publish GRs];
  mahgetGR[mahgetGR: Get GRs] --> mahwater[mahwater: Water Resources Department];
  mahwater[mahwater: Water Resources Department] --> mahGR[mahGR: Publish GRs];
  mahgetGR[mahgetGR: Get GRs] --> mahsanit[mahsanit: Water Supply and Sanitation Department];
  mahsanit[mahsanit: Water Supply and Sanitation Department] --> mahGR[mahGR: Publish GRs];
  mahgetGR[mahgetGR: Get GRs] --> mahwom[mahwom: Women and Child Development Department];
  mahwom[mahwom: Women and Child Development Department] --> mahGR[mahGR: Publish GRs];
  mahGR[mahGR: Publish GRs] --> site.mahsummary[GR Summary];

  click mahagri "https://github.com/orgpedia/mahagri2024";
  click mahcoop "https://github.com/orgpedia/mahcoop2024";
  click mahenv "https://github.com/orgpedia/mahenv2024";
  click mahfin "https://github.com/orgpedia/mahfin2024";
  click mahfood "https://github.com/orgpedia/mahfood2024";
  click mahadmin "https://github.com/orgpedia/mahadmin2024";
  click mahtech "https://github.com/orgpedia/mahtech2024";
  click mahhome "https://github.com/orgpedia/mahhome2024";
  click mahhouse "https://github.com/orgpedia/mahhouse2024";
  click mahind "https://github.com/orgpedia/mahind2024";
  click mahit "https://github.com/orgpedia/mahit2024";
  click mahlaw "https://github.com/orgpedia/mahlaw2024";
  click mahmar "https://github.com/orgpedia/mahmar2024";
  click mahmed "https://github.com/orgpedia/mahmed2024";
  click mahmin "https://github.com/orgpedia/mahmin2024";
  click mahbah "https://github.com/orgpedia/mahbah2024";
  click mahpar "https://github.com/orgpedia/mahpar2024";
  click mahdis "https://github.com/orgpedia/mahdis2024";
  click mahplan "https://github.com/orgpedia/mahplan2024";
  click mahhea "https://github.com/orgpedia/mahhea2024";
  click mahpwd "https://github.com/orgpedia/mahpwd2024";
  click mahrev "https://github.com/orgpedia/mahrev2024";
  click mahrural "https://github.com/orgpedia/mahrural2024";
  click mahedu "https://github.com/orgpedia/mahedu2024";
  click mahskill "https://github.com/orgpedia/mahskill2024";
  click mahsoc "https://github.com/orgpedia/mahsoc2024";
  click mahsoil "https://github.com/orgpedia/mahsoil2024";
  click mahtour "https://github.com/orgpedia/mahtour2024";
  click mahtrib "https://github.com/orgpedia/mahtrib2024";
  click mahurb "https://github.com/orgpedia/mahurb2024";
  click mahwater "https://github.com/orgpedia/mahwater2024";
  click mahsanit "https://github.com/orgpedia/mahsanit2024";
  click mahwom "https://github.com/orgpedia/mahwom2024";
  click mahgetGR "https://github.com/orgpedia/mahgetGR";
  click mahGR "https://github.com/orgpedia/mahGR"
  click site.mahsummary "https://github.com/orgpedia/site.mahsummary";
```

## Execution Times

   - mahgetGR: This job runs everynight at 11:00 pad
   - mah{dept*}: These 33 jobs runs everynight at 3:00 am
   - mahGR: This jobs consolidates data from all mah{dept} repositories and runs every morning at 9:00 am.
   - site.mahsummary: This jobs publishes the website and runs every day at 11:00 am.

