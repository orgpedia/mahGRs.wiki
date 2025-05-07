This shows the data flow for Maharashtra GRs through different
repositories in the end to land up at https://mahsummary.orgpedia.in/
where weekly sumamries of Maharashtra GRs are published.

## Workflow Diagram

```mermaid
graph TD;
      mahgetGR --> mahagri;
      mahgetGR --> mahfin;      
      mahfin --> mahGR;
      mahagri --> mahGR;
      mahGR --> site.mahsummary;

      click mahgetGR "https://github.com/orgpedia/mahgetGR" "mahgetGR";
      click mahagri "https://github.com/orgpedia/mahagri2024" "mahagri";
      click mahfin "https://github.com/orgpedia/mahfin2024" "mahfin";
      click mahGR "https://github.com/orgpedia/mahGR" "mahgetGR";
      click site.mahsummary "https://github.com/orgpedia/site.mahsummary" "site.mahsummary";
```

## Execution Times

   - mahgetGR: This job runs everynight at 11:00 am
   - mah{dept*}: These 33 jobs runs everynight at 3:00 am
   - mahGR: This jobs consolidates data from all mah{dept} repositories and runs every morning at 9:00 am.
   - site.mahsummary: This jobs publishes the website and runs every day at 11:00 am.

