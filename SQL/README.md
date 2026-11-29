## Database Setup & Relationships

```sql
CREATE DATABASE CleanEnergyTransition;
GO

USE CleanEnergyTransition;
GO

-- هنا يكون الكود بدون أي comments
create database energy_project;

use energy_project;
go

select * from dbo.dimcountry;
select * from dbo.dimenergysource;
select * from dbo.dimregion;
select * from dbo.dimscenario;
select * from dbo.dimsector;


select Countryid,count(*) as duplicate_count
from dbo.dimcountry
group by countryid
having count(*)>1;

select Energysourceid,count(*) as duplicate_count
from dbo.dimenergysource
group by energysourceid
having count(*)>1;

select Eegionid,count(*) as duplicate_count
from dbo.dimregion
group by regionid
having count(*)>1;

select Ecenarioid,count(*) as duplicate_count
from dbo.dimscenario
group by scenarioid
having count(*)>1;

select Eectorid,count(*) as duplicate_count
from dbo.dimsector
group by sectorid
having count(*)>1;



alter table dbo.dimcountry
add constraint pk_dimcountry primary key (countryid);

alter table dbo.dimenergysource
add constraint pk_dimenergysource primary key (energysourceid);

alter table dbo.dimregion
add constraint pk_dimregion primary key (regionid);

alter table dbo.dimscenario
add constraint pk_dimscenario primary key (scenarioid);

alter table dbo.dimsector
add constraint pk_dimsector primary key (sectorid);

-----------------------------------------------
-- DimRegion -> DimCountry
ALTER TABLE dbo.dimcountry
ADD CONSTRAINT fk_dimcountry_dimregion
FOREIGN KEY (regionid)
REFERENCES dbo.dimregion(regionid);

-- DimEnergySource Foreign Keys
ALTER TABLE dbo.[FactGenerationCost$]
ADD CONSTRAINT fk_factgenerationcost_energy_source
FOREIGN KEY (EnergySourceID)
REFERENCES dbo.DimEnergySource(EnergySourceID);

ALTER TABLE dbo.FactSectorEnergyConsumption
ADD CONSTRAINT fk_factsectorenergyconsumption_dimenergysource
FOREIGN KEY (EnergySourceID)
REFERENCES dbo.DimEnergySource(EnergySourceID);

ALTER TABLE dbo.FactElectricityGeneration
ADD CONSTRAINT fk_factelectricitygeneration_dimenergysource
FOREIGN KEY (EnergySourceID)
REFERENCES dbo.DimEnergySource(EnergySourceID);

ALTER TABLE dbo.FactEnergyConsumption
ADD CONSTRAINT fk_factenergyconsumption_dimenergysource
FOREIGN KEY (EnergySourceID)
REFERENCES dbo.DimEnergySource(EnergySourceID);

ALTER TABLE dbo.factenergyproduction
ADD CONSTRAINT fk_factenergyproduction_dimenergysource
FOREIGN KEY (energysourceid)
REFERENCES dbo.dimenergysource(energysourceid);

ALTER TABLE dbo.FactCO2Emissions
ADD CONSTRAINT fk_factco2emissions_dimenergysource
FOREIGN KEY (EnergySourceID)
REFERENCES dbo.DimEnergySource(EnergySourceID);

-- DimCountry Foreign Keys
ALTER TABLE dbo.FactCO2Emissions
ADD CONSTRAINT fk_factco2emissions_dimcountry
FOREIGN KEY (CountryID)
REFERENCES dbo.DimCountry(CountryID);

ALTER TABLE dbo.FactEconomicIndicators
ADD CONSTRAINT fk_facteconomicindicators_dimcountry
FOREIGN KEY (CountryID)
REFERENCES dbo.DimCountry(CountryID);

ALTER TABLE dbo.factelectricitygeneration
ADD CONSTRAINT fk_factelectricitygeneration_dimcountry
FOREIGN KEY (countryid)
REFERENCES dbo.dimcountry(countryid);

ALTER TABLE dbo.FactEnergyConsumption
ADD CONSTRAINT fk_factenergyconsumption_dimcountry
FOREIGN KEY (CountryID)
REFERENCES dbo.DimCountry(CountryID);

ALTER TABLE dbo.FactEnergyExports
ADD CONSTRAINT fk_factenergyexports_dimcountry
FOREIGN KEY (CountryID)
REFERENCES dbo.DimCountry(CountryID);

ALTER TABLE dbo.factenergyimports
ADD CONSTRAINT fk_factenergyimports_dimcountry
FOREIGN KEY (countryid)
REFERENCES dbo.dimcountry(countryid);

ALTER TABLE dbo.factenergyproduction
ADD CONSTRAINT fk_factenergyproduction_dimcountry
FOREIGN KEY (countryid)
REFERENCES dbo.dimcountry(countryid);

ALTER TABLE dbo.factenergyforecast
ADD CONSTRAINT fk_factenergyforecast_dimcountry
FOREIGN KEY (countryid)
REFERENCES dbo.dimcountry(countryid);

ALTER TABLE dbo.factinstalledcapacity
ADD CONSTRAINT fk_factinstalledcapacity_dimcountry
FOREIGN KEY (countryid)
REFERENCES dbo.dimcountry(countryid);

ALTER TABLE dbo.factrenewableinvestment
ADD CONSTRAINT fk_factrenewableinvestment_dimcountry
FOREIGN KEY (countryid)
REFERENCES dbo.dimcountry(countryid);

ALTER TABLE dbo.FactSectorEmissions
ADD CONSTRAINT fk_factsectoremissions_dimcountry
FOREIGN KEY (CountryID)
REFERENCES dbo.DimCountry(CountryID);

ALTER TABLE dbo.FactSectorEnergyConsumption
ADD CONSTRAINT fk_factsectorenergyconsumption_dimcountry
FOREIGN KEY (CountryID)
REFERENCES dbo.DimCountry(CountryID);

-- DimSector Foreign Keys
ALTER TABLE dbo.FactSectorEmissions
ADD CONSTRAINT fk_factsectoremissions_dimsector
FOREIGN KEY (SectorID)
REFERENCES dbo.DimSector(SectorID);


alter table dbo.factenergyforecast
add constraint fk_factenergyforecast_dimscenario
foreign key (scenarioid)
references dbo.dimscenario(scenarioid);

alter table dbo.forecasttargetcomparison
add constraint fk_forecasttargetcomparison_dimscenario
foreign key (scenarioid)
references dbo.dimscenario(scenarioid);

alter table dbo.FactEnergyImports
add constraint fk_factenergyimports_dimenergysource
foreign key (EnergySourceID)
references dbo.DimEnergySource(EnergySourceID);

alter table dbo.FactEnergyExports
add constraint fk_factenergyexports_dimenergysource
foreign key (EnergySourceID)
references dbo.DimEnergySource(EnergySourceID);

alter table dbo.FactEnergyPrices
add constraint fk_factenergyprices_dimenergysource
foreign key (EnergySourceID)
references dbo.DimEnergySource(EnergySourceID);


alter table dbo.FactEnergyForecast
add constraint fk_factenergyforecast_dimenergysource
foreign key (EnergySourceID)
references dbo.DimEnergySource(EnergySourceID);

alter table dbo.FactInstalledCapacity
add constraint fk_factinstalledcapacity_dimenergysource
foreign key (EnergySourceID)
references dbo.DimEnergySource(EnergySourceID);

alter table dbo.FactRenewableInvestment
add constraint fk_factrenewableinvestment_dimenergysource
foreign key (EnergySourceID)
references dbo.DimEnergySource(EnergySourceID);


alter table dbo.FactSectorEnergyConsumption
add constraint fk_factsectorenergyconsumption_dimsector
foreign key (SectorID)
references dbo.DimSector(SectorID);



