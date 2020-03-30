## Contract stage
---

| Dashboard title     | Contracts Main dashboard   | 
| :---                             |:---                | 
|Dashboard purpose/problem statement | Contracts dashboard provides public contract information such as a number and a value of awarded public contracts and dynamic of contract signing across different procurement methods. |
| List of graphs displayed            | Procurement methods types, contracts statuses, procurement subjects-matters, dynamics, buyer rating, supplier rating. | 
| List of KPIs are visualised    | Number of contracts, contracts’ value *[KPI Methodology](https://github.com/EBRD-GPA-TC-Facility/Kazakhstan-OCDS-Transformation-and-Analytics/blob/master/Documetation%20of%20the%20TC%20Deliverables/20190529_Kazakhstan_KPI_Methodology-%20Public%20Procurement%20Reporting%20Module%20-En.pdf) | 
| List of tables displayed               | None| 
| Filter parameters | Contract signing date, contracts statuses, multi-year, one-year, with registration in the Treasury, without registration in the Treasury number of contracts | 
| OCDS data required to produce the dashboard              | * [Information about participants](https://standard.open-contracting.org/latest/en/schema/reference/#parties) * [Tender section](https://standard.open-contracting.org/latest/en/schema/reference/#tender) * [Information about lots](https://extensions.open-contracting.org/en/extensions/lots/v1.1.4/) * [Award section](https://standard.open-contracting.org/latest/en/schema/reference/#award) * [Contract section](https://standard.open-contracting.org/latest/en/schema/reference/#contract) with additional fields which are not covered by the standard. | 
| Intended user  | professional users, policymakers, the government | 

_Figure 1 Contracts Main dashboard_

![](https://github.com/EBRD-GPA-TC-Facility/Kazakhstan-OCDS-Transformation-and-Analytics/blob/master/Figures/Main%20dashboard.png)

----

| Dashboard title     | Call for tender/ Procedure announcement | 
| :---                             |:---                | 
|Dashboard purpose/problem statement |Call for tender dashboard presents the tender notification process and its stages specific for competitive public procurement methods |
| List graphs displayed            | Procedure type rating, items rating, procuring entities rating, distribution of announced lots statuses  | 
| List of KPIs are visualised    | Number of lots published, value of lots published, average time of submission period  * [KPI Methodology](https://github.com/EBRD-GPA-TC-Facility/Kazakhstan-OCDS-Transformation-and-Analytics/blob/master/Documetation%20of%20the%20TC%20Deliverables/20190529_Kazakhstan_KPI_Methodology-%20Public%20Procurement%20Reporting%20Module%20-En.pdf)| 
| List of tables displayed               | None | 
| Filter parameters | Date, procuring entity, lot statuses, number of lots, number of procedures, subject-matter  | 
| OCDS data required to produce the dashboard              | * [Information about participants](https://standard.open-contracting.org/latest/en/schema/reference/#parties) * [Tender section](https://standard.open-contracting.org/latest/en/schema/reference/#tender) * [Information about lots](https://extensions.open-contracting.org/en/extensions/lots/v1.1.4/) * [Information on bids submitted](https://extensions.open-contracting.org/en/extensions/bids/v1.1.4/)| 
| Intended user  | professional users, policymakers, the government | 

_Figure 2 Call for tender/ Procedure announcement_

![](https://github.com/EBRD-GPA-TC-Facility/Kazakhstan-OCDS-Transformation-and-Analytics/blob/master/Figures/Call%20for%20tender%20Procedure%20announcement.png)

---

| Dashboard title     | Competition  | 
| :---                             |:---                | 
|Dashboard purpose/problem statement | Presents information on the level of competition in open tender procedures. It helps understand the competitive selection process and draw conclusions about specific market structure. For instance, detailed information about bidders, such as timing and type of public procurement procedure they participated in. This dashboard also presents public contract distribution by the awarded supplier. |
| List graphs displayed            | Procuring entities rating, rating of participants, items rating, dynamics | 
| List of KPIs are visualised    | Number of lots, average numbers of bids in a lot * [KPI Methodology](https://github.com/EBRD-GPA-TC-Facility/Kazakhstan-OCDS-Transformation-and-Analytics/blob/master/Documetation%20of%20the%20TC%20Deliverables/20190529_Kazakhstan_KPI_Methodology-%20Public%20Procurement%20Reporting%20Module%20-En.pdf) | 
| List of tables displayed               | None | 
| Filter parameters | Buyer name, buyer id, tender name, tender id, tender publication period, ENSTRU classifier, min number of lots, max number of lots, publication date of procedure, year-month of procedure publication, year of publication, class, subclass, group, classifier of departments, state GSW classifier code   | 
| OCDS data required to produce the dashboard              | * [Information about participants](https://standard.open-contracting.org/latest/en/schema/reference/#parties) * [Tender section](https://standard.open-contracting.org/latest/en/schema/reference/#tender) * [Information about lots](https://extensions.open-contracting.org/en/extensions/lots/v1.1.4/) * [Information on bids submitted](https://extensions.open-contracting.org/en/extensions/bids/v1.1.4/) * [Award section](https://standard.open-contracting.org/latest/en/schema/reference/#award) | 
| Intended user  | professional users, policymakers, the government | 

_Figure 3 Competition_

![](https://github.com/EBRD-GPA-TC-Facility/Kazakhstan-OCDS-Transformation-and-Analytics/blob/master/Figures/Competition%20dashboard.png)

----

| Dashboard title     | Non-competitive procedures, Single source procedures | 
| :---                             |:---                | 
|Dashboard purpose/problem statement |Presents information about the direct award of public contracts to suppliers identified by contracting authorities without any competition. |
| List graphs displayed            | Buyers rating, rating of participants, items rating, dynamics, share of non-competitive procedures   | 
| List of KPIs are visualised    | Number of lots, lots value, share of non-competitive lots by number, share of non-competitive lots by value * [KPI Methodology](https://github.com/EBRD-GPA-TC-Facility/Kazakhstan-OCDS-Transformation-and-Analytics/blob/master/Documetation%20of%20the%20TC%20Deliverables/20190529_Kazakhstan_KPI_Methodology-%20Public%20Procurement%20Reporting%20Module%20-En.pdf)| 
| List of tables displayed               | None | 
| Filter parameters | Tender publication Date, Buyer only in non-competitive, bidders only in non-competitive | 
| OCDS data required to produce the dashboard              | * [Information about participants](https://standard.open-contracting.org/latest/en/schema/reference/#parties) * [Tender section](https://standard.open-contracting.org/latest/en/schema/reference/#tender) * [Information about lots](https://extensions.open-contracting.org/en/extensions/lots/v1.1.4/) * [Award section](https://standard.open-contracting.org/latest/en/schema/reference/#award)  * [Contract section](https://standard.open-contracting.org/latest/en/schema/reference/#contract)| 
| Intended user  | professional users, policymakers, the government | 

_Figure 4 Non-competitive procedures, Single source procedures_

![](https://github.com/EBRD-GPA-TC-Facility/Kazakhstan-OCDS-Transformation-and-Analytics/blob/master/Figures/Non-competitive%20procedures%20dashboard.png)
