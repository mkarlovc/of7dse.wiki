It is hard to determine causality of phenomenons. What we can do is to observe events and analyse their co-occurrence. Another approach is to analyse the structure and composition of events to give more information about them. 

## Data sources
### Spin
Spin is a dataset by Republic of Slovenia, Ministry of Defence, Administration for civil protection and disaster relief. The data set is publicly available at http://spin.sos112.si/spin2/javno/.  
Get the data by:

1. going to the app: http://spin.sos112.si/spin2/javno/
2. selecting only "car accidents"
3. turning on developement console with network monitoring
4. copying GET request url from developement console
5. replacing the day parameter and setting it to 100000, which gives data for more than 10 previous years (11.42)

### Statistical office
The from Republic of Slovenia, Statistical office is available at the following [source](pxweb.stat.si/pxweb/Diaalog/varval.asp?ma=2222001S&ti=&path=../Database/Ekonomsko/22_transport/07_22220_cestno_prometne_nesrece/&lang=2). 
## Exploratory analysis
* Count the number of car accidents by years:
`for i in {2000..2017} ; do printf $i'\t'; cat ../data/spin.csv | awk '$2 ~ /'$i'/' | wc -l; done`
* Count number of accidents with keyword death (smrt): `for i in {2000..2017} ; do printf $i'\t'; cat ../data/spin.csv | awk '$2 ~ /'$i'/' | grep smrt | wc -l; done`
