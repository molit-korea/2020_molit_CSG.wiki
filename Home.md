안녕하세요. COVID-19상황을 적절히 평가하고, 이를 바탕으로 국민의 안전한 이동을 도모하는 아이디어를 생각해보았습니다.
이번 아이디어는 특히 도보/ 대중교통 시 사용할 수 있을 것으로 기대합니다. 
감사합니다.

--- 

제출물의 용량제한으로 부득이 Folium 지도 애니메이션을 gif파일로 대체하였습니다. 

원본은 https://colab.research.google.com/drive/1bfqolt23zlTydp-0HHDIdjzFIroIxRGy?usp=sharing 에서 확인하실 수 있습니다.

#COVID-19 행위기반 안전도 산출 및 응용 안녕하세요. 저희는 이번 대회에서 코로나 시대 국민들의 안전한 이동을 돕기위해서 데이터 예측이 아닌 분석에 중점을 두어, '행위'를 기반으로 각 건물 별 안전도를 평가하고, 이를 이용한 Application으로 길찾기와 장소추천을 생각해보았습니다.

사용한 외부데이터 및 API:

* 서울시 주민등록인구 (연령별/동별) 통계 2020년 1/4 분기(공공데이터) http://data.seoul.go.kr/dataList/10727/S/2/datasetView.do
* 서울시 주민등록인구 (연령별/구별) 통계 2020년 1/4 분기(공공데이터) http://data.seoul.go.kr/dataList/10718/S/2/datasetView.do
* 서울시 주민등록인구 (성별/구별) 통계 2020년 1/4분기 (공공데이터) http://data.seoul.go.kr/dataList/419/S/2/datasetView.do
* 한국 주민등록인구 (시별) 통계 2020년 3월 (KOSIS) http://kosis.kr/statHtml/statHtml.do?orgId=101&tblId=DT_1B040A3&conn_path=I2
* SKT에서 제공하는 서울시 동 중심 좌표 데이터 : https://www.bigdatahub.co.kr/product/view.do?pid=1000907 (비상업적 목적으로 사용 가능)
* 소상공인시장진흥공단_상가(상권)정보_서울 https://www.data.go.kr/data/15059995/fileData.do
* 서울특별시 병원 인허가 정보 https://data.seoul.go.kr/dataList/OA-16479/S/1/datasetView.do
* 서울특별시_성동구_종교시설현황 https://www.data.go.kr/data/15032591/fileData.do
* 국토교통부 V World geo coder API http://www.vworld.kr/dev/v4dv_geocoderguide2_s001.do
* OSRM API http://project-osrm.org/

목차

0. Package Install 및 Import

1. Covid 19 분석 및 시각화

  1.1 데이터 전처리

  1.2 COVID19 시각화

  1.3 COVID 19 카테고리 분석

2. 안전도 산출

  2.1 데이터 전처리

  2.2 안전도 계산

  2.3 안전도 분석

  2.4 안전도 시각화

Application 1: 안전도 길 찾기

Application 2: 안전도 기반 장소추천

결론

## Package Install 및 Import

사용환경 : Google colab pro

<pre>
<code>
from google.colab import drive
drive.mount('/content/drive')
</code>
</pre>

Drive already mounted at /content/drive; to attempt to forcibly remount, call drive.mount("/content/drive", force_remount=True).

<pre>
<code>
!pip install geopandas
!pip install haversine
!pip install selenium
</code>
</pre>

<pre>
Requirement already satisfied: geopandas in /usr/local/lib/python3.6/dist-packages (0.8.1)
Requirement already satisfied: pyproj>=2.2.0 in /usr/local/lib/python3.6/dist-packages (from geopandas) (2.6.1.post1)
Requirement already satisfied: fiona in /usr/local/lib/python3.6/dist-packages (from geopandas) (1.8.13.post1)
Requirement already satisfied: pandas>=0.23.0 in /usr/local/lib/python3.6/dist-packages (from geopandas) (1.0.5)
Requirement already satisfied: shapely in /usr/local/lib/python3.6/dist-packages (from geopandas) (1.7.1)
Requirement already satisfied: attrs>=17 in /usr/local/lib/python3.6/dist-packages (from fiona->geopandas) (20.1.0)
Requirement already satisfied: click-plugins>=1.0 in /usr/local/lib/python3.6/dist-packages (from fiona->geopandas) (1.1.1)
Requirement already satisfied: click<8,>=4.0 in /usr/local/lib/python3.6/dist-packages (from fiona->geopandas) (7.1.2)
Requirement already satisfied: cligj>=0.5 in /usr/local/lib/python3.6/dist-packages (from fiona->geopandas) (0.5.0)
Requirement already satisfied: munch in /usr/local/lib/python3.6/dist-packages (from fiona->geopandas) (2.5.0)
Requirement already satisfied: six>=1.7 in /usr/local/lib/python3.6/dist-packages (from fiona->geopandas) (1.15.0)
Requirement already satisfied: pytz>=2017.2 in /usr/local/lib/python3.6/dist-packages (from pandas>=0.23.0->geopandas) (2018.9)
Requirement already satisfied: python-dateutil>=2.6.1 in /usr/local/lib/python3.6/dist-packages (from pandas>=0.23.0->geopandas) (2.8.1)
Requirement already satisfied: numpy>=1.13.3 in /usr/local/lib/python3.6/dist-packages (from pandas>=0.23.0->geopandas) (1.18.5)
Requirement already satisfied: haversine in /usr/local/lib/python3.6/dist-packages (2.2.0)
Requirement already satisfied: selenium in /usr/local/lib/python3.6/dist-packages (3.141.0)
Requirement already satisfied: urllib3 in /usr/local/lib/python3.6/dist-packages (from selenium) (1.24.3)
</pre>

<pre>
<code>
import pandas as pd 
import numpy as np
import matplotlib as mpl
import matplotlib.pyplot as plt
import matplotlib.font_manager as fm
import seaborn as sns
import requests
import json
import datetime
import folium
import time
import geopandas as gpd
from folium import plugins
from branca.element import Template, MacroElement
from pyproj import Transformer
from tqdm import tqdm
#구모 양인 지구 위에서의 최단 거리를 구하기 위해서는 Haversine Formula를 써야 합니다.
from haversine import haversine
from selenium import webdriver
</code>
</pre>

<pre>
<code>
#font 설치 (Font 설치 후 반드시 런타임 다시실행할 것 (Crtl+M))
%config InlineBackend.figure_format = 'retina' 
!apt -qq -y install fonts-nanum
fontpath = '/usr/share/fonts/truetype/nanum/NanumBarunGothic.ttf'
font = fm.FontProperties(fname=fontpath, size=9)
plt.rc('font', family='NanumBarunGothic') 
mpl.font_manager._rebuild()
%matplotlib inline
</code>
</pre>

fonts-nanum is already the newest version (20170925-1).

The following package was automatically installed and is no longer required:

  libnvidia-common-440

Use 'apt autoremove' to remove it.

0 upgraded, 0 newly installed, 0 to remove and 39 not upgraded.

## 1. Covid 19 분석 및 시각화

###1-1. 데이터 전처리

서울시 인구 전처리

<pre>
<code>
#서울시 주민등록인구 (연령별/동별) 통계 2020년 1/4 분기(공공데이터) http://data.seoul.go.kr/dataList/10727/S/2/datasetView.do
seoul_age= pd.DataFrame(pd.read_csv('/content/drive/My Drive/hakerton/COVID_19/Seoul_age.txt', sep='\t'))
#서울시 주민등록인구 (연령별/구별) 통계 2020년 1/4 분기(공공데이터) http://data.seoul.go.kr/dataList/10718/S/2/datasetView.do
seoul_age_gu =pd.DataFrame(pd.read_csv('/content/drive/My Drive/hakerton/COVID_19/Seoul_age(gu).txt', sep='\t'))
#서울시 주민등록인구 (성별/구별) 통계 2020년 1/4분기 (공공데이터) http://data.seoul.go.kr/dataList/419/S/2/datasetView.do
seoul_sex = pd.DataFrame(pd.read_csv('/content/drive/My Drive/hakerton/COVID_19/Seoul_sex(gu).txt', sep='\t'))
#한국 주민등록인구 (시별) 통계 2020년 3월 (KOSIS) http://kosis.kr/statHtml/statHtml.do?orgId=101&tblId=DT_1B040A3&conn_path=I2
korea_age = pd.DataFrame(pd.read_excel('/content/drive/My Drive/hakerton/COVID_19/korea_age.xlsx'))
</code>
</pre>

<pre>
<code>
#서울시 전체 연령대별 인구 파악을 위한 전처리
seoul_age_total = seoul_age.iloc[0,:]                                           #전체 통계 가져옴
seoul_age_total = pd.DataFrame(seoul_age_total)                                 #dataFrame으로 변환
seoul_age_total.drop(['기간','자치구','동','구분','계'],axis=0,inplace=True)    #필요없는 부분 drop
seoul_age_total= seoul_age_total.reset_index().rename(columns={"index": "age"}) #index를 가져옴
seoul_age_total.columns = ['age','counts']                                      #열 이름 재설정

#자리수 구분을 위한 ','가 str이라서 정수로 만들어줌
seoul_age_total['counts_1'] = seoul_age_total.counts.str.split(',').str[0]
seoul_age_total['counts_2'] = seoul_age_total.counts.str.split(',').str[1]
seoul_age_total['counts'] = seoul_age_total[['counts_1','counts_2']].apply(lambda x:''.join(x),axis=1)
seoul_age_total['counts'] = seoul_age_total['counts'].astype(int)
seoul_age_total.drop(['counts_1','counts_2'],axis=1,inplace=True)
</code>
</pre>

<pre>
<code>
#나이가 5세단위로 묶여 있어서, 10세단위로 묶어줌 (코로나 데이터가 10세단위라 비교하기 위해서)
#!! Covid19에 100세 이상은 따로 표기가 안되기 때문에, 마찬가지로 90대 이상으로 묶음
seoul_age_total['age'].replace(
    to_replace=list(seoul_age_total['age'].unique()),
    value=['0s', '0s', '10s', '10s', '20s', '20s', '30s','30s', '40s', '40s', '50s', '50s', '60s','60s', '70s', '70s', '80s','80s','90s','90s','90s'],
    inplace=True)
</code>
</pre>

<pre>
<code>
#연령대별로 통계를 내준 뒤, 인덱스 정렬
seoul_age_total = (seoul_age_total.groupby('age').sum().reset_index().rename(columns={"index": "age"})).sort_values(by=['age'], axis=0)
seoul_age_total['counts'] = (seoul_age_total['counts'] / seoul_age_total['counts'].sum()) * 100
</code>
</pre>

<pre>
<code>
#서울시 전체 남성/ 여성 인구 집계
seoul_sex_whole = seoul_sex.iloc[0:3,0:6]
seoul_sex_whole.drop(['기간','자치구','세대','인구'],axis=1,inplace=True)
seoul_sex_whole.drop([0,1],axis=0,inplace=True)
seoul_sex_whole.reset_index(drop=True,inplace=True)
seoul_sex_whole.columns=['남자','여자']
seoul_sex_whole=seoul_sex_whole.T.reset_index()
seoul_sex_whole.columns=['sex','counts']
#counts int로 만들어주기
seoul_sex_whole['counts_1'] = seoul_sex_whole.counts.str.split(',').str[0]
seoul_sex_whole['counts_2'] = seoul_sex_whole.counts.str.split(',').str[1]
seoul_sex_whole['counts_3'] = seoul_sex_whole.counts.str.split(',').str[2]
seoul_sex_whole['counts'] = seoul_sex_whole[['counts_1','counts_2','counts_3']].apply(lambda x:''.join(x),axis=1)
seoul_sex_whole['counts'] = seoul_sex_whole['counts'].astype(int)
seoul_sex_whole.drop(['counts_1','counts_2','counts_3'],axis=1,inplace=True)
# 비율(%)로 나타내기
seoul_sex_whole['counts'] = (seoul_sex_whole['counts'] / seoul_sex_whole['counts'].sum()) * 100
</code>
</pre>

한국 인구 전처리

<pre>
<code>
korea_age.columns=('행정구역(시군구)별','총인구수 (명)','남자인구수 (명)','여자인구수 (명)')
#성별 한국 인구
korea_age_sex = pd.DataFrame(korea_age.loc[1,['남자인구수 (명)', '여자인구수 (명)']])
korea_age_sex = korea_age_sex.reset_index()
korea_age_sex.columns = ['sex','counts']
korea_age_sex['counts'] = korea_age_sex['counts']/korea_age_sex['counts'].sum() * 100 
korea_age_sex.set_index('sex',inplace=True)
</code>
</pre>

<pre>
<code>
#지역별 한국인구
korea_province = pd.DataFrame(korea_age.drop([0,1], axis=0))
korea_province['총인구수 (명)'] = (korea_province['총인구수 (명)'] / korea_age.loc[1,'총인구수 (명)']) *100
</code>
</pre>

서울시 유동인구 데이터 전처리

<pre>
<code>
adstrd_master_file = '/content/drive/My Drive/hakerton/fpopl_2020/adstrd_master.csv'                #코드 마스터 파일
fpopl_2020_file='/content/drive/My Drive/hakerton/fpopl_2020/fpopl_2020.csv'                        #유동인구 파일
adstrd_master = pd.read_csv(adstrd_master_file, sep=',')
fpopl_2020= pd.read_csv(fpopl_2020_file, sep=',')
adstrd=pd.DataFrame(adstrd_master)
fpopl = pd.DataFrame(fpopl_2020)
adstrd=adstrd[adstrd['brtc_nm'] == '서울특별시']
yudong = fpopl.merge(adstrd,on='adstrd_code', how='outer')       #병합
</code>
</pre>

<pre>
<code>
# data from SKT :  https://www.bigdatahub.co.kr/product/view.do?pid=1000907 , SKT에서 제공하는 동 좌표 데이터 (비상업적 목적으로 사용 가능)
appKey = #키는 비공개합니다.
url = 'https://api.bigdatahub.co.kr/v1/datahub/datasets/search.json?pid=1000907'
params = {'TDCAccessKey': appKey,'$page':1,'$count':500} 
res = requests.get(url, params=params)
print(res.status_code)
</code>
</pre>

200

<pre>
<code>
locdata = res.json()
locdata=pd.DataFrame(locdata['entry'])
del locdata['시']
del locdata['구']
locdata.columns=['adstrd_nm','longitude','latitude']
#누락된 데이터 수기로 추가함, 기존데이터와 이름 맞춰줌 면목3.8동 -> 면목제3.8동
locdata.loc[423] = {'adstrd_nm': '항동','longitude':'126.8236562','latitude':'37.4810222'}
locdata.iloc[99, 0] = '면목제3.8동'
locdata.loc[424] = {'adstrd_nm' : '위례동', 'longitude': '127.141418', 'latitude' : '37.479289'}
</code>
</pre>

<pre>
<code>
yudong_map = yudong.merge(locdata, on='adstrd_nm', how='outer') #병합
</code>
</pre>

<pre>
<code>
#tmzon_se_code의 0, 1, 2 ...등을 0000 0100 0200 등으로 변경
yudong_map['tmzon_se_code']= yudong_map['tmzon_se_code'].replace({0:'0000',1:'0100',2:'0200',3:'0300',4:'0400',5:'0500',6:'0600',7:'0700',8:'0800',9:'0900',10:'1000',
                                                                  11:'1100',12:'1200',13:'1300',14:'1400',15:'1500',16:'1600',17:'1700',18:'1800',19:'1900',20:'2000',
                                                                  21:'2100',22:'2200',23:'2300'})

#베이스 년도 int형태로 변환 (날짜별로 필터링하기 위해서)
yudong_map['base_ymd'] = yudong_map['base_ymd'].astype(int)

#3월4일(평일)데이터, 3월7일(주말)데이터 추출
yudong_wk = yudong_map.drop(yudong_map.loc[yudong_map['base_ymd']!=20200304].index)
yudong_wknd = yudong_map.drop(yudong_map.loc[yudong_map['base_ymd']!=20200307].index)

#타입 str로 변경
yudong_wk['tmzon_se_code'] = yudong_wk['tmzon_se_code'].astype(str)
yudong_wk['base_ymd'] = yudong_wk['base_ymd'].astype(str)
yudong_wknd['tmzon_se_code'] = yudong_wknd['tmzon_se_code'].astype(str)
yudong_wknd['base_ymd'] = yudong_wknd['base_ymd'].astype(str)

#새로운 time 컬럼에 시간 병합
yudong_wk['time'] = yudong_wk[['base_ymd','tmzon_se_code']].apply(lambda x:' '.join(x),axis=1)
yudong_wknd['time'] = yudong_wknd[['base_ymd','tmzon_se_code']].apply(lambda x:' '.join(x),axis=1)

#시간데이터로 변환
yudong_wk['time'] = pd.to_datetime(yudong_wk['time'])
yudong_wknd['time'] = pd.to_datetime(yudong_wknd['time'])

#time을 index로 설정
yudong_wk = yudong_wk.set_index('time')
yudong_wknd = yudong_wknd.set_index('time')
</code>
</pre>

<pre>
<code>
#1 시각화 하기 위해 필요 정보 pivot table로 추출
pivot_wk = yudong_wk.pivot_table('popltn_cascnt', index=['adstrd_nm','latitude', 'longitude', 'sexdstn_se_code', yudong_wk.index]).reset_index()
pivot_wknd = yudong_wknd.pivot_table('popltn_cascnt', index=['adstrd_nm','latitude', 'longitude', 'sexdstn_se_code', yudong_wknd.index]).reset_index()

#남여 데이터 분리
male_pivot_wk = pivot_wk.drop(pivot_wk.loc[pivot_wk['sexdstn_se_code']!='M'].index)
female_pivot_wk = pivot_wk.drop(pivot_wk.loc[pivot_wk['sexdstn_se_code']!='F'].index)
male_pivot_wknd = pivot_wknd.drop(pivot_wknd.loc[pivot_wknd['sexdstn_se_code']!='M'].index)
female_pivot_wknd = pivot_wknd.drop(pivot_wknd.loc[pivot_wknd['sexdstn_se_code']!='F'].index)

#type 변경
male_pivot_wk['popltn_cascnt']=male_pivot_wk['popltn_cascnt'].astype(int)
female_pivot_wk['popltn_cascnt']=female_pivot_wk['popltn_cascnt'].astype(int)
male_pivot_wknd['popltn_cascnt']=male_pivot_wknd['popltn_cascnt'].astype(int)
female_pivot_wknd['popltn_cascnt']=female_pivot_wknd['popltn_cascnt'].astype(int)
</code>
</pre>

<pre>
<code>
#색 지정
male_pivot_wk['fillColor'] = '#5357c6'
male_pivot_wk.loc[male_pivot_wk['popltn_cascnt']<1500 , 'fillColor'] = '#5389c6'
male_pivot_wk.loc[male_pivot_wk['popltn_cascnt']<1000 , 'fillColor'] = '#53b9c6'
male_pivot_wk.loc[male_pivot_wk['popltn_cascnt']<500 , 'fillColor'] = '#93bec2'
male_pivot_wk.loc[male_pivot_wk['popltn_cascnt']<250 , 'fillColor'] = '#586065'

female_pivot_wk['fillColor'] = '#c65366'
female_pivot_wk.loc[female_pivot_wk['popltn_cascnt']<1500 , 'fillColor'] = '#c65381'
female_pivot_wk.loc[female_pivot_wk['popltn_cascnt']<1000 , 'fillColor'] = '#c653b7'
female_pivot_wk.loc[female_pivot_wk['popltn_cascnt']<500 , 'fillColor'] = '#c293b5'
female_pivot_wk.loc[female_pivot_wk['popltn_cascnt']<250 , 'fillColor'] = '#586065'

male_pivot_wknd['fillColor'] = '#5357c6'
male_pivot_wknd.loc[male_pivot_wknd['popltn_cascnt']<1500 , 'fillColor'] = '#5389c6'
male_pivot_wknd.loc[male_pivot_wknd['popltn_cascnt']<1000 , 'fillColor'] = '#53b9c6'
male_pivot_wknd.loc[male_pivot_wknd['popltn_cascnt']<500 , 'fillColor'] = '#93bec2'
male_pivot_wknd.loc[male_pivot_wknd['popltn_cascnt']<250 , 'fillColor'] = '#586065'

female_pivot_wknd['fillColor'] = '#c65366'
female_pivot_wknd.loc[female_pivot_wknd['popltn_cascnt']<1500 , 'fillColor'] = '#c65381'
female_pivot_wknd.loc[female_pivot_wknd['popltn_cascnt']<1000 , 'fillColor'] = '#c653b7'
female_pivot_wknd.loc[female_pivot_wknd['popltn_cascnt']<500 , 'fillColor'] = '#c293b5'
female_pivot_wknd.loc[female_pivot_wknd['popltn_cascnt']<250 , 'fillColor'] = '#586065'
</code>
</pre>

<pre>
<code>
#json data 생성 함수 (성별 구분)
def create_geojson_features (df):
    features = []
    
    for _, row in df.iterrows():
        feature = {
            'type': 'Feature',
            'geometry' : {
                'type':'Point',
                'coordinates':[float(row['longitude']),float(row['latitude'])]
            },
            'properties': {
                'time' : pd.to_datetime(row['time'],unit='h').__str__(),
                'style' : {'color':''},
                'icon' : 'circle',
                'sex' : row['sexdstn_se_code'],
                'iconstyle':{
                    'fillColor': row['fillColor'],
                    'fillOpacity': 0.6,
                    'stroke' : 'true',
                    'radius': row['popltn_cascnt'] * 0.05
                }
            }
        }
        features.append(feature)
    return features
</code>
</pre>

Covid 19 (1.20~ 6.30) 데이터 전처리

<pre>
<code>
covid_info=pd.DataFrame(pd.read_csv('/content/drive/My Drive/hakerton/COVID_19/PatientInfo.csv',sep=','))
covid_case = pd.DataFrame(pd.read_csv("/content/drive/My Drive/hakerton/COVID_19/Case.csv",sep=','))
</code>
</pre>

###1-2. COVID 19 시각화

케이스 별 감염자 수

<pre>
<code>
covid_wholecase_count =pd.DataFrame((covid_case['confirmed'].groupby(covid_case['infection_case'])).sum())
covid_wholecase_count.reset_index(inplace=True)
covid_wholecase_count['confirmed'] = (covid_wholecase_count['confirmed'] / covid_wholecase_count['confirmed'].sum()) * 100
covid_wholecase_count.sort_values(by=['confirmed'], axis=0, ascending=False, inplace=True)
covid_wholecase_count.reset_index(drop=True, inplace=True)
</code>
</pre>

<pre>
<code>
figure,((ax,ax2)) = plt.subplots(nrows=2, ncols=1, sharex=True)
figure.set_size_inches(12,5)
sns.barplot(data=covid_wholecase_count.loc[:9], x="infection_case", y="confirmed", ax=ax)
sns.barplot(data=covid_wholecase_count.loc[:9], x="infection_case", y="confirmed", ax=ax2)
ax.set_ylim(40,60)
ax2.set_ylim(0, 13)
ax.xaxis.set_visible(False)
plt.ylabel('')
ax.spines['bottom'].set_visible(False)
ax2.spines['top'].set_visible(False)
ax.xaxis.tick_top()
ax.tick_params(labeltop=False)  # don't put tick labels at the top
ax2.xaxis.tick_bottom()
d = .005  # how big to make the diagonal lines in axes coordinates
# arguments to pass to plot, just so we don't keep repeating them
kwargs = dict(transform=ax.transAxes, color='k', clip_on=False)
ax.plot((-d, +d), (-d, +d), **kwargs)        # top-left diagonal
ax.plot((1 - d, 1 + d), (-d, +d), **kwargs)  # top-right diagonal
kwargs.update(transform=ax2.transAxes)  # switch to the bottom axes
ax2.plot((-d, +d), (1 - d, 1 + d), **kwargs)  # bottom-left diagonal
ax2.plot((1 - d, 1 + d), (1 - d, 1 + d), **kwargs)  # bottom-right diagonal
ax.set(title="감염케이스 별 감염자 수 비율 (상위 10개, 1월 20일~ 6월 30일)", ylabel='감염자 수 비율(%)')
ax2.set(xlabel="감염 사례")
plt.xticks(rotation=90)
plt.show()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105666083-cf345080-5f1b-11eb-867e-c82392399be5.png)

케이스별로는 신천지 관련 코로나 19 환자가 압도적으로 많았고 (약 45%) 환자와 직접 접촉(약 12.5%), 기타(약 10%), 해외유입(약 8%) 등이 뒤를 이었습니다. (전체의 약 75%)

다음으로는 개별 감염 이외에 집단 감염 사례만 추출해보았습니다.

<pre>
<code>
#집단 감염 사례 추출
covid_wholecase_count_group = covid_case[covid_case['group'] == True].copy()
covid_wholecase_count_group.drop([' case_id','province','city','group','latitude','longitude'],axis=1,inplace=True)
covid_wholecase_count_group= pd.DataFrame((covid_wholecase_count_group['confirmed'].groupby(covid_wholecase_count_group['infection_case'])).sum()) #코로나 확진자 수를 케이스별로 통합
covid_wholecase_count_group.reset_index(inplace=True)
covid_wholecase_count_group['confirmed'] = (covid_wholecase_count_group['confirmed'] / covid_wholecase_count_group['confirmed'].sum()) * 100 # %로 표기
covid_wholecase_count_group.sort_values(by=['confirmed'], axis=0, ascending=False, inplace=True)
covid_wholecase_count_group.reset_index(drop=True, inplace=True)
</code>
</pre>

<pre>
<code>
figure,((ax,ax2)) = plt.subplots(nrows=2, ncols=1, sharex=True)
figure.set_size_inches(12,5)
sns.set_palette('Accent')
sns.barplot(data=covid_wholecase_count_group.loc[:9], x="infection_case", y="confirmed", ax=ax)
sns.barplot(data=covid_wholecase_count_group.loc[:9], x="infection_case", y="confirmed", ax=ax2)
ax.set_ylim(55,80)
ax2.set_ylim(0, 4)
ax.xaxis.set_visible(False)
plt.ylabel('')
ax.spines['bottom'].set_visible(False)
ax2.spines['top'].set_visible(False)
ax.xaxis.tick_top()
ax.tick_params(labeltop=False)  # don't put tick labels at the top
ax2.xaxis.tick_bottom()
d = .005  # how big to make the diagonal lines in axes coordinates
kwargs = dict(transform=ax.transAxes, color='k', clip_on=False)
ax.plot((-d, +d), (-d, +d), **kwargs)        # top-left diagonal
ax.plot((1 - d, 1 + d), (-d, +d), **kwargs)  # top-right diagonal
kwargs.update(transform=ax2.transAxes)  # switch to the bottom axes
ax2.plot((-d, +d), (1 - d, 1 + d), **kwargs)  # bottom-left diagonal
ax2.plot((1 - d, 1 + d), (1 - d, 1 + d), **kwargs)  # bottom-right diagonal
ax.set(title="감염케이스 별 감염자 수 비율 (상위 10개, 집단감염, 1월 20일~ 6월 30일)",xlabel="감염 사례", ylabel='감염자 수 비율(%)')
ax2.set(xlabel="감염 사례")
plt.xticks(rotation=90)
plt.show()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105666104-e07d5d00-5f1b-11eb-82cf-9fde372b47f4.png)

집단 감염사례로는 신천지 교회가 역시 가장 많았고(집단감염 사례의 약 65%), 이태원 클럽 (약 3.5%), 제2 미주병원(약 2.5%), 리치웨이(다단계, 약 2%), 구로콜센터(약 2%) 등이 뒤를 이었습니다.

서울시 감염 케이스 별 감염자 수

<pre>
<code>
covid_case_seoul= covid_case[covid_case['province'] == '서울'].copy() #서울시 데이터만
covid_case_seoul.sort_values(by=['confirmed'], axis=0, ascending=False, inplace=True)
covid_case_seoul['confirmed'] = (covid_case_seoul['confirmed'] / covid_case_seoul['confirmed'].sum()) *100 
covid_case_seoul.reset_index(inplace=True, drop=True)
</code>
</pre>

<pre>
<code>
figure, ((ax)) = plt.subplots(nrows=1, ncols=1)
figure.set_size_inches(12,5)
sns.set_palette("Accent")
sns.barplot(data=covid_case_seoul[:9], x="infection_case", y="confirmed", ax=ax)
ax.set(title="서울특별시 감염케이스 별 감염자 수 비율 (상위 10개, 1월 20일~ 6월 30일)",xlabel="감염 사례", ylabel='감염자 수 비율(%)')
plt.xticks(rotation=90)
plt.show()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105666130-eecb7900-5f1b-11eb-82db-2d499251252f.png)

서울특별시의 경우 해외유입자 (약 25%), 환자와 직접접촉(약 13%), 이태원 클럽 (약 10%), Richway(약 10%) 순으로 감염자 수가 많았습니다.

<pre>
<code>
figure, ((ax)) = plt.subplots(nrows=1, ncols=1)
figure.set_size_inches(12,5)
sns.set_palette("Accent")
sns.barplot(data=covid_case_seoul_group[:9], x="infection_case", y="confirmed", ax=ax)
ax.set(title="서울특별시 감염케이스 별 감염자 수 비율 (상위 10개, 집단감염, 1월 20일~ 6월 30일)",xlabel="감염 사례", ylabel='감염자 수 비율(%)')
plt.xticks(rotation=90)
plt.show()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105666157-fdb22b80-5f1b-11eb-9e19-90a23986f1f8.png)

<pre>
<code>
#서울시 코로나 정보 
info_seoul = covid_info[covid_info['province'] == '서울'].copy()
#감염자 성별 데이터 추출
covid_seoul_sex=pd.DataFrame(info_seoul['sex'].value_counts()).reset_index().rename(columns={"index": "sex"})
covid_seoul_sex.columns=['sex','counts']
covid_seoul_sex.sort_values(by=['counts'], axis=0, ascending=True, inplace=True)
covid_seoul_sex.iloc[0,0] = "남자" 
covid_seoul_sex.iloc[1,0] = "여자"
covid_seoul_sex['counts'] = covid_seoul_sex['counts'] / covid_seoul_sex['counts'].sum() *100
</code>
</pre>

<pre>
<code>
#파이차트 시각화
figure, ((ax1,ax2,ax3)) = plt.subplots(nrows=1, ncols=3)
figure.set_size_inches(12,5)
sns.set_palette("Set1")
covid_seoul_sex_pie = covid_seoul_sex.set_index(covid_seoul_sex['sex'],drop=True)
seoul_sex_whole_pie = seoul_sex_whole.set_index(seoul_sex_whole['sex'],drop=True)
covid_seoul_sex_pie.plot.pie(y='counts',autopct='%1.1f%%',ax=ax1)
seoul_sex_whole_pie.plot.pie(y='counts',autopct='%1.1f%%',ax=ax2)
korea_age_sex.plot.pie(y='counts',autopct='%1.1f%%', ax=ax3)
ax1.set(title="서울시 코로나 감염자 통계 (성별)")
ax2.set(title="서울시 인구 통계(성별)")
ax3.set(title="대한민국 인구 통계 (성별)")
plt.show()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105666198-13bfec00-5f1c-11eb-8c95-b0148539babf.png)

서울시 코로나 감염자의 성별 통계는 서울시 주민등록 인구 성별 통계를 따라가는 모습을 보였습니다.우리나라 전체 성비 통계와는 약간 차이가 있었습니다.

**성별에 따른 유동인구 시각화**
임의의 날짜 (주중 - 3월 4일, 주말-3월 7일)을 골라 하루동안 서울특별시의 유동인구를 성별에 따라 시각화해봤습니다.

**제출물의 용량제한으로 부득이 Folium 지도 애니메이션을 gif파일로 대체하였습니다. 원본은 https://colab.research.google.com/drive/1bfqolt23zlTydp-0HHDIdjzFIroIxRGy?usp=sharing 에서 확인하실 수 있습니다.**

<pre>
<code>
dualmap = plugins.DualMap(location = [37.55, 127],
                 tiles = 'cartodbpositron',
                 zoom_start = 12)


plugins.TimestampedGeoJson(malegeo_wk,
                           period = 'PT1H',
                           duration = 'PT1M',
                           transition_time = 500,
                           auto_play = True, ).add_to(dualmap.m1)

plugins.TimestampedGeoJson(femalegeo_wk,
                           period = 'PT1H',
                           duration = 'PT1M',
                           transition_time = 500,
                           auto_play = True, ).add_to(dualmap.m2)
#TimestampedGeoJson에 Legend기능이 없어 부득이 html로 직접 넣어주었습니다.
template = """
{% macro html(this, kwargs) %}

&lt;!doctype html&gt;
&lt;html lang="en"&gt;
&lt;head&gt;
  &lt;meta charset="utf-8"&gt;
  &lt;meta name="viewport" content="width=device-width, initial-scale=1"&gt;
  &lt;title&gt;jQuery UI Draggable - Default functionality&lt;/title&gt;
  &lt;link rel="stylesheet" href="//code.jquery.com/ui/1.12.1/themes/base/jquery-ui.css"&gt;

  &lt;script src="https://code.jquery.com/jquery-1.12.4.js"&gt;&lt;/script&gt;
  &lt;script src="https://code.jquery.com/ui/1.12.1/jquery-ui.js"&gt;&lt;/script&gt;
  
  &lt;script&gt;
  $( function() {
    $( "#maplegend" ).draggable({
                    start: function (event, ui) {
                        $(this).css({
                            right: "auto",
                            top: "auto",
                            bottom: "auto"
                        });
                    }
                });
});

  &lt;/script&gt;
&lt;/head&gt;
&lt;body&gt;

&lt;div id='maplegend' class='maplegend' 
    style='position: absolute; z-index:9999; border:2px solid grey; background-color:rgba(255, 255, 255, 0.8);
     border-radius:6px; padding: 10px; font-size:14px; right: 20px; bottom: 20px;'&gt;
     
&lt;div class='legend-title'&gt;Legend(male/female)&lt;/div&gt;
&lt;div class='legend-scale'&gt;
  &lt;ul class='legend-labels'&gt;
    &lt;li&gt;&lt;span style='background:#5357c6;'&gt;&lt;/span&gt;&lt;span style='background:#c65366;'&gt;&lt;/span&gt;1500 or more&lt;/li&gt;
    &lt;li&gt;&lt;span style='background:#5389c6;'&gt;&lt;/span&gt;&lt;span style='background:#c65381;'&gt;&lt;/span&gt;1000 or more&lt;/li&gt;
    &lt;li&gt;&lt;span style='background:#53b9c6;'&gt;&lt;/span&gt;&lt;span style='background:#c653b7;'&gt;&lt;/span&gt;500 or more&lt;/li&gt;
    &lt;li&gt;&lt;span style='background:#93bec2;'&gt;&lt;/span&gt;&lt;span style='background:#c293b5;'&gt;&lt;/span&gt;250 or more&lt;/li&gt;
    &lt;li&gt;&lt;span style='background:#586065;'&gt;&lt;/span&gt;less than 250&lt;/li&gt;

  &lt;/ul&gt;
&lt;/div&gt;
&lt;/div&gt;
 
&lt;/body&gt;
&lt;/html&gt;

&lt;style type='text/css'&gt;
  .maplegend .legend-title {
    text-align: left;
    margin-bottom: 5px;
    font-weight: bold;
    font-size: 90%;
    }
  .maplegend .legend-scale ul {
    margin: 0;
    margin-bottom: 5px;
    padding: 0;
    float: left;
    list-style: none;
    }
  .maplegend .legend-scale ul li {
    font-size: 80%;
    list-style: none;
    margin-left: 0;
    line-height: 18px;
    margin-bottom: 2px;
    }
  .maplegend ul.legend-labels li span {
    display: block;
    float: left;
    height: 16px;
    width: 30px;
    margin-right: 5px;
    margin-left: 0;
    border: 1px solid #999;
    }
  .maplegend .legend-source {
    font-size: 80%;
    color: #777;
    clear: both;
    }
  .maplegend a {
    color: #777;
    }
&lt;/style&gt;
{% endmacro %}"""

macro = MacroElement()
macro._template = Template(template)
dualmap.get_root().add_child(macro)


dualmap

</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105666259-38b45f00-5f1c-11eb-9150-8e01dabb3b0f.png)

1. 서울특별시 등록 인구가 여성이 많은것에 반해, 모든 시간대에 걸쳐 남성 유동인구가 여성의 유동인구보다 많은것을 확인할 수 있었습니다.

2. 남성과 여성 모두 18:00경 가장 유동인구가 많았습니다.

3. 강남, 올림픽대로 부근, 종로3가, 서교동(홍대), 가산디지털단지, 이촌동, 성수동 등의 지역의 유동인구가 많았습니다. 특히 가산디지털단지는 남성 유동인구가 더 많았습니다.

4. 남성과 여성 모두 03:00경 유동인구가 가장 적었습니다.

주말(3월 7일) 유동인구 시각화

<pre>
<code>
dualmap = plugins.DualMap(location = [37.55, 127],
                 tiles = 'cartodbpositron',
                 zoom_start = 12)


plugins.TimestampedGeoJson(malegeo_wknd,
                           period = 'PT1H',
                           duration = 'PT1M',
                           transition_time = 500,
                           auto_play = True, ).add_to(dualmap.m1)

plugins.TimestampedGeoJson(femalegeo_wknd,
                           period = 'PT1H',
                           duration = 'PT1M',
                           transition_time = 500,
                           auto_play = True, ).add_to(dualmap.m2)

template = """
{% macro html(this, kwargs) %}

&lt;!doctype html&gt;
&lt;html lang="en"&gt;
&lt;head&gt;
  &lt;meta charset="utf-8"&gt;
  &lt;meta name="viewport" content="width=device-width, initial-scale=1"&gt;
  &lt;title&gt;jQuery UI Draggable - Default functionality&lt;/title&gt;
  &lt;link rel="stylesheet" href="//code.jquery.com/ui/1.12.1/themes/base/jquery-ui.css"&gt;

  &lt;script src="https://code.jquery.com/jquery-1.12.4.js"&gt;&lt;/script&gt;
  &lt;script src="https://code.jquery.com/ui/1.12.1/jquery-ui.js"&gt;&lt;/script&gt;
  
  &lt;script&gt;
  $( function() {
    $( "#maplegend" ).draggable({
                    start: function (event, ui) {
                        $(this).css({
                            right: "auto",
                            top: "auto",
                            bottom: "auto"
                        });
                    }
                });
});

  &lt;/script&gt;
&lt;/head&gt;
&lt;body&gt;

&lt;div id='maplegend' class='maplegend' 
    style='position: absolute; z-index:9999; border:2px solid grey; background-color:rgba(255, 255, 255, 0.8);
     border-radius:6px; padding: 10px; font-size:14px; right: 20px; bottom: 20px;'&gt;
     
&lt;div class='legend-title'&gt;Legend&lt;/div&gt;
&lt;div class='legend-scale'&gt;
  &lt;ul class='legend-labels'&gt;
    &lt;li&gt;&lt;span style='background:#5357c6;'&gt;&lt;/span&gt;&lt;span style='background:#c65366;'&gt;&lt;/span&gt;1500 or more&lt;/li&gt;
    &lt;li&gt;&lt;span style='background:#5389c6;'&gt;&lt;/span&gt;&lt;span style='background:#c65381;'&gt;&lt;/span&gt;1000 or more&lt;/li&gt;
    &lt;li&gt;&lt;span style='background:#53b9c6;'&gt;&lt;/span&gt;&lt;span style='background:#c653b7;'&gt;&lt;/span&gt;500 or more&lt;/li&gt;
    &lt;li&gt;&lt;span style='background:#93bec2;'&gt;&lt;/span&gt;&lt;span style='background:#c293b5;'&gt;&lt;/span&gt;250 or more&lt;/li&gt;
    &lt;li&gt;&lt;span style='background:#586065;'&gt;&lt;/span&gt;less than 250&lt;/li&gt;

  &lt;/ul&gt;
&lt;/div&gt;
&lt;/div&gt;
 
&lt;/body&gt;
&lt;/html&gt;

&lt;style type='text/css'&gt;
  .maplegend .legend-title {
    text-align: left;
    margin-bottom: 5px;
    font-weight: bold;
    font-size: 90%;
    }
  .maplegend .legend-scale ul {
    margin: 0;
    margin-bottom: 5px;
    padding: 0;
    float: left;
    list-style: none;
    }
  .maplegend .legend-scale ul li {
    font-size: 80%;
    list-style: none;
    margin-left: 0;
    line-height: 18px;
    margin-bottom: 2px;
    }
  .maplegend ul.legend-labels li span {
    display: block;
    float: left;
    height: 16px;
    width: 30px;
    margin-right: 5px;
    margin-left: 0;
    border: 1px solid #999;
    }
  .maplegend .legend-source {
    font-size: 80%;
    color: #777;
    clear: both;
    }
  .maplegend a {
    color: #777;
    }
&lt;/style&gt;
{% endmacro %}"""

macro = MacroElement()
macro._template = Template(template)
dualmap.get_root().add_child(macro)


dualmap
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105666365-6ac5c100-5f1c-11eb-9328-a70dc60872a1.png)

1. 코로나 사태 이후라서 (3월7일) 그런지, 남성과 여성 모두 주중보다 주말의 유동인구가 더 적었습니다.

2. 주중과 달리 남성과 여성 모두 16시경 유동인구가 가장 많았습니다.

3. 남성의 경우 새벽시간(1시~5시)에도 역삼동에서 250명 이상의 유동인구가 존재했습니다.

4. 주말에도 남성의 유동인구가 여성보다 많았습니다.

**서울시 연령대별 코로나 확진자 비교**

<pre>
<code>
covid_seoul_age=pd.DataFrame(info_seoul['age'].value_counts()).reset_index().rename(columns={"index": "age"})
covid_seoul_age.columns=['age','count']
covid_seoul_age=covid_seoul_age.sort_values(by=['age'], axis=0)
covid_seoul_age['count'] = covid_seoul_age['count']/covid_seoul_age['count'].sum() *100
</code>
</pre>

<pre>
<code>
figure, ((ax1,ax2)) = plt.subplots(nrows=1, ncols=2)
figure.set_size_inches(10,6)
sns.set_palette("Set3")

sns.barplot(data=covid_seoul_age, x="age", y="count", ax=ax1)
sns.barplot(data=seoul_age_total, x="age", y="counts", ax=ax2)

ax1.set(title="Covid19 confirmed by age")
ax2.set(title="서울시 등록 인구")

plt.show()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105666412-84ff9f00-5f1c-11eb-9f83-8dbd7345d48c.png)

서울시 등록 인구 통계와 비교했을 때 20대가 압도적으로 많은 확진자를 보였습니다

---

### 1-3. 코로나 19 카테고리 분석
Covid19 집단 감염 케이스를 자세히 보면, 비슷한 장소에서 지속해서 발생하는 것을 확인할 수 있습니다. 이에 저희는 집단감염이 일어난 장소를 '카테고리'(소분류 / 중분류) 별로 분류해보았습니다. 이 때 카테고리는 소상공인시장진흥공단의 분류법에 따라 분류했습니다.

콜센터는 제대로 분류되어있지 않아서, 임의로 K03C01 -> 보험회사 - 손해보험으로 분류했습니다.

정신병원의 경우 따로 소분류가 없어서 임의로 국립정신병원으로 분류했습니다. 

자세한 분류는 https://radlohead.github.io/assets/index3.html 참조

데이터 전처리

<pre>
<code>
covid_group = covid_case[covid_case['group'] == True].copy()
covid_group.drop([' case_id','province','city','group','latitude','longitude'],axis=1,inplace=True)
covid_group= pd.DataFrame((covid_group['confirmed'].groupby(covid_group['infection_case'])).sum()) #코로나 확진자 수를 케이스별로 통합
covid_group.reset_index(inplace=True)
#감염 케이스를 리스트로 저장
infection_case = list(covid_group['infection_case'].unique())
#label하기 위한 dataFrame 생성
label = pd.DataFrame({'infection_case':infection_case, 
                                       'cat_code':['M01A01','R04A01','S07B05','S01B01','N02A01','S01B01','F04A01','L02A01','S01B01','L02A01','S05B06','M01A01','L02A01','M01A01','L02A01','S01B01','R20B01','S01B01','M01A01','L02A01','M01A01',np.nan, np.nan,'S06B03','M01A01',np.nan,'K03C01','M01A02','S05B06','S05B06','S07B05','M01A03','S01B01','S07B05','N02A02','R04A01','R20B01','C12B00','K03A00','V16C01','V09A14','M01A01','F04A01','M01A01','S06B12','V02A34','M01A01','K03A00','L02A01','M01A01','L02A01','M01A01','L02A01','M01A01','K03C01','S01B01','S01B18',np.nan,'L02A02',np.nan,'R14B04','V18B04','M01A00','Q12A01','M01A01','R08A03','S01B01','F04A01','M01A01','L02A03','L02A02','N01A05',np.nan,'R09A11','R01A01',np.nan,'P02A13','P02A13'],
                                       'cat_name':['기독교','학원-외국어/어학','요양원','종합병원','노래방','종합병원','택배업','임대-사무실/오피스텔/공장','종합병원','임대-사무실/오피스텔/공장','노인수용복지시설','기독교','임대-사무실/오피스텔/공장','기독교','임대-사무실/오피스텔/공장','종합병원','문화센터','종합병원','기독교','임대-사무실/오피스텔/공장','기독교',np.nan,np.nan,'노인정','기독교',np.nan,'보험회사-손해보험','불교','노인수용복지시설','노인수용복지시설','요양원','천주교','종합병원','요양원','나이트클럽','학원-외국어/어학','문화센터','셔츠/내의도매-종합','보험회사-생명보험','종교단체','산림청','기독교','택배업','기독교','장애인이용복지시설','해양수산부','기독교','보험회사-생명보험','임대-사무실/오피스텔/공장','기독교','임대-사무실/오피스텔/공장','기독교','임대-사무실/오피스텔/공장','기독교','보험회사-손해보험','종합병원','국립정신병원',np.nan,'임대-주택/아파트/연립',np.nan,'화학연구소','시도군구청','종교.임시','커피전문점/카페/다방','기독교','유치원','종합병원','택배업','기독교','임대-쇼핑센타/상점','임대-주택/아파트/연립','탁구장',np.nan,'학원-기타','학원-입시',np.nan,'헬스클럽','헬스클럽']})
</code>
</pre>

<pre>
<code>
covid_group_labeled = covid_group.merge(label,on='infection_case',how='outer')
covid_group_labeled['midcat_code']=covid_group_labeled.cat_code.str.slice(start=0,stop=3)
midcat_code = covid_group_labeled['midcat_code'].unique()
midcat = pd.DataFrame({'midcat_code':midcat_code,'midcat_name':['종교','학원','의료관련서비스업','병원','무도/유흥/가무','운송/배달/택배','부동산임대','수용복지시설','기타교육기관',np.nan,'비수용복지시설','보험','의류도매','단체','국가기관','국가기관','연구소','국가기관','커피점/카페','유아교육','PC/오락/당구/볼링등','학원','학원','실내운동시설']})
covid_group_labeled = covid_group_labeled.merge(midcat, on='midcat_code',how='outer')
</code>
</pre>

####시각화 코로나 집단 감염케이스는 총 78건이 있었는데, 카테고리는 총 32개로 설명할 수 있었습니다.

또, 78건 케이스 중 50%에 해당하는 39건을 상위 6개 카테고리만으로 설명할 수 있었습니다.

<pre>
<code>
covid_cat_frequency = pd.DataFrame(covid_group_labeled['cat_name'].value_counts()).reset_index()
covid_cat_frequency.columns=['category','frequency(번)']
</code>
</pre>

<pre>
<code>
figure, ax = plt.subplots(nrows=1, ncols=1)
figure.set_size_inches(10,6)
sns.set_palette('Set3')
sns.barplot(data=covid_cat_frequency, x="category", y="frequency(번)", ax=ax)
ax.set(title="감염장소 카테고리 별 빈도수",xlabel="감염 사례 카테고리 (소분류)", ylabel='빈도(번)')
plt.xticks(rotation=90)
plt.show()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105667294-4ff44c00-5f1e-11eb-89cf-f3c289a4bdfe.png)

기독교에서 가장 빈번하게 집단감염이 발생했고, 다음 사무실/오피스텔 (다단계 등), 종합병원에서 많은 빈도로 집단감염이 발생했습니다.

<pre>
<code>
covid_midcat_frequency = pd.DataFrame(covid_group_labeled['midcat_name'].value_counts()).reset_index()
covid_midcat_frequency.columns=['midcat_name','frequency(번)']
</code>
</pre>

중분류로 조금 더 크게 보면, 전체 74개 집단감염은 불과 19개 산업 카테고리에서 발생한 것을 확인할 수 있습니다.

즉, 코로나 집단감염이 발생한 장소와 '같은 행위'를 하는 장소에서 반복해서 집단감염이 발생한다는 것을 알 수 있습니다.

<pre>
<code>
figure, ax = plt.subplots(nrows=1, ncols=1)
figure.set_size_inches(10,6)
sns.set_palette('Set3')

sns.barplot(data=covid_midcat_frequency, x="midcat_name", y="frequency(번)", ax=ax)
ax.set(title="감염장소 카테고리 별 빈도수 (중분류)",xlabel="감염 사례 카테고리 (중분류)", ylabel='빈도(번)')
plt.xticks(rotation=90)
plt.show()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105667318-64384900-5f1e-11eb-87e8-9bb2020190a3.png)

종교와 부동산임대(부동산임대는 사무실, 오피스텔, 아파트 등을 전부 합친 중분류입니다) 병원에서 많은 빈도로 집단감염이 발생하고 있었습니다.

<pre>
<code>
covid_count_group = pd.DataFrame(covid_group_labeled['confirmed'].groupby(covid_group_labeled['cat_name']).sum()).reset_index()
covid_count_group = covid_count_group.sort_values(by=['confirmed'],axis=0, ascending=False)
</code>
</pre>

<pre>
<code>
figure, ((ax,ax2)) = plt.subplots(nrows=2, ncols=1,sharex=True)
figure.set_size_inches(10,6)

sns.barplot(data=covid_count_group, x="cat_name", y="confirmed", ax=ax)
sns.barplot(data=covid_count_group, x="cat_name", y="confirmed", ax=ax2)

ax.set_ylim(5180,5230)
ax2.set_ylim(0, 400)

ax.xaxis.set_visible(False)
plt.ylabel('')
ax.spines['bottom'].set_visible(False)
ax2.spines['top'].set_visible(False)
ax.xaxis.tick_top()
ax.tick_params(labeltop=False) 
ax2.xaxis.tick_bottom()
d = .005  # how big to make the diagonal lines in axes coordinates

kwargs = dict(transform=ax.transAxes, color='k', clip_on=False)
ax.plot((-d, +d), (-d, +d), **kwargs)        # top-left diagonal
ax.plot((1 - d, 1 + d), (-d, +d), **kwargs)  # top-right diagonal
kwargs.update(transform=ax2.transAxes)  # switch to the bottom axes
ax2.plot((-d, +d), (1 - d, 1 + d), **kwargs)  # bottom-left diagonal
ax2.plot((1 - d, 1 + d), (1 - d, 1 + d), **kwargs)  # bottom-right diagonal

ax.set(title ='집단감염 발생 장소 소분류 별 확진자 수',ylabel='확진자 수')
ax2.set(xlabel = '소분류명')
plt.xticks(rotation=90)
plt.show()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105667416-8fbb3380-5f1e-11eb-867c-aa1b1f770eb8.png)

확진자 수는 종교,임시 카테고리(신천지 등)에서 가장 많았고, 다음으로 기독교, 종합병원, 사무실/오피스텔/공장 (다단계 등), 나이트클럽, 요양병원, 정신병원 순이였습니다.

<pre>
<code>

</code>
</pre>

<pre>
<code>

</code>
</pre>

<pre>
<code>

</code>
</pre>

<pre>
<code>

</code>
</pre>

<pre>
<code>

</code>
</pre>

<pre>
<code>

</code>
</pre>

<pre>
<code>

</code>
</pre>

<pre>
<code>

</code>
</pre>

<pre>
<code>

</code>
</pre>

<pre>
<code>

</code>
</pre>

<pre>
<code>

</code>
</pre>

<pre>
<code>

</code>
</pre>

<pre>
<code>

</code>
</pre>

<pre>
<code>

</code>
</pre>

<pre>
<code>

</code>
</pre>