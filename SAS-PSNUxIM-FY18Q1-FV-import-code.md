***import the PSNUxIM factView. Change path in infile statement as needed****;
data psnuim;
infile "C:\Users\lqa9\Desktop\Q1 Data\ICPI_FactView_PSNU_IM_20180215_v1_3.txt"
delimiter='09'x MISSOVER DSD lrecl=32767 firstobs=2;

informat Region $255. ;
informat RegionUID $50. ;
informat OperatingUnit $255. ;
informat OperatingUnitUID $50. ;
informat CountryName $255. ;
informat SNU1 $255. ;
informat SNU1Uid $50. ;
informat PSNU $255. ;
informat PSNUuid $50. ;
informat CurrentSNUPrioritization $26. ;
informat typeMilitary $1. ;
informat mechanismUID $28. ;
informat PrimePartner $250. ;
informat FundingAgency $30. ;
informat MechanismID BEST32.;
informat ImplementingMechanismName $350. ;
informat dataElementUID $255. ;
informat indicator $255. ;
informat numeratorDenom $2. ;
informat indicatorType $25. ;
informat disaggregate $50. ;
informat standardizeddisaggregate $55. ;
informat categoryOptionComboUID $255. ;
informat categoryOptionComboName $50. ;
informat Age $50. ;
informat Sex $50. ;
informat resultStatus $50. ;
informat otherDisaggregate $50. ;
informat coarseDisaggregate $50. ;
informat modality $50.;
informat isMCAD $15.; 
informat FY2015Q2 BEST32.;
informat FY2015Q3 BEST32.;
informat FY2015Q4 BEST32.;
informat FY2015APR BEST32.;
informat FY2016_TARGETS BEST32.;
informat FY2016Q1 BEST32.;
informat FY2016Q2 BEST32.;
informat FY2016Q3 BEST32.;
informat FY2016Q4 BEST32.;
informat FY2016APR BEST32.;
informat FY2017_Targets BEST32.;
informat FY2017Q1 BEST32.;
informat FY2017Q2 BEST32.;
informat FY2017Q3 BEST32.;
informat FY2017Q4 BEST32.;
informat FY2017APR BEST32.;
informat FY2018_TARGETS BEST32.;
informat FY2018Q1 BEST32.;



format Region $255. ;
format RegionUID $50. ;
format OperatingUnit $255. ;
format OperatingUnitUID $50. ;
format CountryName $255. ;
format SNU1 $255. ;
format SNU1Uid $50. ;
format PSNU $255. ;
format PSNUuid $50. ;
format CurrentSNUPrioritization $26. ;
format typeMilitary $1. ;
format mechanismUID $28. ;
format PrimePartner $250. ;
format FundingAgency $30. ;
format MechanismID BEST32.;
format ImplementingMechanismName $350. ;
format dataElementUID $255. ;
format indicator $255. ;
format numeratorDenom $2. ;
format indicatorType $25. ;
format disaggregate $50. ;
format standardizeddisaggregate $55. ;
format categoryOptionComboUID $255. ;
format categoryOptionComboName $50. ;
format Age $50. ;
format Sex $50. ;
format resultStatus $50. ;
format otherDisaggregate $50. ;
format coarseDisaggregate $50. ;
format modality $50.;
format isMCAD $15.; 
format FY2015Q2 BEST32.;
format FY2015Q3 BEST32.;
format FY2015Q4 BEST32.;
format FY2015APR BEST32.;
format FY2016_TARGETS BEST32.;
format FY2016Q1 BEST32.;
format FY2016Q2 BEST32.;
format FY2016Q3 BEST32.;
format FY2016Q4 BEST32.;
format FY2016APR BEST32.;
format FY2017_Targets BEST32.;
format FY2017Q1 BEST32.;
format FY2017Q2 BEST32.;
format FY2017Q3 BEST32.;
format FY2017Q4 BEST32.;
format FY2017APR BEST32.;
format FY2018_TARGETS BEST32.;
format FY2018Q1 BEST32.;



input 
Region $
RegionUID $
OperatingUnit $
OperatingUnitUID $
CountryName $
SNU1 $
SNU1Uid $
PSNU $
PSNUuid $
CurrentSNUPrioritization $
typeMilitary $
mechanismUID $
PrimePartner $
FundingAgency $
MechanismID 
ImplementingMechanismName $
dataElementUID $
indicator $
numeratorDenom $
indicatorType $
disaggregate $
standardizeddisaggregate $
categoryOptionComboUID $
categoryOptionComboName $
Age $
Sex $
resultStatus $
otherDisaggregate $
coarseDisaggregate $
modality $
isMCAD $
FY2015Q2 
FY2015Q3 
FY2015Q4 
FY2015APR 
FY2016_TARGETS 
FY2016Q1 
FY2016Q2 
FY2016Q3 
FY2016Q4
FY2016APR
FY2017_Targets
FY2017Q1
FY2017Q2
FY2017Q3
FY2017Q4
FY2017APR
FY2018_TARGETS
FY2018Q1;

run;

