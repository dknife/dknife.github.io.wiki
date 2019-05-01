``` python
import numpy as np
import pandas as pd

# loading port-mis data
portmis = pd.read_csv('./data/IN_2018_PM.csv', delimiter = ',')

# stripping the leading and trailing spaces in call sign and ship name columns
portmis['호출부호'] = portmis['호출부호'].str.strip()
portmis['선명'] = portmis['선명'].str.strip()

print(portmis.head())
print(portmis.tail())

callsign = portmis[['선명','호출부호']]
callsign = callsign.drop_duplicates()
callsign.sort_values(by=['선명'], inplace=True)

callsign.to_csv("./data/OUT_2018_callSign.csv", encoding="ms949")

```

``` python
import numpy as np
import pandas as pd

# loading port-mis data
callsign = pd.read_csv('./data/OUT_2018_callSign.csv', delimiter = ',', encoding="ms949")
tug01 = pd.read_csv('./data/IN_2018_Tug01.csv', delimiter = ',')
tug02 = pd.read_csv('./data/IN_2018_Tug02.csv', delimiter = ',')

# stripping the leading and trailing spaces in call sign and ship name columns
tug01['본선명'] = tug01['본선명'].str.strip()
tug02['본선명'] = tug02['본선명'].str.strip()

tug01.drop(['신청 특이사항', '작업 특이사항'], axis=1, inplace=True)
tug02.drop(['신청 특이사항', '작업 특이사항'], axis=1, inplace=True)
tug = pd.concat([tug01, tug02])

# 예선료 지급사가 명기되지 않았을 경우 - 예선 신청사로 대체 설정
tug['예선료 지급사'] = np.where(pd.notnull(tug['예선료 지급사']), tug['예선료 지급사'], tug['예선 신청사'])

# adding callsign to Tug shp data
#    by joining Tug data with callsign dataframe
tug = tug.join(callsign.set_index('선명'), on='본선명')

# dropping "unnamed: 0" column
tug = tug.drop('Unnamed: 0', axis=1)
print(tug.tail())

tug = tug.fillna("---")
tug.to_csv("./data/OUT_2018_TugData.csv", encoding="ms949")


noCall = tug[tug['호출부호']=="---"]
print(noCall.head())
noCall.to_csv("./data/OUT_2018_ShipNameMismatch.csv", encoding="ms949")


```