![](media/dashboard.png)

# Download IP <-> Location Data

## Download the IP2Location™ LITE IP-COUNTRY-REGION-CITY-LATITUDE-LONGITUDE-ZIPCODE-TIMEZONE Database

  - https://lite.ip2location.com/database/db11-ip-country-region-city-latitude-longitude-zipcode-timezone

## Download the IP2Location™ LITE IP-ASN Database

  - https://lite.ip2location.com/database-asn

# Import the IP <-> Location Data

## Import the IP2Location™ LITE IP-COUNTRY-REGION-CITY-LATITUDE-LONGITUDE-ZIPCODE-TIMEZONE Database into Kusto

1. Select `Get data` -> `Local file`

  ![](media/getdata-localfile.png)

2. Select `New table`

  ![](media/newtable.png)

3. Name the table `IPLocation`

  ![](media/nametable-iplocation.png)

4. Browse to the IP2Location™ Lite Database File

  ![](media/browse-iplocation.png)

5. Select `Next` once upload is complete

  ![](media/next-iplocation.png)

6. Select `Edit columns`

  ![](media/edit-columns-iplocation.png)

7. Edit Column names as follows, then select `Apply`

  ![](media/column-names-iplocation.png)

8. Select `Finish`

  ![](media/finish-iplocation.png)

9. Select `Close`

  ![](media/close-iplocation.png)

## Import the IP2Location™ LITE IP-ASN Database into Kusto

1. Select `Get data` -> `Local file`

  ![](media/getdata-localfile.png)

2. Select `New table`

  ![](media/newtable.png)

3. Name the table `ASN`

  ![](media/nametable-asn.png)

4. Browse to IP2Location™ ASN File

  ![](media/browse-asn.png)

5. Select `Next` once upload is complete

  ![](media/next-asn.png)

6. Select `Edit columns`

  ![](media/edit-columns-asn.png)

7. Edit Column names as follows, then select `Apply`

  ![](media/column-names-asn.png)

8. Select `Finish`

  ![](media/finish-asn.png)

9. Select `Close`
  
  ![](media/close-asn.png)

## Once complete you will have added the two IP2Location™ Databases
  
  ![](media/database-configured.png)

# Import ADX Dashboard Example

1. Download the sample dashboard [here](dashboard-Call%20Record%20Insights%20Demo%20Dashboard.json).

2. Select `Dashboards` on the Left Rail, Select the dropdown from `New dashboard`, then `Import dashboard from file`
  
  ![](media/import-dashboard.png)

3. Browse to dashboard-Call Record Insights Demo Dashboard.json downloaded from the repo and select Open

  ![](media/browse-dashboard.png)

4. Give the dashboard a name, and select `Create`

  ![](media/create-dashboard.png)

5. The dashboard will be loaded with an error, to resolve, select `Data sources`

  ![](media/loaded.png)

6. Select the pencil icon to edit `CRI`

  ![](media/edit-data-sources.png)

7. Update the `Cluster URI *` to reflect the correct URI for your deployment

  ![](media/update-cluster-uri.png)

8. Select `CallRecordInsights` under the `Database *` dropdown

  ![](media/select-database.png)

9. Select `Apply`, and then `Close`