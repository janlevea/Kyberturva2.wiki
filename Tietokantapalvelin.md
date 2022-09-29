# SQL Server
Verkkoon on asennettu tietokantapalvelin **DBServer1**, joka käyttää Microsoft SQL Server Standard 2019 tietokantamoottoria.

```
Asennushakemisto: C:\Program Files\Microsoft SQL Server\
(C:\Program Files (x86)\Microsoft SQL Server\)

Instanssi: MSSQLSERVER

Sys DB-dir: C:\Program Files\Microsoft SQL Server\MSSQL15.MSSQLSERVER\MSSQL\Data
User DB dir: C:\Program Files\Microsoft SQL Server\MSSQL15.MSSQLSERVER\MSSQL\Data
User DB-log dir: C:\Program Files\Microsoft SQL Server\MSSQL15.MSSQLSERVER\MSSQL\Data
Backup-dir: C:\Program Files\Microsoft SQL Server\MSSQL15.MSSQLSERVER\MSSQL\Backup

Analysis Data: C:\Program Files\Microsoft SQL Server\MSAS15.MSSQLSERVER\OLAP\Data
Analysis Log: C:\Program Files\Microsoft SQL Server\MSAS15.MSSQLSERVER\OLAP\Log
Analysis Temp: C:\Program Files\Microsoft SQL Server\MSAS15.MSSQLSERVER\OLAP\Temp
Analysis Backup: C:\Program Files\Microsoft SQL Server\MSAS15.MSSQLSERVER\OLAP\Backup

Asennuksen initiaalisaatiotiedosto: C:\Program Files\Microsoft SQL Server\150\Setup Bootstrap\Log\20220922_112529\ConfigurationFile.ini
```
Täydellinen konfiguraatio löytyy [tästä](https://github.com/janlevea/Kyberturva2/blob/main/docs/SQLServerConfiguration.ini).

## SQL Server -palvelutilit
Tietokantapalvelimen keskitettyä hallintaa varten luotiin seuraavat tunnukset:


| Name | Type | Description |
| ---- | ---- | ----------- |
| DBAgent | User | Hallinta-agentti |
| DBAnalysis | User | SQL Server Analysis Service |
| DBIntegration | User | SQL Integration Services (SIS) |
| DBServer | User | SQL Server Database engine |

Kaikkien palvelutunnusten salasana on: `Q2werty`.

Palvelutunnukset voidaan luoda käyttämällä [tätä tiedostoa](https://github.com/janlevea/Kyberturva2/blob/main/docs/Palvelutilit.txt).

## Palomuuri
Tietokantapalvelimen paikalliseen palomuuriin on tehty sääntö `SQL Server`, joka sallii sisääntulevan liikenteen TCP-porttiin `1433`.

| Name | Group | Profile | Enabled | Action | Override | Program | Local Address | Remote Address | Protocol | Local Port | Remote Port | Authorized Users | Authorized Computers | Authorized Local Principals | Local User Owner | Application Package |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SQL Server | | Domain | Yes |	Allow | No | Any | Any | Any | TCP | 1433 | Any | Any | Any | Any | Any | Any | 	

Palomuurisäännön asetukset löytyvät [tästä](https://github.com/janlevea/Kyberturva2/blob/main/docs/FirewallRuleSQLServer.csv).

## SQL Server protokollat
Palvelimella on käytössä seuraavat protokollat:

| Protocol Name | Status |
| --- | --- |
| Shared Memory | Enabled |
| Named Pipes | Enabled |
| TCP/IP | Enabled |

Management Studio ja muut asiakasohjelmistot käyttävät seuraavia protokollia: 
| Name | Order | Enabled |
| --- | --- | --- | 
| Shared Memory | 1 | Enabled |
| TCP/IP | 2 | Enabled |
| Named Pipes | 3 | Enabled |

