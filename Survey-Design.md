The UNPS is a nationally representative, annual panel-survey carried out over twelve-months. The survey is conducted in two visits to account for the two cropping seasons of the country. Visits are normally done in six month intervals. The UNPS strata of representativeness include *(i) Kampala City, (ii) Other Urban Areas, (iii) Central Rural, (iv) Eastern Rural, (v) Western Rural, and (vi) Northern Rural*. 

The attrition/retention figures for the survey are below.

| Year    | Retained | Attrited |
|---------|----------|----------|
| 2005/06 | 3,123    |          |
| 2009/10 | 2,975    | 148      |
| 2010/11 | 2,716    | 259      |  
| 2011/12 | 2,809    |          |  


To survey set the data in Stata use the following commmands:  
```{stata}
* Merge in the data with sampling information
mmerge HHID using "$hhdata\GSEC1.dta"

* Keep records that match (at the HH level)
keep if _m==3

* Survey set the data to account for complex sampling design in variance calculations
svyset comm [pweight=wgt10], strata(stratum) singleunit(centered)  
```

The UNPS [2009-10 Basic Information Document](http://siteresources.worldbank.org/INTLSMS/Resources/3358986-1233781970982/5800988-1265043582346/UNPS_2009_10_BID_rev_2014.pdf) contains detailed information on the UNPS survey design and methodology for the underlying calculation of the panel sampling weights.