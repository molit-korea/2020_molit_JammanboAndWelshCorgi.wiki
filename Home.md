# Bottom Up 접근법을 통한 데이터분석 및 인사이트 제시

## (부제: 현재 이슈가 되는 것과 가까운 미래에 대하여)


# 개요

* 반갑습니다. 팀 잠만보와 웰시코기입니다.
* 저희 팀은 익히 알려진 정보를 검증하는 것부터 시작하여, 그 중 새로운 발견을 하고 다시 그 것에 대해서 검증하는 것을 반복하는 식의 Bottom-Up approach를 시도했습니다.
* 또한, 분석 내내 '현재 이슈가 되는 것과 가까운 미래에 대한 실용적인 결과'에 항상 초점을 맞추었습니다.
* 처음에는 이런 방식으로 좋은 결론이 나올까 두려움도 있었지만, 이 접근법을 반복하면서 정보에 신뢰도가 쌓이고 그 정보들이 압축이 되면서 자연스럽게 좋은 결론이 나온 것 같습니다.
* 긴 분석이라 읽기 힘드실까봐 매 단계 시작마다 요약글을 하나씩 넣어놓았습니다.
* 읽으시는 분들께 도움이 되었으면 좋겠습니다. 잘 부탁드립니다.

***

# 사용된 외부 데이터

* 연합뉴스, 조선, 중앙 신문기사
* SKT 유동인구 데이터
* 대한민국 행정동 경계

***

# 목차

1. 신문기사 키워드 분석을 통한 주제 및 데이터의 적합성 확인
  1. 현 시점에서는 거시적인 접근보다는 가깝고 실용적인 접근이 더 중요하다.
  2. 이 대회에서 제공하는 데이터는 우리가 직면한 문제를 다루는데에 적합한 데이터이다.
  3. 자극적이고 두려움을 조성하는 정보가 정보 전달에는 더 효율적일 수 있다
  4. 코로나 사태가 미친 경제적인 영향도 좋은 주제이다.
2. 기존 대회 우수 솔루션 참고 및 1단계 결과에 대한 검증
  1. 1단계에서 했던 키워드 분석 결과가 상당히 신빙성있는 결과였다는 것을 검증하였습니다.
  2. 공포감이나 위기감의 조성이 효과적인 결과를 보였다는 결과가 타 우수 솔루션에서도 언급되었습니다.
3. 데이터 EDA 및 팩트 체크
  1. 확진자 상태 별 분포 및 사망자 연령대 별 분포
  2. 확진자 연령대 별 분포 및 기간에 따른 연령대 별 확진자 추이
  3. 6월 5~60대 확진자들의 감염경로 분석
  4. 연령대 별 유동인구와 확진자의 상관관계 분석
  5. 일, 요일, 시간대 별 유동인구 추이
  6. Granger Causality를 통한 확진자 정보와 유동인구 변화의 인과관계 분석
  7. 기간 별 기차 탑승객 분석 및 3.5~3.6 결과의 검증
  8. Granger Causality를 통한 확진자 정보와 기차 탑승객 변화의 인과관계 분석 및 3.6 검증
  9. 교통카드 사용량에 따른 서울 지역 별 대중교통 유동인구 수 시각화
  10. 사랑제일교회 관련 서울 인접 지역 위험도 시각화
4. 분석 결과들을 통한 심화된 결론 도출
  1. 고연령 집단 관련
  2. 20대 관련
  3. 사회적 거리두기 관련
  4. 효과적인 정보 전달과 경각심 관련
  5. 다가오는 추석 관련
5. 심화된 결론을 바탕으로 국민들의 안전한 이동을 위한 솔루션 제시
  1. 배경: 20대, 경제불황을 극복할 유일한 돌파구
  2. 제안 1: 유동인구 분석 결과를 활용한 따른 방역인력 일자리 제안
  3. 제안 2: 마스크 착용 의무화에 따른 단속반 운영
  4. 제안 3: 명절맞이 유동인구 체크 인력 고용
  5. 제안 4: 실시간 코로나 확진자 정보 반영 대중교통 정보 탐색


***


# 1. 신문기사 키워드 분석을 통한 주제 및 데이터의 적합성 확인

### 1단계 분석 결과 주요내용 간단 요약

1. 확진자 키워드는 2월 신천지 사태 이후로부터 국민들의 최애 관심사입니다.
   잠깐 줄어드는 추세처럼 보였으나 현재는 사랑제일교회 사건 때문인지 부동의 1위 키워드입니다.
2. 서울 키워드는 사랑제일교회 사태에 힘입어 '미국', '중국'을 제치고 8월부터 최상위 순위권으로 급부상했습니다.
3. 현 시점에서는 '미국', '중국'과 같은 거시적인 접근보다는 가깝고 실용적인 접근이 더 중요한 듯 합니다.
4. 방역, 마스크, 보건과 같은 방역에 대한 키워드: 방역에 신경써서 확산을 최대한 막는 것은 중요한 포인트인 듯 합니다.
5. 확산, 지역, 가족과 같은 키워드: 확진자의 감염 경로와 이동경로, 집중 발생 지역 데이터의 활용은 큰 의미가 있을 것으로 보입니다.
6. 감염, 감염증상, 사망자, 증상, 건강, 위기, 위험과 같은 키워드: 상황에 따라서는 병의 증상과 위험성과 같이 자극적이고 두려움을 조성하는 단어들도 정보 전달에 효율적일 수도 있는 듯 합니다.
7. 정부, 국가, 당국과 같은 키워드: 코로나 사태에 대해 정부의 정책도 당연히 큰 관심사에 해당하는 듯 합니다.
8. 경기, 경제와 같은 키워드: 코로나 사태에 대한 경제적인 영향도 중요한 토픽인 듯 합니다.
9. 대회에서 제공하는 데이터가 우리가 직면한 문제에 적합하다는 것을 검증할 수 있었습니다.
***

<pre>
<code>
import os
from os import path as pth
from PIL import Image
from collections import Counter
import numpy as np
import matplotlib as mpl
import matplotlib.pyplot as plt
import matplotlib.font_manager as fm
from matplotlib import gridspec
import matplotlib.dates as mdates
import matplotlib.ticker as mtick
import seaborn as sns
import random
# from konlpy.tag import Okt, Kkma, Komoran, Hannanum
from wordcloud import WordCloud
from tqdm.notebook import tqdm
import warnings
warnings.simplefilter(action='ignore', category=FutureWarning)
import pandas as pd
import geopandas as gpd
from datetime import datetime, timedelta
from statsmodels.tsa.stattools import grangercausalitytests
import pydeck as pdk
from IPython import display
from IPython.display import  IFrame

import scipy
from scipy.ndimage import gaussian_filter

from khaiii import KhaiiiApi
</code>
</pre>

<pre>
<code>
### 기사 크롤링 결과와 시각화에 필요한 폰트 및 마스크를 다운로드합니다 
!wget --no-check-certificate 'https://docs.google.com/uc?export=download&id=11Otqnc2OV6uS-_orSOccqJBO_tSATLS4' -O merged_news.zip
!unzip merged_news.zip
!wget --no-check-certificate 'https://docs.google.com/uc?export=download&id=1YKS0815cGD20YK3IcMjiSpBBK1ezsd1-' -O BMJUA_ttf.ttf
!wget --no-check-certificate 'https://docs.google.com/uc?export=download&id=1IRc2G-GFwOT-l7AQoZQTZslYwcjbkHc3' -O jammanbo_mask.png
</code>
</pre>

<pre>
<code>
--2020-09-02 11:42:48--  https://docs.google.com/uc?export=download&id=11Otqnc2OV6uS-_orSOccqJBO_tSATLS4
Resolving docs.google.com (docs.google.com)... 172.217.25.78, 2404:6800:4004:812::200e
Connecting to docs.google.com (docs.google.com)|172.217.25.78|:443... connected.
HTTP request sent, awaiting response... 302 Moved Temporarily
Location: https://doc-04-b4-docs.googleusercontent.com/docs/securesc/ha0ro937gcuc7l7deffksulhg5h7mbp1/4eusid3dm2cvsjhrhu0qmu88b1i4kfto/1599047025000/15073767835570371894/*/11Otqnc2OV6uS-_orSOccqJBO_tSATLS4?e=download [following]
Warning: wildcards not supported in HTTP.
--2020-09-02 11:42:50--  https://doc-04-b4-docs.googleusercontent.com/docs/securesc/ha0ro937gcuc7l7deffksulhg5h7mbp1/4eusid3dm2cvsjhrhu0qmu88b1i4kfto/1599047025000/15073767835570371894/*/11Otqnc2OV6uS-_orSOccqJBO_tSATLS4?e=download
Resolving doc-04-b4-docs.googleusercontent.com (doc-04-b4-docs.googleusercontent.com)... 172.217.175.33, 2404:6800:4004:81d::2001
Connecting to doc-04-b4-docs.googleusercontent.com (doc-04-b4-docs.googleusercontent.com)|172.217.175.33|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: unspecified [application/zip]
Saving to: ‘merged_news.zip’

merged_news.zip         [    <=>             ]   3.19M  5.18MB/s    in 0.6s    

2020-09-02 11:42:52 (5.18 MB/s) - ‘merged_news.zip’ saved [3341716]

Archive:  merged_news.zip
   creating: merged_news/
  inflating: merged_news/20200101_20200201_merged_news.txt  
  inflating: merged_news/20200201_20200301_merged_news.txt  
  inflating: merged_news/20200301_20200401_merged_news.txt  
  inflating: merged_news/20200401_20200501_merged_news.txt  
  inflating: merged_news/20200501_20200601_merged_news.txt  
  inflating: merged_news/20200601_20200701_merged_news.txt  
  inflating: merged_news/20200701_20200801_merged_news.txt  
  inflating: merged_news/20200801_20200901_merged_news.txt  
--2020-09-02 11:42:53--  https://docs.google.com/uc?export=download&id=1YKS0815cGD20YK3IcMjiSpBBK1ezsd1-
Resolving docs.google.com (docs.google.com)... 216.58.220.110, 2404:6800:4004:812::200e
Connecting to docs.google.com (docs.google.com)|216.58.220.110|:443... connected.
HTTP request sent, awaiting response... 302 Moved Temporarily
Location: https://doc-0c-b4-docs.googleusercontent.com/docs/securesc/ha0ro937gcuc7l7deffksulhg5h7mbp1/gdlierlvaji5it5risd5retjoag3g72q/1599047025000/15073767835570371894/*/1YKS0815cGD20YK3IcMjiSpBBK1ezsd1-?e=download [following]
Warning: wildcards not supported in HTTP.
--2020-09-02 11:42:54--  https://doc-0c-b4-docs.googleusercontent.com/docs/securesc/ha0ro937gcuc7l7deffksulhg5h7mbp1/gdlierlvaji5it5risd5retjoag3g72q/1599047025000/15073767835570371894/*/1YKS0815cGD20YK3IcMjiSpBBK1ezsd1-?e=download
Resolving doc-0c-b4-docs.googleusercontent.com (doc-0c-b4-docs.googleusercontent.com)... 172.217.175.33, 2404:6800:4004:81d::2001
Connecting to doc-0c-b4-docs.googleusercontent.com (doc-0c-b4-docs.googleusercontent.com)|172.217.175.33|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 1525212 (1.5M) [font/ttf]
Saving to: ‘BMJUA_ttf.ttf’

BMJUA_ttf.ttf       100%[===================>]   1.45M  3.55MB/s    in 0.4s    

2020-09-02 11:42:55 (3.55 MB/s) - ‘BMJUA_ttf.ttf’ saved [1525212/1525212]

--2020-09-02 11:42:56--  https://docs.google.com/uc?export=download&id=1IRc2G-GFwOT-l7AQoZQTZslYwcjbkHc3
Resolving docs.google.com (docs.google.com)... 216.58.220.110, 2404:6800:4004:812::200e
Connecting to docs.google.com (docs.google.com)|216.58.220.110|:443... connected.
HTTP request sent, awaiting response... 302 Moved Temporarily
Location: https://doc-10-b4-docs.googleusercontent.com/docs/securesc/ha0ro937gcuc7l7deffksulhg5h7mbp1/4n4d9a9jhv0ops3b6i7j93dii7at582o/1599047025000/15073767835570371894/*/1IRc2G-GFwOT-l7AQoZQTZslYwcjbkHc3?e=download [following]
Warning: wildcards not supported in HTTP.
--2020-09-02 11:42:56--  https://doc-10-b4-docs.googleusercontent.com/docs/securesc/ha0ro937gcuc7l7deffksulhg5h7mbp1/4n4d9a9jhv0ops3b6i7j93dii7at582o/1599047025000/15073767835570371894/*/1IRc2G-GFwOT-l7AQoZQTZslYwcjbkHc3?e=download
Resolving doc-10-b4-docs.googleusercontent.com (doc-10-b4-docs.googleusercontent.com)... 172.217.175.33, 2404:6800:4004:81d::2001
Connecting to doc-10-b4-docs.googleusercontent.com (doc-10-b4-docs.googleusercontent.com)|172.217.175.33|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 77216 (75K) [image/png]
Saving to: ‘jammanbo_mask.png’

jammanbo_mask.png   100%[===================>]  75.41K  --.-KB/s    in 0.1s    

2020-09-02 11:42:57 (543 KB/s) - ‘jammanbo_mask.png’ saved [77216/77216]

</code>
</pre>

<pre>
<code>
target_base_path = 'merged_news'

nouns_cnt_list = []
for month_i in range(8):
    start_date = '2020{:02d}01'.format(month_i+1)
    end_date = '2020{:02d}01'.format(month_i+2)
    target_filename = pth.join(target_base_path, '{}_{}_{}'.format(start_date, end_date, 'merged_news.txt'))
    with open(target_filename, encoding='cp949') as f:
        text = f.read()

    nouns = []
    api = KhaiiiApi()
    for word in api.analyze(text):
        for morph in word.morphs:
            if morph.tag in ['NNG', 'NNP'] and len(morph.lex) > 1:
                nouns.append(morph.lex)


    # stop_words = []
    stop_words = [
        '신종', '코로나바이러스', '코로나', '코로나19', '바이러스', 
        '확인', '코로', '이날', '경우', '이후', '때문', '지난달'
        '가능', '가운데', '강조', '관련', '로나', '사실', '이번', '올해',  
        '전날', '정도', '지금', '지난해', '처음', '최근', '포함', '하루',  
    ]
    nouns = [each_word for each_word in nouns if each_word not in stop_words]

    cnt = Counter(nouns).most_common(200)
    dic_cnt = dict(cnt)
    
    nouns_cnt_list.append(dic_cnt)

    
def color_func(word, font_size, position, orientation, random_state=None,
                    **kwargs):
    return "hsl(0, %d%%, %d%%)" %(random.randint(0, 10), random.randint(90, 100))    
    
nanum_font_base_path = '/usr/share/fonts/truetype/nanum'
nanum_font_path = pth.join(nanum_font_base_path, 'NanumSquareRoundR.ttf')

font_dirs = ['/usr/share/fonts/truetype/nanum/', './']
font_files = fm.findSystemFonts(fontpaths=font_dirs)
font_list = fm.createFontList(font_files)
fm.fontManager.ttflist.extend(font_list)

font_name = fm.FontProperties(fname=nanum_font_path).get_name()
plt.rc('font', family=font_name)
plt.rcParams.update({'font.size': 15})
mpl.rcParams['axes.unicode_minus'] = False

wc_font_path = 'BMJUA_ttf.ttf'

result_base_path = 'wc_result'
os.makedirs(result_base_path, exist_ok=True)

wc_list = []
for month_i in range(8):
    dic_cnt = nouns_cnt_list[month_i]
    
    MASK = np.array(Image.open(pth.join("jammanbo_mask.png")))
    wc = WordCloud(
        font_path=wc_font_path, 
        background_color="black",
        max_words=200,
        mask=MASK,
        width=1000, 
        height=1000,
        color_func=color_func,
    )
    wc.generate_from_frequencies(dic_cnt)
    result_filename = pth.join(result_base_path, '{}_{}_{}'.format(start_date, end_date, 'result.png'))
    wc.to_file(result_filename)
    wc_list.append(wc)        

    
# WordCloud
plt.figure(figsize=(15, 7))
for month_i in range(8):
    plt.subplot(2,4,(month_i+1))
    plt.imshow(wc_list[month_i], interpolation='bilinear')
    plt.xticks([])
    plt.yticks([])
    plt.title('{:02d}월'.format(month_i+1))
plt.suptitle('코로나로 검색한 기사 월별 빈도분석 결과')
plt.show()
print()

# Rank plot
def get_rank_dict(target_nouns_cnt_list):
    temp_cnt_list = sorted(list(target_nouns_cnt_list.items()), key=lambda v: v[1], reverse=True)
    nouns_rank_dict = {each_keyword:i for i, (each_keyword, each_cnt) in enumerate(temp_cnt_list)}
    return nouns_rank_dict

plt.figure(figsize=(9,3))
# plt.box(False)
for target_keyword in ['확진자', '미국', '중국', '서울']:
    target_rank = [get_rank_dict(nouns_cnt_list[month_i])[target_keyword] for month_i in range(8)]
    sns.lineplot(np.arange(len(target_rank)), target_rank, marker='o', label=target_keyword)
plt.xlim(-0.5, 9)
plt.ylim(-10, 180)
plt.xticks(np.arange(8), list(map(lambda x: str(x)+'월',np.arange(8)+1)))
plt.ylabel('순위')
plt.gca().invert_yaxis()
plt.legend(loc='upper right', fontsize=12)
plt.title('기간에 따른 일부 키워드의 순위 변동성')
plt.show()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105445489-6ea2da80-5cb3-11eb-973e-990fc137da1e.png)

먼저 코로나의 대한 국민들의 관심사를 탐색하기 위해서 저희 팀은 신문 기사들을 타겟으로 잡았는데, 일반적으로 뉴스나 기사는 사회적으로 중요한 이슈이거나 사람들이 많이 관심을 가지고 있는 것을 주제로 쓰여지기 때문에 의미가 있다고 생각했습니다.
그 결과 메이저 신문사로 알려진 연합뉴스, 조선일보, 중앙일보에서 '코로나'를 검색했을 때 나오는 기사를 1월부터 8월까지 매 달별로 각 600개씩, 총 4800개의 기사를 크롤링하였습니다.
(각 사이트의 'robots.txt'를 참고하여 법적인 이슈가 없는 신문사로 골랐기에, 동아일보나 네이버 뉴스 등은 제외되었습니다.)
[크롤링에 사용된 코드 링크](https://github.com/BbChip0103/dacon_kooro_news_crawler)

각 달 별로 중요한 키워드를 보기 위해서 형태소 분석으로 한글 명사만 추출하였습니다.
이 konlpy의 형태소 분석기를 사용하였을 때는 '확진자' 단어가 '진자'만 남는 등의 불안정한 요소가 있었기 때문에 khaiii를 사용하게 되었습니다.
이후에 추출한 명사의 갯수를 세는 빈도분석을 실시하였고, 타겟 키워드인 '코로나'와 의미가 겹치는 '신종', '코로나바이러스', '코로나', '코로나19', '바이러스' 및 크게 의미가 없는 단어들은 제외하였습니다.

상위 빈도 200개인 키워드를 워드 클라우드로 시각화를 진행했으며, 눈에 띄는 결과를 요약하면 다음과 같습니다.

* 확진자 키워드는 2월 신천지 사태 이후로부터 국민들의 최애 관심사입니다.
* 잠깐 줄어드는 추세처럼 보였으나 현재는 사랑제일교회 사건 때문인지 부동의 1위 키워드입니다.
* 미국 키워드 역시 확진자가 계속 상승세라 2월부터 항상 상위권이었으나 8월에 순위가 크게 떨어졌습니다.
* 코로나 발생지인 '중국'은 5월까진 최상위권이었지만 6월부터 점점 떨어지더니 순위권이 크게 떨어졌습니다.
* 서울 키워드는 사랑제일교회 사태에 힘입어 '미국', '중국'을 제치고 8월부터 최상위 순위권으로 급부상했습니다.

"남 염병이 자기 고뿔만 못하다"는 옛말이 있듯이, 사태가 점점 심화됨에 따라 멀리 있는 남의 나라 보다는 일단 자신과 가까운 일이 더 크게 느껴지게 되는 듯 합니다.
키워드들의 추세를 보아, 현 시점에서는 거시적인 접근보다는 가깝고 실용적인 접근이 더 중요하다는 것을 알 수 있었습니다

***

<pre>
<code>
keyword_array, count_array = np.unique([list(nouns_cnt_list[month_i].keys()) for month_i in range(8)], return_counts=True)
month_8_overlapped_keword_array = keyword_array[count_array >= 8]
overlapped_keyword_dict = {k:v for k, v in nouns_cnt_list[-1].items() if k in month_8_overlapped_keword_array}
len(month_8_overlapped_keword_array), month_8_overlapped_keword_array[:5]
</code>
</pre>

(83, array(['가능', '가족', '감염', '감염자', '감염증'], dtype='<U5'))

이 중 '대구', '콜센터', '교회'처럼 그 달에 이슈가 되었기 때문에 잠깐 등장하는 단어가 있을 수 있습니다.
지속적으로 야기되는 단어는 조금 더 중요할 가능성이 높기 때문에, 위 결과 중 8달동안 공통으로 200위 안에 들었던 단어들만 추려보았습니다.
이를 통해 200개 중 83개를 남김으로서 절반 이상을 쳐낼 수 있었으며, 지난 일보다는 현재 중요하게 다뤄지는 일에 초점을 맞추기 위해서 남겨진 83단어로 이번 달의 워드 클라우드를 생성해 보았습니다

<pre>
<code>
dic_cnt = overlapped_keyword_dict

def color_func(word, font_size, position, orientation, random_state=None,
                    **kwargs):
    return "hsl(0, %d%%, %d%%)" %(random.randint(0, 10), random.randint(90, 100))

MASK = np.array(Image.open(pth.join("jammanbo_mask.png")))
wc = WordCloud(
    font_path=wc_font_path, 
    background_color="black",
    max_words=200,
    mask=MASK,
    width=1000, 
    height=1000,
    color_func=color_func,
)
wc.generate_from_frequencies(dic_cnt)

plt.figure(figsize=(12,6))

plt.subplot(1,2,1)
plt.imshow(wc, interpolation='bilinear')
plt.xticks([])
plt.yticks([])
plt.title('83단어 전부')

keyword_list = [
    '확진자', '방역', '마스크', '보건', '확산', '지역', 
    '가족', '감염', '감염증', '사망자', '증상', '건강', 
    '위기', '위험', '정부', '국가', '당국', '경기', '경제'
]
def color_func(word, font_size, position, orientation, random_state=None, **kwargs):
    if word not in keyword_list:
        light_value = random.randint(15, 20)
    else:
        light_value = random.randint(85, 90)
    return "hsl(%d, %d%%, %d%%)" %(0, random.randint(0, 10), light_value)

MASK = np.array(Image.open(pth.join("jammanbo_mask.png")))
wc = WordCloud(
    font_path=wc_font_path, 
    background_color="black",
    max_words=200,
    mask=MASK,
    width=1000, 
    height=1000,
    color_func=color_func,
)
wc.generate_from_frequencies(dic_cnt)

plt.subplot(1,2,2)
plt.imshow(wc, interpolation='bilinear')
plt.xticks([])
plt.yticks([])
plt.title('의미있는 단어들')

plt.suptitle('1~8월에 중복해서 등장한 83단어로만 만든 8월 워드클라우드')
plt.show()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105445589-add12b80-5cb3-11eb-87d6-edbec6901f65.png)

빈도분석은 단순하면서 효과적이라는 장점이 있으나, 최상위 등수에 위치한 키워드들은 너무 당연한 결과가 나오게 된다는 것이 단점입니다.
이렇게 거르고 거른 키워드 가운데 남았다는 것만으로도 충분히 의미가 있다고 생각하여, 83단어를 전부 살펴보다가 나온 결과는 다음과 같습니다.

1. 방역, 마스크, 보건과 같은 방역에 대한 키워드를 보아, 방역에 신경써서 확산을 최대한 막는 것은 중요한 포인트인 듯 합니다.
2. 확산, 지역, 가족과 같은 키워드를 보아, 확진자의 감염 경로와 이동경로, 집중 발생 지역 데이터의 활용은 큰 의미가 있을 것으로 보입니다.
3. 감염, 감염증상, 사망자, 증상, 건강, 위기, 위험과 같은 키워드를 보아, 상황에 따라서는 병의 증상과 위험성과 같이 자극적이고 두려움을 조성하는 단어들도 정보 전달에 효율적일 수도 있는 듯 합니다.
4. 정부, 국가, 당국과 같은 키워드를 보아, 코로나 사태에 대해 정부의 정책도 당연히 큰 관심사에 해당하는 듯 합니다.
5. 경기, 경제와 같은 키워드를 보아, 코로나 사태에 대한 경제적인 영향도 중요한 토픽인 듯 합니다.

비록 코로나 데이터 분석을 시작하게 된 계기는 대회가 열려서이지만, 이 대회에서 주어진 데이터가 진정으로 이 사태를 해결하는데에 적합한 데이터인지에 대한 의문이 있었습니다.
연구를 함에 앞서서, 우리에게 주어진 연구가 얼마나 의미있고 사람들에게 긍정적인 기여를 할 수 있는지 확신과 근거를 가지고 시작하는 것은 중요하다고 생각합니다.
위 분석을 통해, 국내 데이터, 코로나 확진자, 확진자의 경로, 국가의 정책 등 이 대회에서 제공하는 데이터가 우리가 직면한 문제에 적합하다는 것을 검증할 수 있었습니다.

또한, 상황에 따라서는 '병의 증상과 위험성과 같이 자극적이고 두려움을 조성하는 말들이 정보 전달에 효율적일 수 있다'는 새로운 발견도 할 수 있었으며, '코로나 사태가 미친 경제적인 영향'에 대한 것도 좋은 주제인 듯 합니다.

***

# 2. 기존 대회 우수 솔루션 참고 및 1단계 결과에 대한 검증

우리가 처음부터 데이터를 분석하려고 하면, 위 키워드분석처럼 이미 알려진 형태의 단순한 결과가 나오기 쉽습니다.
기존의 우수한 연구들을 참고하여 기반으로 삼고, 그 것을 토대로 더 심화된 결론을 내놓는 것도 좋은 방향이라고 생각합니다.
그에 따라 기존 '월간 데이콘 4 - 코로나 데이터 시각화 AI 경진대회'와 '포스트 코로나 데이터 시각화 경진대회'의 우수 솔루션에서 인상적이었던 부분을 정리 해보았습니다.

***

1. 월간 데이콘 4 - 코로나 데이터 시각화 AI 경진대회
  1. 1위: Visualising_Korea 솔루션
    1 . 증상 발현 후 검사를 늦게 받을 수록 사망률이 높아진다. (사망자는 평균 2일 늦음)
  2. 2위: Job_seeker 솔루션
    1. 확진자 대규모 발생 및 전파, 국가위험수준 격상에 따른 공포감 및 위기를 느꼈을 때, 실질적인 이동이 제한됨.
    2. 알려진 경로 외에도 요양원이나 실버타운 등에서도 적지 않은 감염이 발생.
       고령층이 집단으로 생활하는 시설에는 더욱 철저한 방역이 필요하다.
    3. 20대의 많은 확진 비율은 신천지 사건이 원인이다.
  3. 3위: Mulcamer 솔루션
    1. 20대와 50대가 확진자 비율이 가장 높지만 유동인구는 30~40대가 가장 활발하다.
    2. 평일에 비해 주말이 유동인구가 더 감소한다.
2. 포스트 코로나 데이터 시각화 경진대회
  1. 1위: 포스트코로나 시대에서 발견한 소비현상과 떠오르는 물음, 그리고 그것의 답
  2. 2위: [최종]Risk-Resilience Matrix(산업별 타격-탄력성 분석)
  3. 3위: [최종본]다각적 통계분석을 통한 유망산업 발굴; 재정의된 '포스트 코로나'를 중심으로
    1. 코로나 때문에 경제산업 또한 타격을 크게 받았다.
    2. 데이터분석 결과의 활용 인사이트를 구체적으로 제시.
  4. 4위: 새벽에서 황혼까지 데이터 분석을 해보자!( 7/30 update! )
    1. 감성분석을 통해 크롤링한 데이터를 평가 후 활용
    2. 유동인구의 추이와 소비 패턴
5. 5위: [7/30 수정] 내 동년배들, 들어와! (feat. 비대면, 그룹핑이란 새로운 도전)
  1. 전년대비 전체적으로 소비가 감소하였다.
  2. 전년대비 20대의 의료/건강식품에 대한 소비가 유일하게 올라갔음.
     코로나 때문에 쓰지 못한 돈을 쓸 수 있을 때 더 많이 쓰게 된다는 '보복소비'로 추정됨.
  3. 전년도보다 소비가 올라갔다고 하더라도 점점 떨어지다가 5월 이후엔 전년대비 하락함.


***

신문기사 키워드 분석결과에서 부각된 키워드들과 겹치는 부분이 상당히 많다는 것으로, 1단계에서 했던 키워드 분석 결과가 상당히 신빙성있는 결과였다는 것을 검증할 수 있었습니다.
특히, 공포감이나 위기감의 조성이 효과적인 결과를 보였다는 결과가 겹쳤다는 것이 상당히 재밌었습니다.


***

# 3. 데이터 EDA 및 팩트 체크

우리에게 주어진 데이터가 주제에 맞는 데이터라는 것은 1단계에서 확인했고, 현재 가장 뜨거운 '서울'을 중심으로 자세하게 데이터를 탐색해보겠습니다.
2단계에서 알아보았던 솔루션의 데이터보다 현재 자료가 더 최신이라는 점을 생각하여, 업데이트 된 데이터로도 같은 결과가 나올 수 있는지 검증도 같이 실시하였습니다.
또한 알려진 사실들의 팩트체크도 같이 할 수 있다면 좋을 것입니다.


***

### 3단계 분석 결과 주요내용 간단 요약

1. 확진자 상태 별 분포 및 사망자 연령대 별 분포
  1. [2.1.A.a. 검증] 사망한 확진자는 생존중인 확진자들에 비해 증상 발현 직후부터 검사를 2~3일 늦게 받았다
  2. 전체 사망자 중 70% 이상이 70대 이상의 고령자들이다.
2. 확진자 연령대 별 분포 및 기간에 따른 연령대 별 확진자 추이
  1. [2.1.C.d. 절반 검증] 확진자 중 20대와 50대 확진자가 가장 많은 비율을 차지한다.
  2. [2.1.B.c. 검증] 20대 확진자 수가 급격하게 늘어난 시기는 2~3월 신천지 교회 집단감염 사태의 시기와 정확히 일치한다
  3. 2, 30대 확진자 비율은 전체 기간 중 대부분 상위권에 위치한다.
  4. 가장 최근인 6월에 갑자기 60대 환자의 비율이 급증하였고, 50대 환자의 비율 또한 증가하였다
3. 6월 5~60대 확진자들의 감염경로 분석
  1. 개인의 코로나 잠복 및 발생은 14일 이내에 끝난다고 하더라도, 집단감염이 발생하면 그 여파는 2~3달까지도 이어질 수 있다.
  2. 여가모임의 집단감염의 여파가 잠잠해진 가장 최근 시점에 주목되는 것은 지역사회의 집단감염이다.
  3. [2.1.B.b. 검증] 5~60대 고령자들의 감염은 같은 연령대의 접촉에 의해 가장 많이 발생한 것으로 확인되었습니다.
4. 연령대 별 유동인구와 확진자의 상관관계 분석
  1. 3~40대 유동인구가 가장 많으며, 2~50대 유동인구가 전체의 80% 가까이 된다.
  2. 연령대 별 유동인구와 코로나 확진자의 상관성이 놀라울 정도로 높은데, 이는 저연령(0~10대)대와 고연령대(50~70대)의 추 
     이가 비슷한 것이 그 이유이다.
  3. 10대에서 코로나 확진자가 적은 이유는 사회적 거리두기를 잘 실천했기 때문이다.
5. 일, 요일, 시간대 별 유동인구 추이
  1. 평일에 비해서 주말은 유동인구가 적고, 그 중 일요일이 유동인구가 가장 적다.
  2. 설날, 추석, 삼일절 황금연휴와 같은 연휴에는 유동인구가 크게 감소하는데, 지방으로 내려가서 데이터에서 그렇게 보이는 
     것으로 추정된다.
  3. 평일에 유동인구가 가장 높은 시간대는 출퇴근시간대인 08시, 18시이다.
6. Granger Causality를 통한 확진자 정보와 유동인구 변화의 인과관계 분석
  1. 신규 확진자 발생이 감소함에 따라 4월부터 유동인구가 점차 회복되었다.
  2. 코로나 확진자 정보는 최대 11일까지 서울 시민들의 이동량 변화에 중요한 영향을 미친다
  3. [2.1.B.a. 검증] 코로나 확진자 발생 직후 국민들의 공포심과 경각심이 최대화된다
  4. 코로나 확진자 정보가 서울 유동인구에 가장 큰 영향력을 발휘할 때는 6일 이내이다
7. 기간 별 기차 탑승객 분석 및 3.5~3.6 결과의 검증
  1. [3.5.1. 검증] 지방에 거주하지만 서울로 출퇴근하는 인구가 상당히 많다.
  2. [3.6.1. 검증] 명절에는 기차 이용객이 '지방에 거주하지만 서울로 출퇴근하는 인원 + 명절을 맞아 기차타고 귀향하는 인 
     원'이므로 더 많아진다
  3. 현재 서울 코로나 집단감염 사태 전국 확산를 막기 위해서는, 평일 08시, 평일18시(특히 금요일)을 1순위로, 토요일 9시와 
     일요일 19시를 2순위로 놓고 해당 시간대의 지방행 기차 승차객들을 더 신경써서 단속해야 한다
  4. 대구 신천지 코로나 사태와 같은 지방 집단감염이 다시 일어났을 때 서울로 확산되는 것을 막기 위해서는, 평일 08시, 금 
     요일19시, 토요일 11시, 토요일 15시, 일요일 15~19시를 1순위로, 평일 18시, 일요일 12시를 2순위로 놓고 해당 시간대의 
     기차 하차객들을 집중적으로 단속해야 한다
8. Granger Causality를 통한 확진자 정보와 기차 탑승객 변화의 인과관계 분석 및 3.6 검증
  1. [3.6.2. 검증] 전체적인 승객의 수는 2~3월 코로나 관련 사건 이후로 크게 급감하였는데, 재택근무로 전환된 인원은 아예 
    서울에 오지 않거나 지방으로 내려가지 않기 때문으로 볼 수 있습니다.
  2. [3.6.2. 검증] 지방 통행객에 비해 서울 유동인구는 매우 빠르게 회복되었고 얼마 지나지 않아 이태원 클럽 집단감염 사태 
     가 일어난 것을 보아 서울 시민들은 경각심을 더 가져야 한다.
  3. [3.6.3. 검증] 코로나 확진자 발생 직후 국민들의 공포심과 경각심이 최대화되며, 최대 5일까지 서울 기차역 탑승객의 변 
    화에 중요한 영향을 미친다.
  4. [3.6.5. 검증] 코로나 확진자 정보가 미치는 기간이 서울시 유동인구 데이터에 비해 절반정도로 짧은데, 이는 지방거주하 
    는 출퇴근 인원에 대한 빠른 대처로 인한 긍정적인 효과이다.
9. 교통카드 사용량에 따른 서울 지역 별 대중교통 유동인구 수 시각화
  1. 가장 붐비는 지역은 송파구, 강남구, 관악구, 강서구인데, 이는 출퇴근이나 일상생활을 할 때 필수적으로 지나치게 되는 교 
     통의 요지입니다.
  2. 가장 한적한 곳은 도봉구, 용산구, 종로구, 금천구인데, 해당 지역을 지나는 경로가 보다 안전할 것입니다.
10. 사랑제일교회 관련 서울 인접 지역 위험도 시각화
  1. 가장 통행인원이 많은 지역은 경기도 고양시, 경기도 부천시, 경기도 성남시입니다.
  2. 상당히 많은 인원이 강원도, 충청북도 등 거리가 꽤나 있는 곳까지 가는 것으로 확인되었습니다.


***

<pre>
<code>
data_base_path = 'data'
corona_data_base_path = pth.join(data_base_path, 'COVID_19')
kt_pop_base_path = pth.join(data_base_path, 'fpopl')
skt_pop_base_path = pth.join(data_base_path, 'skt_pop')
</code>
</pre>

<pre>
<code>
patient_info_df = pd.read_csv(pth.join(corona_data_base_path, 'PatientInfo.csv'))
patient_info_df = patient_info_df[patient_info_df['age'].notna()]
patient_info_df = patient_info_df.sort_values(by=['age'])
</code>
</pre>

<pre>
<code>
temp_patient_df = patient_info_df[patient_info_df['state'].notna()]
state_count_df = pd.DataFrame(temp_patient_df['state'].value_counts())
state_count_df = state_count_df.sort_values(by=['state'])
plt.figure(figsize=(10,3))
gs = gridspec.GridSpec(nrows=1,
                       ncols=3,
                       width_ratios=[3,2,5]
                      )

plt.subplot(gs[1])
sns.barplot(x=state_count_df.index, y='state', data=state_count_df, palette='Paired')
plt.ylabel('확진자 수')
plt.xlabel('감염 후 상태')
plt.xticks(np.arange(3), ['사망', '격리', '완치'])
plt.box(False)

plt.subplot(gs[0])
plt.pie(state_count_df.values.squeeze(), labels=['사망', '격리', '완치'], 
        radius=1.3, autopct='%0.1f%%')
plt.gcf().gca().add_artist(plt.Circle((0,0),0.3,fc='white'))

temp_patient_df = patient_info_df[patient_info_df['state'].notna()]
temp_patient_df = temp_patient_df[(temp_patient_df['symptom_onset_date'].notna()) & (temp_patient_df['symptom_onset_date'] != ' ')]
temp_patient_df = temp_patient_df[temp_patient_df['confirmed_date'].notna()]

temp_patient_df['symptom_onset_date'] = temp_patient_df['symptom_onset_date'].apply(lambda x: datetime.strptime(x, '%Y-%m-%d'))
temp_patient_df['confirmed_date'] = temp_patient_df['confirmed_date'].apply(lambda x: datetime.strptime(x, '%Y-%m-%d'))
temp_patient_df['difference_date'] = temp_patient_df['confirmed_date'] - temp_patient_df['symptom_onset_date']
temp_patient_df['difference_date'] = temp_patient_df['difference_date'].apply(lambda x: x.days)
temp_patient_df = temp_patient_df.sort_values(by=['state'])

plt.subplot(gs[2])
g = sns.barplot(x='difference_date', y='state', data=temp_patient_df, orient='h', ci=None, palette='Paired')
plt.text(x=6, y=0.85, s='+2~3일', color='r', ha='center')
plt.hlines(1, 4.5, 7.3, color='r', linestyles='dashed')
plt.yticks(np.arange(3), ['사망', '격리', '완치'])
plt.xlim(2, 7)
plt.xlabel('증상 발현 후 검사받기까지 걸린 일수')
plt.ylabel('감염 후 상태')
plt.tight_layout()
plt.box(False)

plt.suptitle('확진자 상태 별 분포', y=1.05,  fontsize=24)
plt.show()
print()


# patient_info_df = patient_info_df[patient_info_df['province'] == '서울'] # 3785 -> 584
temp_patient_df = patient_info_df[patient_info_df['state'].notna()]
temp_patient_df['age'] = temp_patient_df['age'].replace('100s', '90s')
patient_count_sr = (temp_patient_df['age']).value_counts()
deader_count_sr = (temp_patient_df[temp_patient_df['state']=='deceased']['age']).value_counts()

merged_df = pd.DataFrame()
merged_df['patient_count'] = patient_count_sr
merged_df['dead_count'] = deader_count_sr
age_percent =  temp_patient_df[temp_patient_df['state'] == 'deceased']['age'].value_counts()
age_percent /= age_percent.sum()
merged_df['age_percent'] = age_percent
merged_df = merged_df.fillna(0)
merged_df = merged_df.reset_index().sort_values(by=['index'])
merged_df['dead_percent'] = merged_df['dead_count']/merged_df['patient_count']


plt.figure(figsize=(10,3))
gs = gridspec.GridSpec(nrows=1,
                       ncols=2,
                       width_ratios=[4,2]
                      )

plt.subplot(gs[0])
g = sns.barplot(x='index', y='dead_percent', data=merged_df, palette='Paired')
for p in g.patches:
    g.annotate('{}%'.format((p.get_height()*100).astype(int)), 
                   (p.get_x() + p.get_width() / 2., p.get_height()), 
                   ha = 'center', va = 'center', 
                   xytext = (0, 9), 
                   textcoords = 'offset points')
plt.xticks(np.arange(10), list(map(lambda x: '{}대'.format(x), np.arange(10)*10)))
plt.xlabel('')
plt.ylabel('')
# plt.ylabel('Percentage(%)')
plt.yticks([])
plt.ylim(None, merged_df['dead_percent'].max()*1.2)
plt.title('연령대 별 치사율 (사망자 수 / 확진자 수)', fontsize=14)
plt.box(False)
plt.tight_layout()

plt.subplot(gs[1])
plt.rcParams.update({'font.size': 12})
plt.pie(merged_df['age_percent'], labels=list(map(lambda x: '{}대'.format(x), np.arange(10)*10)), 
        radius=1.3, autopct='%0.1f%%', labeldistance=0.9)
plt.gcf().gca().add_artist(plt.Circle((0,0),0.3,fc='white'))
plt.rcParams.update({'font.size': 15})
plt.title('전체 사망자 중 연령대 별 분포', fontsize=14)

plt.tight_layout()
plt.suptitle('사망자 연령대 별 분포', y=1.08, fontsize=24)
plt.show()

</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105447533-be83a080-5cb7-11eb-83a8-ef49fdbcbf35.png)

## 3.1. 확진자 상태 별 분포 및 사망자 연령대 별 분포

**접근법**

* 일단 '확진자'가 가장 중요한 키워드인 만큼, 확진자와 사망자 데이터에 초점을 맞추었습니다.
* 사망한 확진자와 그렇지 않은 확진자가 증상 발현 후 평균적으로 어느 정도의 시간이 걸렸는지를 시각화하였습니다.
* 일반적으로 알고 있는 '나이를 많이 먹을 수록 코로나가 더 치명적이다'라는 이야기도 같이 검증해보고 싶었기 때문에, 각 사망자의 연령대 별 분포도 같이 시각화하였습니다.

**결과**

1. [2단계 1.A.a. 검증] 확진자 상태 별 분포의 가장 오른쪽 그래프를 보았을 때, 사망한 확진자는 완치되거나 격리중인 확진자 
   들에 비해 증상 발현 직후부터 검사를 2~3일 늦게 받았다는 것을 확인할 수 있었습니다.
   6월까지 데이터가 업데이트 된 지금 시점에도 유효한 발견으로 검증되었습니다
2. 사망자 연령대 별 분포를 보았을 때, 70대 이상의 고령자분들이 전체 사망자 중 70% 이상을 차지합니다.
   나이를 많이 먹을 수록 코로나가 더 치명적이다라는 이야기는 사실로 검증되었습니다.


***

<pre>
<code>
plt.figure(figsize=(10,3))
gs = gridspec.GridSpec(nrows=1,
                       ncols=2,
                       width_ratios=[4,2]
                      )

plt.subplot(gs[0])
g = sns.barplot(x='index', y='patient_count', data=merged_df)
for p in g.patches:
    g.annotate('{}'.format(p.get_height().astype(int)), 
                   (p.get_x() + p.get_width() / 2., p.get_height()), 
                   ha = 'center', va = 'center', 
                   xytext = (0, 9), 
                   textcoords = 'offset points')
plt.xticks(np.arange(10), list(map(lambda x: '{}대'.format(x), np.arange(10)*10)))
plt.xlabel('')
plt.ylabel('확진자 수')
plt.yticks([])
plt.ylim(None, merged_df['patient_count'].max()*1.2)
plt.box(False)
plt.tight_layout()

plt.subplot(gs[1])
plt.rcParams.update({'font.size': 12})
plt.pie(merged_df['patient_count'], labels=list(map(lambda x: '{}대'.format(x), np.arange(10)*10)), 
        radius=1.3, autopct='%0.1f%%', explode=[0,0,0.15,0,0,0.15,0,0,0,0], shadow=True)
plt.gcf().gca().add_artist(plt.Circle((0,0),0.3,fc='white'))
plt.rcParams.update({'font.size': 15})

plt.tight_layout()
plt.suptitle('확진자 연령대 별 분포', y=1.05, fontsize=24)
plt.show()
print()


temp_patient_df = patient_info_df[patient_info_df['age'].notna()]
temp_patient_df = temp_patient_df[temp_patient_df['confirmed_date'].notna()]
temp_patient_df['age'] = temp_patient_df['age'].replace('100s', '90s')
temp_patient_df['patient_count'] = temp_patient_df['confirmed_date'].notna().astype(int)
temp_patient_df = temp_patient_df[['age', 'confirmed_date', 'patient_count']]
temp_patient_df['confirmed_date'] = temp_patient_df['confirmed_date'].apply(lambda x: str(x)[0:7].replace('-', ''))
temp_patient_df = temp_patient_df.groupby(['age', 'confirmed_date'], as_index=False).sum()
for target_age in temp_patient_df['age'].unique():
    for target_date in temp_patient_df['confirmed_date'].unique():
        if not any(temp_patient_df[temp_patient_df['age']==target_age]['confirmed_date']==target_date):
            temp_patient_df = temp_patient_df.append({'age':target_age, 'confirmed_date':target_date, 'patient_count':0}, ignore_index=True)
temp_patient_df = temp_patient_df.sort_values(by=['confirmed_date', 'age'])

plt.figure(figsize=(15,5))
gs = gridspec.GridSpec(nrows=1,
                       ncols=3,
                       width_ratios=[4,4,4]
                      )

plt.subplot(gs[0])
ax = sns.barplot(x='confirmed_date', y='patient_count', hue='age', data=temp_patient_df, dodge=False)
plt.xlim(-1,7.5)
plt.xticks(rotation=90)
plt.xlabel('')
plt.ylabel('확진자 수')
handles, labels = ax.get_legend_handles_labels()
labels, handles = zip(*sorted(zip(labels, handles), key=lambda t: t[0]))
ax.legend(handles, labels)

plt.subplot(gs[1])
ax = sns.lineplot(x='confirmed_date', y='patient_count', hue='age', data=temp_patient_df)
plt.xlim(-0.5,7)
plt.xticks(rotation=90)
plt.xlabel('')
plt.ylabel('')
handles, labels = ax.get_legend_handles_labels()
labels, handles = zip(*sorted(zip(labels, handles), key=lambda t: t[0])[:-1])
ax.legend(handles, labels)

temp_patient_df_2 = temp_patient_df.copy()
temp_patient_df_3 = temp_patient_df.groupby(['confirmed_date'], as_index=False).sum()
temp_patient_df_3 = temp_patient_df_3.set_index('confirmed_date')
for target_date in temp_patient_df_3.index:
    temp_patient_df_2.loc[temp_patient_df_2['confirmed_date']==target_date, 'patient_count'] /= temp_patient_df_3.loc[target_date].values[0]
plt.subplot(gs[2])
ax = sns.lineplot(x='confirmed_date', y='patient_count', hue='age', data=temp_patient_df_2)
plt.xlim(-0.5,8)
plt.xticks(rotation=90)
plt.xlabel('')
plt.ylabel('Percentage(%)')
handles, labels = ax.get_legend_handles_labels()
labels, handles = zip(*sorted(zip(labels, handles), key=lambda t: t[0])[:-1])
ax.legend(handles, labels)


plt.suptitle('기간에 따른 연령대 별 확진자 추이', y=1.1, fontsize=32)
plt.tight_layout()
plt.show()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105447781-36ea6180-5cb8-11eb-87f7-afe2ff91850b.png)

## 3.2. 확진자 연령대 별 분포 및 기간에 따른 연령대 별 확진자 추이

**접근법**

* [2단계 1.C.d.] 결과를 비롯한 여러 분석에서 확진자들의 수가 연령대에 따라 편차가 크다는 결과가 많아, 확진자들의 연령대 별 분포를 시각화하였고, 더 자세한 추이를 알아보기 위해서 기간에 따른 연령대 별 확진자 분포 또한 시각화하였습니다.

**결과**

1. [2단계 1.C.d. 절반 검증] 확진자 중 20대와 50대 확진자가 가장 많다는 것을 확인할 수 있었습니다.
   유동인구나 교통량이 어떤 관련이 있는지는 아래에서 같이 확인해보겠습니다.
2. [2단계 1.B.c. 검증] 기간에 따른 연령대 별 확진차 수를 보았을 떄, 20대 확진자 수가 급격하게 늘어난 시기는 2~3월 신천 
   지 교회 집단감염 사태의 시기와 정확히 일치한다는 것을 확인할 수 있었습니다.
3. 2, 30대 확진자 비율은 전체 기간 중 대부분 상위권에 위치한다는 것 또한 알 수 있었습니다.
4. 6월에 갑자기 60대 환자의 비율이 급증하였고, 50대 환자의 비율 또한 증가하였다는 것을 볼 수 있는데, 이를 아래에서 조금 
   더 자세히 알아보겠습니다.

***

<pre>
<code>
temp_patient_df = patient_info_df.loc[patient_info_df['age'].notna()].copy()
temp_patient_df['age'] = temp_patient_df['age'].replace('100s', '90s')
temp_patient_df['patient_count'] = temp_patient_df['confirmed_date'].notna().astype(int)
temp_patient_df['confirmed_date'] = temp_patient_df['confirmed_date'].apply(lambda x: str(x)[0:7].replace('-', ''))
# temp_patient_df = temp_patient_df.groupby(['age', 'confirmed_date'], as_index=False).sum()

plt.figure(figsize=(10,3))
gs = gridspec.GridSpec(nrows=1,
                       ncols=2,
                       width_ratios=[2,3]
                      )
temp_case_df = temp_patient_df[(temp_patient_df['confirmed_date']=='202006') & (temp_patient_df['age']=='50s')]
case_count_sr = (temp_case_df['infection_case']).value_counts()
plt.subplot(gs[0])
plt.rcParams.update({'font.size': 12})
plt.pie(case_count_sr, labels=case_count_sr.index, 
        radius=1.3, autopct='%0.1f%%', shadow=True)
plt.gcf().gca().add_artist(plt.Circle((0,0),0.3,fc='white'))
# plt.xticks(np.arange(10), list(map(lambda x: '{}대'.format(x), np.arange(10)*10)))
plt.xlabel('')
plt.ylabel('')
# plt.ylim(None, temp_patient_df['patient_count'].max()*1.2)
plt.box(False)
plt.rcParams.update({'font.size': 15})
plt.title('감염 경로', y=1.1)
plt.tight_layout()

temp_infection_df = temp_patient_df[(temp_patient_df['confirmed_date']=='202006') & (temp_patient_df['age']=='50s')]
temp_infection_df = temp_infection_df[temp_infection_df['infected_by'].notna()]
temp_infection_id_sr = temp_infection_df['infected_by'].apply(lambda x: int(x.split(',')[0]))
infection_mask = temp_patient_df['patient_id'].apply(lambda x: x in temp_infection_id_sr.values)
temp_infection_df = temp_patient_df[infection_mask]
infection_age_count_sr = temp_infection_df['age'].value_counts().sort_index()

plt.subplot(gs[1])
plt.rcParams.update({'font.size': 12})
plt.pie(infection_age_count_sr, labels=infection_age_count_sr.index, 
        radius=1.3, autopct='%0.1f%%', explode=[0,0,0.1,0], shadow=True)
# plt.pie(patient_count_sr, radius=1.3, autopct='%0.1f%%', shadow=True)
plt.gcf().gca().add_artist(plt.Circle((0,0),0.3,fc='white'))
# plt.xticks(np.arange(10), list(map(lambda x: '{}대'.format(x), np.arange(10)*10)))
plt.xlabel('')
plt.ylabel('')
# plt.ylim(None, temp_patient_df['patient_count'].max()*1.2)
plt.box(False)
plt.rcParams.update({'font.size': 15})
plt.title('접촉자의 연령대', y=1.1)
plt.tight_layout()

plt.tight_layout()
plt.suptitle('6월 50대 확진자 감염경로 분석', y=1.05, fontsize=24)
plt.show()
print()

temp_patient_df = patient_info_df.loc[patient_info_df['age'].notna()].copy()
temp_patient_df['age'] = temp_patient_df['age'].replace('100s', '90s')
temp_patient_df['patient_count'] = temp_patient_df['confirmed_date'].notna().astype(int)
temp_patient_df['confirmed_date'] = temp_patient_df['confirmed_date'].apply(lambda x: str(x)[0:7].replace('-', ''))
# temp_patient_df = temp_patient_df.groupby(['age', 'confirmed_date'], as_index=False).sum()

plt.figure(figsize=(10,3))
gs = gridspec.GridSpec(nrows=1,
                       ncols=2,
                       width_ratios=[2,3]
                      )
temp_case_df = temp_patient_df[(temp_patient_df['confirmed_date']=='202006') & (temp_patient_df['age']=='60s')]
case_count_sr = (temp_case_df['infection_case']).value_counts()
plt.subplot(gs[0])
plt.rcParams.update({'font.size': 12})
plt.pie(case_count_sr, labels=case_count_sr.index, 
        radius=1.3, autopct='%0.1f%%', shadow=True)
plt.gcf().gca().add_artist(plt.Circle((0,0),0.3,fc='white'))
# plt.xticks(np.arange(10), list(map(lambda x: '{}대'.format(x), np.arange(10)*10)))
plt.xlabel('')
plt.ylabel('')
# plt.ylim(None, temp_patient_df['patient_count'].max()*1.2)
plt.box(False)
plt.rcParams.update({'font.size': 15})
plt.title('감염 경로', y=1.05)
plt.tight_layout()

temp_infection_df = temp_patient_df[(temp_patient_df['confirmed_date']=='202006') & (temp_patient_df['age']=='60s')]
temp_infection_df = temp_infection_df[temp_infection_df['infected_by'].notna()]
temp_infection_id_sr = temp_infection_df['infected_by'].apply(lambda x: int(x.split(',')[0]))
infection_mask = temp_patient_df['patient_id'].apply(lambda x: x in temp_infection_id_sr.values)
temp_infection_df = temp_patient_df[infection_mask]
infection_age_count_sr = temp_infection_df['age'].value_counts().sort_index()

plt.subplot(gs[1])
plt.rcParams.update({'font.size': 12})
plt.pie(infection_age_count_sr, labels=infection_age_count_sr.index, 
        radius=1.3, autopct='%0.1f%%', explode=[0,0,0.1,0], shadow=True)
# plt.pie(patient_count_sr, radius=1.3, autopct='%0.1f%%', shadow=True)
plt.gcf().gca().add_artist(plt.Circle((0,0),0.3,fc='white'))
# plt.xticks(np.arange(10), list(map(lambda x: '{}대'.format(x), np.arange(10)*10)))
plt.xlabel('')
plt.ylabel('')
# plt.ylim(None, temp_patient_df['patient_count'].max()*1.2)
plt.box(False)
plt.rcParams.update({'font.size': 15})
plt.title('접촉자의 연령대', y=1.05)
plt.tight_layout()

plt.tight_layout()
plt.suptitle('6월 60대 확진자 감염경로 분석', y=1.05, fontsize=24)
plt.show()
print()
</code>
</pre>


![](https://user-images.githubusercontent.com/38639197/105447877-76b14900-5cb8-11eb-8d24-ace16dc25120.png)

## 3.3. 6월 5~60대 확진자들의 감염경로 분석

**접근법**

* 6월에 5~60대 확진자의 비율이 크게 늘어났다는 점에 따라, 해당 확진자들의 감염경로를 시각화하였습니다.
* 해당 확진자들이 어떻게 감염이 되었는지, 보균자와의 접촉에 의한 감염이 가장 큰 부분을 차지하는데, 감염시킨 보균자의 연 
  령대는 어떻게 되었는지를 보았습니다.

**결과**

1. 5, 6월에 발생했던 대전의 둔산전자타운과 오렌지타운의 사례를 확인할 수 있었습니다.
   앞선 분석의 20대 확진자 수의 추이나 이 분석결과를 보면, 비록 개인의 코로나 잠복 및 발생은 14일 이내에 끝난다고 하더 
   라도, 집단감염이 발생하면 그 여파는 1~2달까지도 이어질 수 있다는 것을 확인하였습니다.
2. 신천지 교회 사태와 같은 여가모임의 집단감염의 여파가 잠잠해진 가징 최근 시점에 주목되는 것은 지역사회의 집단감염이었 
   습니다.
   구로 콜센터나 둔산전자타운의 경우와 같이 생계를 위한 일을 하러 가는 곳으로서 활동을 강제로 그만두게 할 수 없는 경우에 
   대한 대책이 필요해보입니다.
3. [2단계 1.B.b. 검증] 5~60대 고령자들의 감염은 같은 연령대의 접촉에 의해 가장 많이 발생한 것으로 확인되었습니다.
   따라서 고령층이 집단으로 있는 곳에는 더욱 철저한 방역이 필요해보입니다.

***

<pre>
<code>
adstrd_df = pd.read_csv(pth.join(kt_pop_base_path, 'adstrd_master.csv'))
brtc_nm_dict = {k:v for k,v in adstrd_df[['adstrd_code', 'brtc_nm']].values}
signgu_nm_dict = {k:v for k,v in adstrd_df[['adstrd_code', 'signgu_nm']].values}

kt_pop_csv_filename_list = [filename for filename in os.listdir(kt_pop_base_path) if filename.startswith('fpopl')]
kt_pop_df_list = [pd.read_csv(pth.join(kt_pop_base_path, filename)) for filename in kt_pop_csv_filename_list]
kt_pop_df = pd.concat(kt_pop_df_list, ignore_index=True)
kt_pop_df['brtc_nm'] = pd.Series(kt_pop_df['adstrd_code'].apply(lambda x: brtc_nm_dict.get(x, x)), name='brtc_nm')
kt_pop_df['signgu_nm'] = pd.Series(kt_pop_df['adstrd_code'].apply(lambda x: signgu_nm_dict.get(x, x)), name='signgu_nm')
kt_pop_df = kt_pop_df.drop(columns='adstrd_code').dropna()
kt_pop_df = kt_pop_df.sort_values(by=['base_ymd'])
kt_pop_df['agrde_se_code'] = kt_pop_df['agrde_se_code'].apply(lambda x: int(x[-2:]))
kt_pop_df['brtc_nm'] = kt_pop_df['brtc_nm'].apply(lambda x: '서울' if x=='서울특별시' else x)

skt_pop_csv_filename_list = [filename for filename in os.listdir(skt_pop_base_path) if filename.endswith('csv')]
skt_pop_df_list = [pd.read_csv(pth.join(skt_pop_base_path, filename)) for filename in skt_pop_csv_filename_list]
skt_pop_df = pd.concat(skt_pop_df_list, ignore_index=True)
skt_pop_df = skt_pop_df.rename(columns = {
    '일자':'base_ymd', '시간(1시간단위)':'tmzon_se_code', '연령대(10세단위)':'agrde_se_code', 
    '성별':'sexdstn_se_code', '시':'brtc_nm', '군구':'signgu_nm', '유동인구수':'popltn_cascnt'
})
skt_pop_df['sexdstn_se_code'] = skt_pop_df['sexdstn_se_code'].apply(lambda x: 'M' if x=='남성' else 'F')
skt_pop_df = skt_pop_df.sort_values(by='base_ymd')

temp_kt_df = kt_pop_df[(kt_pop_df['base_ymd']>=20200301) <20200401)]
temp_skt_df = skt_pop_df[(skt_pop_df['base_ymd']>=20200301) <20200401)]
skt_pop_df['popltn_cascnt'] = skt_pop_df['popltn_cascnt'] * (temp_kt_df['popltn_cascnt'].sum() / temp_skt_df['popltn_cascnt'].sum())

</code>
</pre>


* 기존 KT 유동인구 데이터는 기간이 3월까지밖에 없어서 외부 데이터인 SKT 유동인구 데이터를 같이 사용하였습니다.
* 두 데이터는 기간 뿐만 아니라 연령대, 인구총량 등이 모두 다르기 때문에, 이 중 2020년 3월 기간이 겹친다는 점을 이용해서 (유동인구 컬럼 / 2020년 3월 SKT 유동인구총량 * 2020년 3월 KT 유동인구총량)을 하는 식으로 인구수 정규화를 해주었습니다
* 두 데이터는 서울 지역에서만 채집된 데이터입니다.

***


<pre>
<code>
temp_kt_data_df = kt_pop_df.copy()
temp_kt_data_df['base_ymd'] = temp_kt_data_df['base_ymd'].astype(str)
temp_kt_data_df = temp_kt_data_df.drop(columns=['tmzon_se_code', 'sexdstn_se_code', 'brtc_nm', 'signgu_nm'])
temp_kt_data_df = temp_kt_data_df.groupby(['base_ymd', 'agrde_se_code'], as_index=False).sum().sort_values(by=['base_ymd', 'agrde_se_code'])

temp_skt_data_df = skt_pop_df.copy()
temp_skt_data_df['base_ymd'] = temp_skt_data_df['base_ymd'].astype(str)
temp_skt_data_df = temp_skt_data_df.drop(columns=['tmzon_se_code', 'sexdstn_se_code', 'brtc_nm', 'signgu_nm'])
temp_skt_data_df = temp_skt_data_df.groupby(['base_ymd', 'agrde_se_code'], as_index=False).sum().sort_values(by=['base_ymd', 'agrde_se_code'])

temp_pop_df = pd.concat([temp_kt_data_df, temp_skt_data_df])
temp_pop_df = temp_pop_df.groupby(['base_ymd', 'agrde_se_code'], as_index=False).sum().sort_values(by=['base_ymd', 'agrde_se_code'])

### merge age>70s to 70s
temp_patient_df = patient_info_df.loc[patient_info_df['age'].notna()].copy()
temp_patient_df = temp_patient_df.loc[temp_patient_df['confirmed_date'].notna()]
temp_patient_df['age'] = temp_patient_df['age'].replace('100s', '90s')
for target_ages in temp_patient_df['age'].unique():
    if target_ages > '70s':
        temp_patient_df['age'] =  temp_patient_df['age'].replace(target_ages, '70s')
patient_age_sr = temp_patient_df['age'].value_counts().sort_index()
temp_patient_age_df = pd.DataFrame(patient_age_sr).reset_index()
temp_patient_age_df = temp_patient_age_df.rename(columns={'index':'age', 'age':'count'})

temp_patient_df = patient_info_df.loc[patient_info_df['age'].notna()].copy()
temp_patient_df = temp_patient_df.loc[temp_patient_df['confirmed_date'].notna()]
temp_patient_df['confirmed_date'] = temp_patient_df['confirmed_date'].apply(lambda x: x.replace('-', ''))
pop_date_min, pop_date_max = temp_pop_df['base_ymd'].min(), temp_pop_df['base_ymd'].max()
temp_patient_df = temp_patient_df[(temp_patient_df['confirmed_date']>pop_date_min) <=pop_date_max)]
temp_confirmed_date_array = temp_patient_df['confirmed_date'].unique()
confirmed_date_min, confirmed_date_max = temp_confirmed_date_array.min(), temp_confirmed_date_array.max()
temp_pop_df_2 = temp_pop_df[(temp_pop_df['base_ymd']>confirmed_date_min) <=confirmed_date_max)].copy()
pop_date_min, pop_date_max = temp_pop_df_2['base_ymd'].min(), temp_pop_df_2['base_ymd'].max()

temp_kt_data_df_2 = temp_kt_data_df.copy()
temp_kt_data_df_2 = temp_kt_data_df_2[(temp_kt_data_df_2['base_ymd']>=pop_date_min) <=pop_date_max)]
temp_kt_data_df_2['agrde_se_code'] = temp_kt_data_df_2['agrde_se_code'].apply(lambda x: x//10*10)
temp_kt_data_df_2 = temp_kt_data_df_2.groupby(['agrde_se_code'], as_index=False).sum().sort_values(by=['agrde_se_code'])
temp_kt_data_df_2['popltn_cascnt'] /= temp_kt_data_df_2['popltn_cascnt'].sum()
temp_skt_data_df_2 = temp_skt_data_df[(temp_skt_data_df['base_ymd']>=pop_date_min) <=pop_date_max)].copy()
temp_skt_data_df_2 = temp_skt_data_df_2.groupby(['agrde_se_code'], as_index=False).sum().sort_values(by=['agrde_se_code'])
temp_skt_data_df_2['popltn_cascnt'] /= temp_skt_data_df_2['popltn_cascnt'].sum()
temp_pop_age_df_2 = pd.concat([temp_kt_data_df_2, temp_skt_data_df_2])
temp_pop_age_df_2 = temp_pop_age_df_2.groupby(['agrde_se_code'], as_index=False).mean().sort_values(by=['agrde_se_code'])

temp_pop_age_df_2['agrde_se_code'] = temp_pop_age_df_2['agrde_se_code'].apply(lambda x: (x//10)*10)
temp_pop_age_df_2 = temp_pop_age_df_2.groupby(['agrde_se_code'], as_index=False).sum().sort_values(by=['agrde_se_code']).copy()
temp_pop_age_df_3 = pd.DataFrame()
temp_pop_age_df_3['age'] = temp_pop_age_df_2['agrde_se_code'].astype(int)
temp_pop_age_df_3['percentage'] = temp_pop_age_df_2['popltn_cascnt'] * 100
temp_pop_age_df_3['type'] = '유동인구'

plt.figure(figsize=(10,4))

temp_patient_df = temp_patient_age_df.copy()
temp_patient_df['count'] /= temp_patient_df['count'].sum()
temp_patient_df['percentage'] = temp_patient_df['count'] * 100
temp_patient_df_2 = pd.DataFrame()
temp_patient_df_2['age'] = temp_patient_df['age'].apply(lambda x: int(x[:-1]))
temp_patient_df_2['percentage'] = temp_patient_df['count'] * 100
temp_patient_df_2['type'] = '코로나'

merged_temp_df = pd.concat([temp_pop_age_df_3, temp_patient_df_2], ignore_index=True)
plt.subplot(1,2,1)
sns.barplot(x='age', y='percentage', hue='type', data=merged_temp_df)
x_labels = merged_temp_df['age'].unique()
plt.xticks(np.arange(len(x_labels)), list(map(lambda x: '{}대'.format(x), x_labels)), rotation=90)
plt.xlabel('연령대')
plt.xlim(None, 10)
plt.ylabel('Percentage(%)')
plt.ylim(0, 27)
plt.title('연령대 별 유동인구와 확진자 분포')
plt.tight_layout()

plt.subplot(1,2,2)
temp_df = pd.DataFrame({
    'kt_pop_age_cnt':temp_pop_age_df_2['popltn_cascnt'].values, 
    'patient_age_cnt':temp_patient_df['count'].values
})
sns.regplot(x='kt_pop_age_cnt', y='patient_age_cnt', data=temp_df)
pearson_cc, pearson_p_value = scipy.stats.pearsonr(temp_df['kt_pop_age_cnt'], temp_df['patient_age_cnt'])
plt.title('Pearson\'s CC: {:0.04f}, P-value: {:0.04f}'.format(pearson_cc, pearson_p_value), fontsize=14)
plt.xlabel('유동인구')
plt.ylabel('확진자')
plt.tight_layout()
plt.show()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105448076-ea535600-5cb8-11eb-976f-e0dcca91f7d4.png)

## 3.4. 연령대 별 유동인구와 확진자의 상관관계 분석

**접근법**

* [2단계 1.C.d.] 연령대 별 유동인구와 확진자의 관계를 알아보기 위해서 각 연령별 비율을 시각화하고 피어슨 상관계수(Pearson's Correlation Coefficient)를 표시하였습니다.
* 확진자가 처음 발생한 1월 20일부터 데이터의 마지막 날짜인 6월 30일까지의 데이터만 사용하였습니다.
  KT와 SKT 유동인구 데이터 각각의 양과 연령범위가 달라서 연령 별 유동인구 백분율로 바꾼 후 평균을 내는 식으로 전처리하였습니다.
* 나이대는 0~70대, 10살 간격으로 동일하게 맞추었습니다.

**결과**

1. [2단계 1.C.d. 나머지 검증] 3~40대 유동인구가 가장 많으며, 2~50대 유동인구가 전체의 80% 가까이 된다는 것을 확인할 수 있었습니다.
2. 계산된 피어슨 상관계수값을 보면 연령대 별 유동인구와 코로나 확진자의 상관성이 놀라울 정도로 높다는 것을 확인할 수 있었는데, 저연령(0~10대)대와 고연령대(50~70대)의 추이가 비슷한 것이 그 원인인 듯 합니다.
3. 10대 확진자가 적은 이유는 많이 돌아다니지 않아서라고 볼 수 있는데, 이는 10대에서 코로나 확진자가 적은 이유는 사회적 
   거리두기를 잘 실천했기 때문이라고 볼 수도 있을 듯 합니다.
   0대는 너무 영유아들이라 이동을 자제했기 때문이 아니라 이동할 일이 없기 때문에 감염자가 적은 것으로 여겨집니다.


***

<pre>
<code>
kr_weekday_list = ['월', '화', '수', '목', '금', '토', '일']

temp_kt_data_df = kt_pop_df.copy()
temp_kt_data_df = temp_kt_data_df[temp_kt_data_df['agrde_se_code'] >= 20]
temp_kt_data_df = temp_kt_data_df.drop(columns=['sexdstn_se_code', 'agrde_se_code', 'brtc_nm', 'signgu_nm'])
temp_kt_data_df = temp_kt_data_df.drop(columns=['tmzon_se_code'])
temp_kt_data_df = pd.concat([
    temp_kt_data_df[(temp_kt_data_df['base_ymd'].astype(str)>='20190102') <'20190401')],
    temp_kt_data_df[(temp_kt_data_df['base_ymd'].astype(str)>='20200101') <'20200401')],
], ignore_index=True)

temp_skt_data_df = skt_pop_df.copy()
temp_skt_data_df = temp_skt_data_df[temp_skt_data_df['agrde_se_code'] >= 20]
temp_skt_data_df = temp_skt_data_df.drop(columns=['agrde_se_code', 'sexdstn_se_code', 'brtc_nm', 'signgu_nm'])
temp_skt_data_df = temp_skt_data_df.drop(columns=['tmzon_se_code'])
temp_skt_data_df = pd.concat([
    temp_skt_data_df[(temp_skt_data_df['base_ymd'].astype(str)>='20190401') <='20190630')],
    temp_skt_data_df[(temp_skt_data_df['base_ymd'].astype(str)>='20200401') <='20200628')]
], ignore_index=True)

temp_merged_data_df = pd.concat([temp_kt_data_df, temp_skt_data_df], ignore_index=True)
temp_merged_data_df = temp_merged_data_df.groupby(['base_ymd'], as_index=False).sum().sort_values(by='base_ymd')

temp_check_array = np.gradient(temp_merged_data_df['popltn_cascnt'].ewm(alpha=0.1).mean())
temp_check_array /= temp_check_array.max()
check_array = np.zeros_like(temp_check_array)
for i in range(len(check_array)-1):
    check_array[i] = 1 if temp_check_array[i]<0 and temp_check_array[i+1]>0 else 0
check_index = np.where(check_array > 0)[0]
    
checked_times = temp_merged_data_df['base_ymd'][check_index].astype(str)
checked_times = checked_times.apply(lambda x: datetime.strptime(x, '%Y%m%d'))
checked_times_str_list = ['{}({})'.format(timestamp.strftime('%y%m%d'), kr_weekday_list[timestamp.weekday()]) for timestamp in checked_times]

plt.figure(figsize=(18,4))
gs = gridspec.GridSpec(nrows=1,
                       ncols=2,
                       width_ratios=[6,2]
                      )

plt.subplot(gs[0])
# sns.lineplot(x=np.arange(len(temp_merged_data_df)), y=temp_merged_data_df['popltn_cascnt'], data=temp_kt_data_df, label='Original')
sns.lineplot(x=np.arange(len(temp_merged_data_df)), y=temp_merged_data_df['popltn_cascnt'].ewm(alpha=0.1).mean(), data=temp_kt_data_df, label='Smoothed')

plt.xticks(check_index, checked_times_str_list, rotation=90, fontsize=11)
plt.xlim(-len(temp_merged_data_df)*0.03, len(temp_merged_data_df)*1.03)
plt.ylim(temp_merged_data_df['popltn_cascnt'].min()*0.95, temp_merged_data_df['popltn_cascnt'].max()*1.05)
plt.ylabel('유동인구')
for i, dist_day in enumerate(check_index[:-1]):
    plt.axvline(check_index[i], color='r', alpha=0.5, linestyle='--')
#     temp_derive_time = (checked_times.iloc[i+1] - checked_times.iloc[i]).days
#     plt.text(check_index[i]+(check_index[i+1]-check_index[i])/2, temp_kt_data_df['popltn_cascnt'].min()*1.03, str(temp_derive_time)+'\ndays', ha='center', va='center', fontsize=12)
plt.legend(loc='upper right', fontsize=18)
plt.title('일 별 유동인구 [19년 1월 ~ 19년 6월, 20년 1월 ~ 20년 6월]')

temp_merged_data_df = temp_merged_data_df.copy()
temp_merged_data_df = temp_merged_data_df.groupby(['base_ymd'], as_index=False).sum().sort_values(by='base_ymd')

plt.subplot(gs[1])
autocorr_result_list = []
for shift_i in range(2, 13):
    autocorr_result_list.append(temp_merged_data_df['popltn_cascnt'].autocorr(shift_i))
autocorr_result = np.array(autocorr_result_list) 
sns.lineplot(x=np.arange(len(autocorr_result)), y=autocorr_result, marker='o')
plt.axvline(5, color='r', alpha=0.75, linestyle='--')
plt.xticks(np.arange(len(autocorr_result)), list(map(lambda x: '+{:02d}일'.format(x), np.arange(len(autocorr_result))+2)), rotation=90)
plt.xlabel('Shifting 간격')
plt.ylabel('Correlation Coefficient')
plt.title('일 별 유동인구 Auto Correlation')

plt.suptitle('일, 요일, 시간대 별 유동인구 추이', y=1.1, fontsize=28)
plt.show()

kr_weekday_list = ['월', '화', '수', '목', '금', '토', '일']

temp_kt_day_df = kt_pop_df.copy()
temp_kt_day_df = temp_kt_day_df.drop(columns=['sexdstn_se_code', 'brtc_nm', 'signgu_nm', 'agrde_se_code', 'tmzon_se_code'])
temp_kt_day_df = temp_kt_day_df.groupby(['base_ymd'], as_index=False).sum().sort_values(by=['base_ymd'])
temp_kt_day_df['weekday'] = temp_kt_day_df['base_ymd'].apply(lambda x: datetime.strptime(str(x), '%Y%m%d').weekday())

temp_skt_day_df = skt_pop_df.copy()
temp_skt_day_df = temp_skt_day_df.drop(columns=['sexdstn_se_code', 'brtc_nm', 'signgu_nm', 'agrde_se_code', 'tmzon_se_code'])
temp_skt_day_df = temp_skt_day_df.groupby(['base_ymd'], as_index=False).sum().sort_values(by=['base_ymd'])
temp_skt_day_df['weekday'] = temp_skt_day_df['base_ymd'].apply(lambda x: datetime.strptime(str(x), '%Y%m%d').weekday())

temp_merged_df = pd.concat([temp_kt_day_df, temp_skt_day_df], ignore_index=True)

plt.figure(figsize=(18,4))
gs = gridspec.GridSpec(nrows=1,
                       ncols=2,
                       width_ratios=[1,4]
                      )

plt.subplot(gs[0])
sns.barplot(x='weekday', y='popltn_cascnt', data=temp_merged_df, ci=None)
plt.xlabel('')
plt.xticks(temp_merged_df['weekday'], [kr_weekday_list[each_weekday] for each_weekday in temp_merged_df['weekday']])
plt.ylabel('유동인구수')
plt.ylim(0.94*1e8, 1.06*1e8)
plt.title('요일별 유동인구 추이')
plt.tight_layout()

def process_weekday(day_str):
    day_numb = datetime.strptime(str(day_str), '%Y%m%d').weekday()
    if day_numb <= 4:
        return '평일'
    elif day_numb == 5:
        return '토요일'
    elif day_numb == 6:
        return '일요일'

temp_kt_day_df = kt_pop_df.copy()
temp_kt_day_df = temp_kt_day_df.drop(columns=['sexdstn_se_code', 'brtc_nm', 'signgu_nm', 'agrde_se_code'])
temp_kt_day_df = temp_kt_day_df.groupby(['base_ymd', 'tmzon_se_code'], as_index=False).sum().sort_values(by=['base_ymd', 'tmzon_se_code'])
temp_kt_day_df['weekday'] = temp_kt_day_df['base_ymd'].apply(process_weekday)

temp_skt_day_df = skt_pop_df.copy()
temp_skt_day_df = temp_skt_day_df.drop(columns=['sexdstn_se_code', 'brtc_nm', 'signgu_nm', 'agrde_se_code'])
temp_skt_day_df = temp_skt_day_df.groupby(['base_ymd', 'tmzon_se_code'], as_index=False).sum().sort_values(by=['base_ymd', 'tmzon_se_code'])
temp_skt_day_df['weekday'] = temp_skt_day_df['base_ymd'].apply(process_weekday)

temp_merged_df = pd.concat([temp_kt_day_df, temp_skt_day_df], ignore_index=True)
plt.subplot(gs[1])
sns.lineplot(x='tmzon_se_code', y='popltn_cascnt', hue='weekday', data=temp_merged_df, ci=75, marker='o')
plt.xlabel('')
plt.xticks(temp_merged_df['tmzon_se_code'], temp_merged_df['tmzon_se_code'].apply(lambda x: '{:02d}시'.format(x)), rotation=90)
plt.xlim(-1, 26)
plt.ylabel('유동인구수')
plt.title('시간대 별 유동인구 추이')
plt.legend(loc='upper right')
plt.tight_layout()
plt.show()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105448244-46b67580-5cb9-11eb-9978-baff7fcc9a90.png)

## 3.5. 일, 요일, 시간대 별 유동인구 추이

**접근법**

* 유동인구의 기간, 요일 별 추이를 시각화하였습니다.
* 유동인구가 일정 간격으로 감소하는 간격을 자세히 보기 위해서, 노이즈 제거를 위해 Exponentially Weighted Moving Average(EWMA)를 적용하고, 2차미분 한 곳이 0보다 큰 곳(오목점)을 각 포인트로 잡아서 계산하였습니다.
* 일정으로 반복되는 정확한 주기를 알기 위해서 Auto correlation을 계산하였습니다.
* 요일 별 평균 유동인구수를 시각화하고, 유의미한 차이를 보이는 평일과 주말을 나눠서 시각화하였습니다.

**결과**

1. 19년 1월 6일, 13일, 20일... 유동인구가 급격하게 감소하는 구간은 7일마다 일정하게 반복되는 것을 확인하였으며, 이는 주말인 일요일이었습니다.
주말에는 더 많이 놀러다니니 유동인구가 더 많을 것이라는 예상과는 달리, 평일에 비해서 주말은 유동인구가 적고, 그 중 일요일이 유동인구가 가장 적다는 것을 확인할 수 있었습니다.
그 이유는 이후 [3.7]기차 승하차객 데이터 분석을 통해 같이 알아보겠습니다.
2. 주말과 마찬가지로 설날, 추석, 삼일절 황금연휴와 같은 연휴에는 유동인구가 크게 감소한다는 것을 볼 수 있습니다. 데이터가 서울 지역에 한정된 데이터들이니, 지방으로 내려간 것으로 추정됩니다.
3. 평일에 유동인구가 가장 높은 시간대는 출퇴근시간대인 08시, 18시입니다.
4. 평일의 경우는 시간대 별 유동인구가 큰 편차가 없이 일정한 편이지만, 주말은 편차가 꽤나 있는 편입니다.


***

<pre>
<code>
temp_kt_data_df = kt_pop_df.copy()
temp_kt_data_df = temp_kt_data_df[temp_kt_data_df['agrde_se_code'] >= 20]
temp_kt_data_df = temp_kt_data_df.drop(columns=['sexdstn_se_code', 'agrde_se_code', 'brtc_nm', 'signgu_nm'])
temp_kt_data_df = temp_kt_data_df.drop(columns=['tmzon_se_code'])
temp_kt_data_df = pd.concat([
    temp_kt_data_df[(temp_kt_data_df['base_ymd'].astype(str)>='20190102') <'20190401')],
    temp_kt_data_df[(temp_kt_data_df['base_ymd'].astype(str)>='20200101') <'20200401')],
], ignore_index=True)

temp_skt_data_df = skt_pop_df.copy()
temp_skt_data_df = temp_skt_data_df[temp_skt_data_df['agrde_se_code'] >= 20]
temp_skt_data_df = temp_skt_data_df.drop(columns=['agrde_se_code', 'sexdstn_se_code', 'brtc_nm', 'signgu_nm'])
temp_skt_data_df = temp_skt_data_df.drop(columns=['tmzon_se_code'])
temp_skt_data_df = pd.concat([
    temp_skt_data_df[(temp_skt_data_df['base_ymd'].astype(str)>='20190401') <='20190630')],
    temp_skt_data_df[(temp_skt_data_df['base_ymd'].astype(str)>='20200401') <='20200628')]
], ignore_index=True)

temp_merged_data_df = pd.concat([temp_kt_data_df, temp_skt_data_df], ignore_index=True)
temp_merged_data_df = temp_merged_data_df.groupby(['base_ymd'], as_index=False).sum().sort_values(by='base_ymd')
temp_merged_data_df['base_ymd'] = temp_merged_data_df['base_ymd'].apply(lambda x: datetime.strptime(str(x), '%Y%m%d'))

def process_weekday(day_dt):
    day_numb = day_dt.weekday()
    if day_numb <= 4:
        return '평일'
    elif day_numb == 5:
        return '토요일'
    elif day_numb == 6:
        return '일요일'

temp_merged_data_df['year'] = temp_merged_data_df['base_ymd'].apply(lambda x: x.year)
temp_merged_data_df['week'] = temp_merged_data_df['base_ymd'].apply(lambda x: x.isocalendar()[1])
temp_merged_data_df['weektype'] = temp_merged_data_df['base_ymd'].apply(process_weekday)
temp_merged_data_df_backup = temp_merged_data_df.copy()

temp_date_list = []
for year_numb, week_numb, week_type in temp_merged_data_df[['year', 'week', 'weektype']].values:
    if week_type == '평일':
        day_numb = 1
    elif week_type == '토요일':
        day_numb = 6
    elif week_type == '일요일':
        day_numb = 0
    date_str = '{}-{:02d}-{}'.format(year_numb, week_numb-1, day_numb) 
#     temp_date_list.append(datetime.strptime(date_str, '%Y-%W-%w').strftime('%Y%m%d'))
    temp_date_list.append(datetime.strptime(date_str, '%Y-%W-%w'))
temp_merged_data_df['base_ymd'] = temp_date_list
# temp_merged_data_df['base_ymd'] = temp_merged_data_df['base_ymd'].astype(str)

temp_merged_data_df = temp_merged_data_df.groupby(['base_ymd', 'year', 'week', 'weektype'], as_index=False).mean().sort_values(by='base_ymd')
temp_merged_data_df_2 = temp_merged_data_df[temp_merged_data_df['year'] == 2020].copy()
temp_merged_data_df_2['count_percentage'] = temp_merged_data_df['popltn_cascnt'][temp_merged_data_df['year'] == 2020].values / temp_merged_data_df['popltn_cascnt'][temp_merged_data_df['year'] == 2019].values
temp_merged_data_df_2['count_percentage'] = (temp_merged_data_df_2['count_percentage']-1)*100

plt.figure(figsize=(15,4))
sns.lineplot(x='base_ymd', y='count_percentage', hue='weektype', data=temp_merged_data_df_2, marker='o')
plt.xlabel('')
plt.gca().xaxis.set_major_locator(mdates.DayLocator(interval=7))
plt.gca().xaxis.set_major_formatter(mdates.DateFormatter('%Y%m%d'))
plt.xticks(rotation=90)
# plt.xlim(0, len(temp_x_ticks)*1.1)
plt.ylabel('증감률 (%)')
# plt.ylim(5.5*1e6, 8.5*1e6)
plt.title('2019년 대비 주 별 유동인구 증감률 (2020년 유동인구 / 2019년 유동인구)')
plt.axhline(0, color='g', alpha=0.5, linestyle='-.')
plt.legend(loc='upper right')
plt.tight_layout()
plt.show()

temp_patient_df = patient_info_df.copy()
temp_patient_df = temp_patient_df[~temp_patient_df['confirmed_date'].isna()]
temp_patient_df['age'] = temp_patient_df['age'].apply(lambda x: int(x[:-1]))
temp_patient_df = temp_patient_df[temp_patient_df['age'] >= 20]
temp_patient_sr = temp_patient_df['confirmed_date']
temp_patient_sr = temp_patient_sr.apply(lambda x: datetime.strptime(str(x), '%Y-%m-%d'))
temp_patient_sr = temp_patient_sr.value_counts().sort_index()
temp_patient_df = pd.DataFrame(temp_patient_sr).reset_index()
temp_patient_df = temp_patient_df.rename(columns={'index': 'confirmed_date', 'confirmed_date':'count'})

time_start = datetime.strptime('20200101', '%Y%m%d')
time_end = datetime.strptime('20200629', '%Y%m%d')
for day_i in range((time_end - time_start).days):
    target_datetime = time_start+timedelta(days=day_i)
    temp_patient_df = temp_patient_df.append(pd.Series({'confirmed_date':target_datetime, 'count':0}), ignore_index=True)    
temp_patient_df = temp_patient_df.groupby(['confirmed_date'], as_index=False).sum().sort_values(by='confirmed_date')
temp_patient_df = temp_patient_df[temp_patient_df['confirmed_date'] < time_end]

temp_patient_df['year'] = temp_patient_df['confirmed_date'].apply(lambda x: x.year)
temp_patient_df['week'] = temp_patient_df['confirmed_date'].apply(lambda x: x.isocalendar()[1])
temp_patient_df['weektype'] = temp_patient_df['confirmed_date'].apply(process_weekday)

plt.figure(figsize=(15,4))
sns.lineplot(x='confirmed_date', y='count', hue='weektype', data=temp_patient_df, marker='o')
plt.xlabel('')
plt.gca().xaxis.set_major_locator(mdates.DayLocator(interval=7))
plt.gca().xaxis.set_major_formatter(mdates.DateFormatter('%Y%m%d'))
plt.xticks(rotation=90)
plt.ylabel('확진자 수')
plt.xlim(datetime.strptime('20191224', '%Y%m%d'), None)
plt.title('일 별 코로나 확진자 수')
plt.axhline(0, color='g', alpha=0.5, linestyle='-.')
plt.legend(loc='upper right')
plt.tight_layout()
plt.show()


temp_merged_data_df = temp_merged_data_df_backup
temp_merged_data_df = temp_merged_data_df.groupby(['base_ymd', 'year', 'week', 'weektype'], as_index=False).mean().sort_values(by='base_ymd')
temp_merged_data_df_2 = temp_merged_data_df[temp_merged_data_df['year'] == 2020].copy()
temp_merged_data_df_2['count_percentage'] = temp_merged_data_df['popltn_cascnt'][temp_merged_data_df['year'] == 2020].values / temp_merged_data_df['popltn_cascnt'][temp_merged_data_df['year'] == 2019].values
temp_merged_data_df_2['count_percentage'] = (temp_merged_data_df_2['count_percentage']-1)*100

temp_df = pd.DataFrame({
    'pop_cnt':temp_merged_data_df_2['count_percentage'].values,
    'patient_cnt':temp_patient_df['count'].values,
})
gc_result = grangercausalitytests(temp_df, 30, verbose=False)

plt.figure(figsize=(15,5))

plt.subplot(1,2,1)
spop_f_temp_list = [gc_result[key_i][0]['ssr_ftest'][0] for key_i in sorted(gc_result.keys())]
sns.lineplot(x=np.arange(len(spop_f_temp_list)), y=spop_f_temp_list, marker='o')
plt.fill_between(np.arange(0,11), -5, 50, color='red', alpha='0.3')
plt.axvline(np.argmax(spop_f_temp_list), color='r', alpha=0.5, linestyle='--')
plt.text(5, max(spop_f_temp_list)*0.98, 'P-value < 0.05', ha='center', va='center', color='red', fontsize=16)
plt.xticks(np.arange(len(spop_f_temp_list))[:30:2], list(map(lambda x: '+{:02d}일'.format(x), np.arange(len(spop_f_temp_list))[:30:2]+1)), rotation=90)
plt.xlim(-0.5,30)
plt.ylim(0,15)
plt.xlabel('확진자 정보 전파가 유동인구의 변화로 나타나는 기간')
plt.ylabel('F-value (SSR F-Test)')
plt.tight_layout()

plt.subplot(1,2,2)
spop_p_temp_list = [gc_result[key_i][0]['ssr_ftest'][1] for key_i in sorted(gc_result.keys())]
sns.lineplot(x=np.arange(len(spop_p_temp_list)), y=spop_p_temp_list, marker='o')
plt.fill_between(np.arange(0,11), -1, 1, color='red', alpha='0.3')
plt.axvline(np.argmin(spop_p_temp_list), color='r', alpha=0.5, linestyle='--')
plt.text(5, max(spop_p_temp_list)*0.98, 'P-value < 0.05', ha='center', va='center', color='red', fontsize=16)
plt.axhline(0.05, color='g', alpha=0.3, linestyle='-.')
plt.xticks(np.arange(len(spop_p_temp_list))[:30:2], list(map(lambda x: '+{:02d}일'.format(x), np.arange(len(spop_p_temp_list))[:30:2]+1)), rotation=90)
plt.xlim(-0.5,30)
plt.xlabel('확진자 정보 전파가 유동인구의 변화로 나타나는 기간')
plt.ylim(-0.05,1)
plt.ylabel('P-value (SSR F-Test)')
plt.tight_layout()

plt.suptitle('Granger Causality를 통한 확진자 정보와 유동인구 변화의 인과관계 분석', y=1.05, fontsize=24)
plt.show()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105448392-99902d00-5cb9-11eb-81fd-072b35867e9d.png)

## 3.6. Granger Causality를 통한 확진자 정보와 유동인구 변화의 인과관계 분석

**접근법**

* 작년 대비 유동인구의 변화를 알기 위해 주간 별 라인 플롯으로 시각화하였으며, (2020년 유동인구 / 2019년 유동인구)로 계산하였습니다.
* 코로나 확진자 정보가 유동인구의 증감에 미치는 영향을 알아보기 위해서 Granger causality 분석을 실시하였습니다.
* 기준은 F-검정(SSR)으로 설정하고 얼마나 유의미한 지를 알기 위해서 P-value를 같이 보았습니다.

**결과**

1. 1월 말부터 2월 초에 유동인구가 변화가 큰 것은 각 시기 설날의 영향으로 보입니다. (2019년 2월 2~6일, 2020년 1월 24~27일) 이는 [3.7] 기차 승하차 인원 분석에서 다시 다루겠습니다
2. 신천지 사태가 있었고 사회적 거리두기 운동이 시작된 2월 말 ~ 3월 부근에서 유동인구가 급감하다가 신규 확진자 발생이 감소함에 따라 4월부터 유동인구가 점차 회복되는 모습이 보입니다.
3. Granger causality 결과에서 +1일부터 +11일까지 P-value가 0.05 이하로 유의미한 결과를 가진다는 것에 따라, 코로나 확진자 정보는 최대 11일까지 서울 시민들의 이동량 변화에 중요한 영향을 미친다라고 해석할 수 있습니다.
4. P-value 곡선이 +16일부터 급격하게 올라가는 모습을 보이는데, 이는 일반적으로 코로나 잠복기가 +15~16일 정도라는 사실과 일치하며, 국민들이 그 것을 의식하고 움직인다고 생각할 수 있습니다.
5. [2단계 1.B.a. 검증] F-value 곡선은 +01일에서 최대값을 가지며 +06일까지 단조감소하는 추이를 보이는데, 이는 코로나 확진자 발생 직후 국민들의 공포심과 경각심이 최대화되며, 이 것이 서울 유동인구에 가장 큰 영향력을 발휘할 때는 6일 이내라고 해석할 수 있습니다.


***

<pre>
<code>
train_base_path = pth.join(data_base_path, 'train')
</code>
</pre>

<pre>
<code>
train_hour_2019_df = pd.read_csv(pth.join(train_base_path,'KR_TB_SBWY_STN_HR_CON_20190101_20190531_UTF8.csv'))
train_hour_2020_df = pd.read_csv(pth.join(train_base_path,'KR_TB_SBWY_STN_HR_CON_20200101_20200531_UTF8.csv'))
merged_train_hour_df = pd.concat([
    train_hour_2019_df[(train_hour_2019_df['RUN_DT'].astype(str)>='20190102') <='20190531')],
    train_hour_2020_df[(train_hour_2020_df['RUN_DT'].astype(str)>='20200101') <='20200529')],
], ignore_index=True)
merged_train_hour_df = merged_train_hour_df.drop(columns='SBWY_STN_PRPR_NO')
merged_train_hour_df = merged_train_hour_df[merged_train_hour_df['SBWY_STN_CD_NM'] == '서울']
merged_train_hour_df = merged_train_hour_df[(merged_train_hour_df['SBWY_ABRD_PRNB'] != ' - ')]
merged_train_hour_df = merged_train_hour_df[(merged_train_hour_df['SBWY_GOFF_PRNB'] != ' - ')]
merged_train_hour_df['SBWY_ABRD_PRNB'] = merged_train_hour_df['SBWY_ABRD_PRNB'].apply(lambda x: int(x.replace(',', '')))
merged_train_hour_df['SBWY_GOFF_PRNB'] = merged_train_hour_df['SBWY_GOFF_PRNB'].apply(lambda x: int(x.replace(',', '')))
merged_train_hour_df = merged_train_hour_df.drop(columns=['SBWY_STN_CD_NM'])

train_day_2019_df = pd.read_csv(pth.join(train_base_path,'KR_TB_TR_STN_DAY_CON_20190101_20190531_UTF8.csv'))
train_day_2020_df = pd.read_csv(pth.join(train_base_path,'KR_TB_TR_STN_DAY_CON_20200101_20200531_UTF8.csv'))
merged_train_day_df = pd.concat([
    train_day_2019_df[(train_day_2019_df['RUN_DT'].astype(str)>='20190102') <='20190531')],
    train_day_2020_df[(train_day_2020_df['RUN_DT'].astype(str)>='20200101') <='20200529')],
], ignore_index=True)
merged_train_day_df = merged_train_day_df.drop(columns='STN_CD')
merged_train_day_df = merged_train_day_df[merged_train_day_df['STN_CD_NM'] == '서울']
merged_train_day_df = merged_train_day_df.rename(columns={' ABRD_PRNB ': 'ABRD_PRNB', ' GOFF_PRNB ': 'GOFF_PRNB'})
merged_train_day_df['ABRD_PRNB'] = merged_train_day_df['ABRD_PRNB'].apply(lambda x: int(x.replace(',', '')))
merged_train_day_df['GOFF_PRNB'] = merged_train_day_df['GOFF_PRNB'].apply(lambda x: int(x.replace(',', '')))
merged_train_day_df = merged_train_day_df.drop(columns=['STN_CD_NM'])
</code>
</pre>

* 주말이나 명절에 인구수가 왜 더 떨어지는 지에 대해서 '혹시 서울을 벗어나니까 체크가 되지 않는 것 아닐까?'라는 의문이 들었기에, 이를 알아보기 위하여 기차역 승하차 인원 데이터를 사용하였습니다.
* 또한 동일한 분석 태스크를 거쳤을 때도 동일한 결과가 나오는 지 보는 방식으로 검증도 같이 하였습니다.
* 동일한 조건에서 비교하기 위해서 지역은 서울 기차역으로 한정하였습니다.


***

<pre>
<code>
kr_weekday_list = ['월', '화', '수', '목', '금', '토', '일']

temp_train_day_df = merged_train_day_df.copy()
temp_train_day_df = temp_train_day_df.reset_index().drop(columns='index')
temp_train_day_df['RUN_DT'] = temp_train_day_df['RUN_DT'].apply(str)
# temp_train_day_df['RUN_DT'] = temp_train_day_df['RUN_DT'].apply(lambda x: datetime.strptime(str(x), '%Y%m%d'))

temp_check_array = np.gradient(temp_train_day_df['ABRD_PRNB'].ewm(alpha=0.5).mean())
temp_check_array /= temp_check_array.max()
check_array = np.zeros_like(temp_check_array)
for i in range(len(check_array)-1):
    check_array[i] = 1 if temp_check_array[i]>0 and temp_check_array[i+1]<0 else 0
check_index = np.where(check_array > 0)[0]
    
checked_times = temp_train_day_df['RUN_DT'][check_index]
checked_times = checked_times.apply(lambda x: datetime.strptime(str(x), '%Y%m%d'))
checked_times_str_list = ['{}({})'.format(timestamp.strftime('%y%m%d'), kr_weekday_list[timestamp.weekday()]) for timestamp in checked_times]


plt.figure(figsize=(20,4))
gs = gridspec.GridSpec(nrows=1,
                       ncols=2,
                       width_ratios=[5,2]
                      )

plt.subplot(gs[0])
sns.lineplot(x='RUN_DT', y='ABRD_PRNB', data=temp_train_day_df, label='승차')
sns.lineplot(x='RUN_DT', y='GOFF_PRNB', data=temp_train_day_df, label='하차')
plt.xlabel('')
plt.xticks(check_index, checked_times_str_list, rotation=90, fontsize=12)
plt.ylabel('탑승객(명)')
for i, dist_day in enumerate(check_index[:-1]):
    plt.axvline(check_index[i], color='r', alpha=0.5, linestyle='--')
plt.legend(loc='upper right', fontsize=18)
plt.title('일 별 유동인구 [19년 1월 ~ 19년 5월, 20년 1월 ~ 20년 5월]')

temp_train_day_df = merged_train_day_df.copy()
temp_train_day_df = temp_train_day_df.reset_index().drop(columns='index')
temp_train_day_df['RUN_DT'] = temp_train_day_df['RUN_DT'].apply(str)

plt.subplot(gs[1])
autocorr_result_list = []
for shift_i in range(2, 13):
    autocorr_result_list.append(temp_train_day_df['ABRD_PRNB'].autocorr(shift_i))
autocorr_result = np.array(autocorr_result_list) 
sns.lineplot(x=np.arange(len(autocorr_result)), y=autocorr_result, marker='o', label='승차')
autocorr_result_list = []
for shift_i in range(2, 13):
    autocorr_result_list.append(temp_train_day_df['GOFF_PRNB'].autocorr(shift_i))
autocorr_result = np.array(autocorr_result_list) 
sns.lineplot(x=np.arange(len(autocorr_result)), y=autocorr_result, marker='o', label='하차')
plt.axvline(5, color='r', alpha=0.75, linestyle='--')
plt.xticks(np.arange(len(autocorr_result)), list(map(lambda x: '+{:02d}일'.format(x), np.arange(len(autocorr_result))+2)), rotation=90)
plt.xlabel('Shifting 간격')
plt.ylabel('Correlation Coefficient')
plt.title('일 별 탑승객 Auto Correlation')

plt.suptitle('일, 요일, 시간대 별 기차 탑승객 추이', y=1.1, fontsize=32)
plt.show()


kr_weekday_list = ['월', '화', '수', '목', '금', '토', '일']

temp_train_hour_df = merged_train_hour_df.copy()
temp_train_hour_df['weekday'] = temp_train_hour_df['RUN_DT'].apply(lambda x: datetime.strptime(str(x), '%Y%m%d').weekday())

plt.figure(figsize=(18,4))
gs = gridspec.GridSpec(nrows=1,
                       ncols=3,
                       width_ratios=[1,2,2]
                      )

plt.subplot(gs[0])
sns.lineplot(x='weekday', y='SBWY_ABRD_PRNB', data=temp_train_hour_df, marker='o', label='탑승')
sns.lineplot(x='weekday', y='SBWY_GOFF_PRNB', data=temp_train_hour_df, marker='o', label='하차')
plt.xlabel('')
plt.xticks(temp_train_hour_df['weekday'], [kr_weekday_list[each_weekday] for each_weekday in temp_train_hour_df['weekday']])
plt.ylabel('평균 승차객 수')
plt.title('요일별 승차객 추이')
plt.tight_layout()


def process_weekday(day_str):
    day_numb = datetime.strptime(str(day_str), '%Y%m%d').weekday()
    if day_numb <= 3:
        return '평일'
    elif day_numb == 4:
        return '금요일'
    elif day_numb == 5:
        return '토요일'
    elif day_numb == 6:
        return '일요일'

temp_train_hour_df = merged_train_hour_df.copy()
temp_train_hour_df['weekday'] = temp_train_hour_df['RUN_DT'].apply(process_weekday)

plt.subplot(gs[1])
sns.lineplot(x='TMWD_DV', y='SBWY_ABRD_PRNB', hue='weekday', data=temp_train_hour_df, marker='o')
plt.xlabel('')
plt.xticks(rotation=90, fontsize=12)
plt.xlim(-1, 26)
plt.ylabel('평균 승객수')
plt.title('시간대 별 승차객 추이')
plt.legend(loc='upper right', fontsize=14)
plt.tight_layout()

plt.subplot(gs[2])
sns.lineplot(x='TMWD_DV', y='SBWY_GOFF_PRNB', hue='weekday', data=temp_train_hour_df, marker='o')
plt.xlabel('')
plt.xticks(rotation=90, fontsize=12)
plt.xlim(-1, 26)
plt.ylabel('평균 승객수')
plt.title('시간대 별 하차객 추이')
plt.legend(loc='upper right', fontsize=14)
plt.tight_layout()
plt.show()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105448556-de1bc880-5cb9-11eb-9ad2-88789fb83053.png)

## 3.7. 기간 별 기차 탑승객 분석 및 3.5~3.6 결과의 검증

**접근법**

* 탑승객의 기간, 요일 별 추이를 시각화하였습니다.
* 유동인구가 일정 간격으로 상승하는 간격을 자세히 보기 위해서, 노이즈 제거를 위해 Exponentially Weighted Moving Average(EWMA)를 적용하고, 2차미분 한 곳이 0보다 작은 곳(볼록점)을 각 포인트로 잡아서 계산하였습니다.
* 일정으로 반복되는 정확한 주기를 알기 위해서 Auto correlation을 계산하였습니다.
* 요일 별 평균 유동인구수를 시각화하고, 유의미한 차이를 보이는 '월~목'과 '금~일'을 나눠서 시각화하였습니다.

**결과**

1. [3.5.1. 검증] 기차승차객은 매 주 금, 토요일마다 평일 대비 급격하게 증가하였고, 이는 마찬가지로 정확히 7일마다 반복되는 것을 확인하였습니다.
[3.5.] 유동인구 데이터와 비교하면 이는 지방에 거주하지만 서울로 출퇴근하는 인구가 상당히 많다고 해석할 수 있습니다.
현재 서울 사랑제일교회 코로나 집단감염 사태의 전국 확산을 막기 위해서 신속한 대처가 필요한 부분으로 보입니다.
2. [3.6.1. 검증] 예상했던 대로 줄었던 유동인구는 기차를 타고 지방으로 내려간 것으로 보이며 시기도 2019년 2월 2~6일, 2020년 1월 24~27일로 정확히 일치합니다.
명절에는 기차 이용객이 '지방에 거주하지만 서울로 출퇴근하는 인원 + 명절을 맞아 기차타고 귀향하는 인원'이므로 더 많아진다는 것을 알 수 있습니다.
3. 평일 승차객은 08시와 18시에 급증하는데, 이는 유동인구 데이터의 출퇴근시간과 정확히 일치하며, 금요일의 경우엔 평일엔 서울에서 거주하다가 주말에만 귀향하는 출퇴근 인구가 더해져서 18시 승차객이 더 많아지는 것을 볼 수 있습니다.
또한 주말 승차객은 금요일에 귀향하지 않았던 인구가 토요일 아침 9시경 귀향하는 것과, 반대로 지방에서 근무하시는 분들이 일요일 19시에 지방으로 가기 위한 기차를 타는 것을 알 수 있습니다.
4. 하차객은 역시나 출근 때문에 평일 08시에 급증하지만, 퇴근시간인 평일 18시 대비 금요일 19시에 증가하는 폭이 상당히 높은 편입니다.
이는 서울이 고향이지만 지방에서 일하는 인구는 평일에는 지방에 거주하다가 금요일 19시 경 혹은 토요일 11시나 15시 경에 상경하는 경향이 많다는 것을 의미합니다.
또한 금요일 저녁~토요일 아침에 지방으로 귀향했던 인원들은 일요일 12시, 15~19시에 상경하는 경향을 보인다는 것을 알 수 있습니다.
5. '서울->지방' 케이스는 서울에서 코로나가 지방으로 확산되는 것과 관련이 있고, '지방->서울'케이스는 지방에서 코로나가 서울로 확산되는 것과 관련이 깊습니다.
위 내용을 정리하면, 현재 서울 코로나 집단감염 사태 전국 확산를 막기 위해서는 평일 08시, 평일18시(특히 금요일)을 1순위로, 토요일 9시와 일요일 19시를 2순위로 놓고 해당 시간대의 지방행 기차 승차객들을 더 신경써서 단속해야 한다는 것을 알 수 있습니다..
6. 반대로 대구 신천지 코로나 사태와 같은 지방 집단감염이 다시 일어났을 때, 서울로 확산되는 것을 막기 위해서는 평일 08시, 금요일19시, 토요일 11시, 토요일 15시, 일요일 15~19시를 1순위로, 평일 18시, 일요일 12시를 2순위로 놓고 해당 시간대의 기차 하차객들을 집중적으로 단속해야 한다는 것을 알 수 있습니다.


***

<pre>
<code>
temp_train_day_df = merged_train_day_df.copy()
temp_train_day_df['RUN_DT'] = temp_train_day_df['RUN_DT'].apply(lambda x: datetime.strptime(str(x), '%Y%m%d'))

def process_weekday(day_dt):
    day_numb = day_dt.weekday()
    if day_numb <= 3:
        return '평일'
    elif day_numb == 4:
        return '금요일'
    elif day_numb == 5:
        return '토요일'
    elif day_numb == 6:
        return '일요일'

temp_train_day_df['year'] = temp_train_day_df['RUN_DT'].apply(lambda x: x.year)
temp_train_day_df['week'] = temp_train_day_df['RUN_DT'].apply(lambda x: x.isocalendar()[1])
temp_train_day_df['weektype'] = temp_train_day_df['RUN_DT'].apply(process_weekday)
temp_train_day_df_backup = temp_train_day_df.copy()

temp_date_list = []
for year_numb, week_numb, week_type in temp_train_day_df[['year', 'week', 'weektype']].values:
    if week_type == '평일':
        day_numb = 1
    elif week_type == '금요일':
        day_numb = 5
    elif week_type == '토요일':
        day_numb = 6
    elif week_type == '일요일':
        day_numb = 0
    date_str = '{}-{:02d}-{}'.format(year_numb, week_numb-1, day_numb) 
#     temp_date_list.append(datetime.strptime(date_str, '%Y-%W-%w').strftime('%Y%m%d'))
    temp_date_list.append(datetime.strptime(date_str, '%Y-%W-%w'))
temp_train_day_df['RUN_DT'] = temp_date_list
# temp_train_day_df['base_ymd'] = temp_train_day_df['base_ymd'].astype(str)

temp_train_day_df = temp_train_day_df.groupby(['RUN_DT', 'year', 'week', 'weektype'], as_index=False).mean().sort_values(by='RUN_DT')
temp_train_day_df_2 = temp_train_day_df[temp_train_day_df['year'] == 2020].copy()
temp_train_day_df_2['ABRD_PRNB_count_percentage'] = temp_train_day_df['ABRD_PRNB'][temp_train_day_df['year'] == 2020].values / temp_train_day_df['GOFF_PRNB'][temp_train_day_df['year'] == 2019].values
temp_train_day_df_2['GOFF_PRNB_count_percentage'] = temp_train_day_df['GOFF_PRNB'][temp_train_day_df['year'] == 2020].values / temp_train_day_df['GOFF_PRNB'][temp_train_day_df['year'] == 2019].values
temp_train_day_df_2['ABRD_PRNB_count_percentage'] = (temp_train_day_df_2['ABRD_PRNB_count_percentage']-1)*100
temp_train_day_df_2['GOFF_PRNB_count_percentage'] = (temp_train_day_df_2['GOFF_PRNB_count_percentage']-1)*100


plt.figure(figsize=(18,4))

plt.subplot(1,2,1)
sns.lineplot(x='RUN_DT', y='ABRD_PRNB_count_percentage', hue='weektype', data=temp_train_day_df_2, marker='o')
plt.xlabel('')
plt.gca().xaxis.set_major_locator(mdates.DayLocator(interval=7))
plt.gca().xaxis.set_major_formatter(mdates.DateFormatter('%Y%m%d'))
plt.xticks(rotation=90)
# plt.xlim(0, len(temp_x_ticks)*1.1)
plt.ylabel('증감률 (%)')
# plt.ylim(5.5*1e6, 8.5*1e6)
plt.title('2019년 대비 주 별 승차객 증감률 (2020년 유동인구 / 2019년 유동인구)')
plt.axhline(0, color='g', alpha=0.5, linestyle='-.')
plt.legend(loc='upper right')
plt.tight_layout()

plt.subplot(1,2,2)
sns.lineplot(x='RUN_DT', y='GOFF_PRNB_count_percentage', hue='weektype', data=temp_train_day_df_2, marker='o')
plt.xlabel('')
plt.gca().xaxis.set_major_locator(mdates.DayLocator(interval=7))
plt.gca().xaxis.set_major_formatter(mdates.DateFormatter('%Y%m%d'))
plt.xticks(rotation=90)
# plt.xlim(0, len(temp_x_ticks)*1.1)
plt.ylabel('증감률 (%)')
# plt.ylim(5.5*1e6, 8.5*1e6)
plt.title('2019년 대비 주 별 하차객 증감률 (2020년 유동인구 / 2019년 유동인구)')
plt.axhline(0, color='g', alpha=0.5, linestyle='-.')
plt.legend(loc='upper right')
plt.tight_layout()

plt.show()

temp_train_day_df = temp_train_day_df_backup.copy()
temp_train_day_df['RUN_DT'] = temp_train_day_df['RUN_DT'].apply(lambda x: x.strftime('%Y%m%d'))
temp_patient_df = patient_info_df.copy()
temp_patient_df = temp_patient_df[~temp_patient_df['confirmed_date'].isna()]
temp_patient_df['confirmed_date'] = temp_patient_df['confirmed_date'].apply(lambda x: x.replace('-', ''))
time_start = temp_train_day_df['RUN_DT'].min()
time_end = temp_train_day_df['RUN_DT'].max()
temp_patient_df = temp_patient_df[(temp_patient_df['confirmed_date'] >= time_start) <= time_end)]
temp_patient_df['age'] = temp_patient_df['age'].apply(lambda x: int(x[:-1]))
temp_patient_sr = temp_patient_df['confirmed_date']
temp_patient_sr = temp_patient_sr.apply(lambda x: datetime.strptime(str(x), '%Y%m%d'))
temp_patient_sr = temp_patient_sr.value_counts().sort_index()
temp_patient_df = pd.DataFrame(temp_patient_sr).reset_index()
temp_patient_df = temp_patient_df.rename(columns={'index': 'confirmed_date', 'confirmed_date':'count'})

time_start = temp_patient_df['confirmed_date'].min()
time_end = datetime.strptime(str(temp_train_day_df['RUN_DT'].max()), '%Y%m%d') + timedelta(days=1)
for day_i in range((time_end - time_start).days):
    target_datetime = time_start+timedelta(days=day_i)
    temp_patient_df = temp_patient_df.append(pd.Series({'confirmed_date':target_datetime, 'count':0}), ignore_index=True)    
temp_patient_df = temp_patient_df.groupby(['confirmed_date'], as_index=False).sum().sort_values(by='confirmed_date')
temp_patient_df = temp_patient_df[temp_patient_df['confirmed_date'] < time_end]

temp_patient_df['year'] = temp_patient_df['confirmed_date'].apply(lambda x: x.year)
temp_patient_df['week'] = temp_patient_df['confirmed_date'].apply(lambda x: x.isocalendar()[1])
temp_patient_df['weektype'] = temp_patient_df['confirmed_date'].apply(process_weekday)

plt.figure(figsize=(15,4))
sns.lineplot(x='confirmed_date', y='count', hue='weektype', data=temp_patient_df, marker='o')
plt.xlabel('')
plt.gca().xaxis.set_major_locator(mdates.DayLocator(interval=7))
plt.gca().xaxis.set_major_formatter(mdates.DateFormatter('%Y%m%d'))
plt.xticks(rotation=90)
plt.ylabel('확진자 수')
plt.xlim(datetime.strptime('20191224', '%Y%m%d'), None)
plt.title('일 별 코로나 확진자 수')
plt.axhline(0, color='g', alpha=0.5, linestyle='-.')
plt.legend(loc='upper right')
plt.tight_layout()
plt.show()

temp_train_day_df = temp_train_day_df_backup
temp_train_day_df = temp_train_day_df.groupby(['RUN_DT', 'year', 'week', 'weektype'], as_index=False).mean().sort_values(by='RUN_DT')
temp_train_day_df_2 = temp_train_day_df[temp_train_day_df['year'] == 2020].copy()
temp_train_day_df_2['ABRD_PRNB_count_percentage'] = temp_train_day_df['ABRD_PRNB'][temp_train_day_df['year'] == 2020].values / temp_train_day_df['GOFF_PRNB'][temp_train_day_df['year'] == 2019].values
temp_train_day_df_2['GOFF_PRNB_count_percentage'] = temp_train_day_df['GOFF_PRNB'][temp_train_day_df['year'] == 2020].values / temp_train_day_df['GOFF_PRNB'][temp_train_day_df['year'] == 2019].values
temp_train_day_df_2['ABRD_PRNB_count_percentage'] = (temp_train_day_df_2['ABRD_PRNB_count_percentage']-1)*100
temp_train_day_df_2['GOFF_PRNB_count_percentage'] = (temp_train_day_df_2['GOFF_PRNB_count_percentage']-1)*100
temp_train_day_df_2 = temp_train_day_df_2[temp_train_day_df_2['RUN_DT'] >= temp_patient_df['confirmed_date'].min()]

temp_df = pd.DataFrame({
    'prnb_cnt': temp_train_day_df_2['ABRD_PRNB_count_percentage'].ewm(alpha=0.1).mean().values,
    'patient_cnt': temp_patient_df['count'].values,
})
gc_result = grangercausalitytests(temp_df, 30, verbose=False)

plt.figure(figsize=(15,4))

plt.subplot(1,2,1)
temp_abrd_f_list = [gc_result[key_i][0]['ssr_ftest'][0] for key_i in sorted(gc_result.keys())]
sns.lineplot(x=np.arange(len(temp_abrd_f_list)), y=temp_abrd_f_list, marker='o')
plt.fill_between(np.arange(0,6), -5, 50, color='red', alpha='0.3')
plt.axvline(np.argmax(temp_abrd_f_list), color='r', alpha=0.5, linestyle='--')
plt.text(9, max(temp_abrd_f_list)*0.98, 'P-value < 0.05', ha='center', va='center', color='red', fontsize=16)
plt.xticks(np.arange(len(temp_abrd_f_list))[:25:2], list(map(lambda x: '+{:02d}일'.format(x), np.arange(len(temp_abrd_f_list))[:25:2]+1)), rotation=90)
plt.xlim(-0.5,25)
plt.ylim(0,25)
plt.xlabel('확진자 정보 전파가 승차객 증감의 변화로 나타나는 기간')
plt.ylabel('F-value (SSR F-Test)')
plt.tight_layout()

plt.subplot(1,2,2)
temp_abrd_p_list = [gc_result[key_i][0]['ssr_ftest'][1] for key_i in sorted(gc_result.keys())]
sns.lineplot(x=np.arange(len(temp_abrd_p_list)), y=temp_abrd_p_list, marker='o')
plt.fill_between(np.arange(0,6), -1, 1, color='red', alpha='0.3')
plt.axvline(np.argmin(temp_abrd_p_list), color='r', alpha=0.5, linestyle='--')
plt.text(9, max(temp_abrd_p_list)*0.9, 'P-value < 0.05', ha='center', va='center', color='red', fontsize=16)
plt.axhline(0.05, color='g', alpha=0.3, linestyle='-.')
plt.xticks(np.arange(len(temp_abrd_p_list))[:25:2], list(map(lambda x: '+{:02d}일'.format(x), np.arange(len(temp_abrd_p_list))[:25:2]+1)), rotation=90)
plt.xlim(-0.5,25)
plt.xlabel('확진자 정보 전파가 승차객 증감의 변화로 나타나는 기간')
plt.ylim(-0.05,1)
plt.ylabel('P-value (SSR F-Test)')
plt.tight_layout()

plt.suptitle('Granger Causality를 통한 확진자 정보와 탑승객 변화의 인과관계 분석', y=1.05, fontsize=24)
plt.show()


temp_df = pd.DataFrame({
    'prnb_cnt': temp_train_day_df_2['GOFF_PRNB_count_percentage'].ewm(alpha=0.1).mean().values,
    'patient_cnt': temp_patient_df['count'].values,
})
gc_result = grangercausalitytests(temp_df, 30, verbose=False)

plt.figure(figsize=(15,4))

plt.subplot(1,2,1)
temp_goff_f_list = [gc_result[key_i][0]['ssr_ftest'][0] for key_i in sorted(gc_result.keys())]
sns.lineplot(x=np.arange(len(temp_goff_f_list)), y=temp_goff_f_list, marker='o')
plt.fill_between(np.arange(0,5), -5, 50, color='red', alpha='0.3')
plt.axvline(np.argmax(temp_goff_f_list), color='r', alpha=0.5, linestyle='--')
plt.text(9, max(temp_goff_f_list)*0.98, 'P-value < 0.05', ha='center', va='center', color='red', fontsize=16)
plt.xticks(np.arange(len(temp_goff_f_list))[:25:2], list(map(lambda x: '+{:02d}일'.format(x), np.arange(len(temp_goff_f_list))[:25:2]+1)), rotation=90)
plt.xlim(-0.5,25)
plt.ylim(0,30)
plt.xlabel('확진자 정보 전파가 하차객 증감의 변화로 나타나는 기간')
plt.ylabel('F-value (SSR F-Test)')
plt.tight_layout()

plt.subplot(1,2,2)
temp_goff_p_list = [gc_result[key_i][0]['ssr_ftest'][1] for key_i in sorted(gc_result.keys())]
sns.lineplot(x=np.arange(len(temp_goff_p_list)), y=temp_goff_p_list, marker='o')
plt.fill_between(np.arange(0,5), -1, 1, color='red', alpha='0.3')
plt.axvline(np.argmin(temp_goff_p_list), color='r', alpha=0.5, linestyle='--')
plt.text(9, max(temp_goff_p_list)*0.9, 'P-value < 0.05', ha='center', va='center', color='red', fontsize=16)
plt.axhline(0.05, color='g', alpha=0.3, linestyle='-.')
plt.xticks(np.arange(len(temp_goff_p_list))[:25:2], list(map(lambda x: '+{:02d}일'.format(x), np.arange(len(temp_goff_p_list))[:25:2]+1)), rotation=90)
plt.xlim(-0.5,25)
plt.xlabel('확진자 정보 전파가 하차객 증감의 변화로 나타나는 기간')
plt.ylim(-0.05,1)
plt.ylabel('P-value (SSR F-Test)')
plt.tight_layout()

plt.suptitle('Granger Causality를 통한 확진자 정보와 하차객 변화의 인과관계 분석', y=1.05, fontsize=24)
plt.show()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105448780-49659a80-5cba-11eb-804c-4173acd2d4a6.png)

## 3.8. Granger Causality를 통한 확진자 정보와 기차 탑승객 변화의 인과관계 분석 및 
## 3.6 검증

**접근법**

* 작년 대비 유동인구의 변화를 알기 위해 주간 별 라인 플롯으로 시각화하였으며, (2020년 유동인구 / 2019년 유동인구)로 계산하였습니다.
* 코로나 확진자 정보가 유동인구의 증감에 미치는 영향을 알아보기 위해서 Granger causality 분석을 실시하였습니다.
* 기준은 F-검정(SSR)으로 설정하고 얼마나 유의미한 지를 알기 위해서 P-value를 같이 보았습니다.


**결과**

1. [3.6.2. 검증] 전체적인 승객의 수는 2~3월 코로나 관련 사건 이후로 크게 급감하였는데, 재택근무로 전환된 인원은 아예 서울에 오지 않거나 지방으로 내려가지 않기 때문으로 볼 수 있습니다.
줄었던 승객 수는 시간이 지남에 따라 천천히 회복되는 추세인데, 지방 통행객에 비해 서울 유동인구는 매우 빠르게 회복되었고 얼마 지나지 않아 이태원 클럽 집단감염 사태가 일어난 것을보아 서울 시민들은 경각심을 조금 더 가져야 한다는 것을 알 수 있습니다.

2. Granger causality 결과에서 +1일부터 +5~+6일까지 P-value가 0.05 이하로 유의미한 결과를 가진다는 것에 따라, 코로나 확진자 정보는 최대 5일까지 서울 기차역 탑승객의 변화에 중요한 영향을 미친다라고 해석할 수 있습니다.

3. [3.6.5. 검증] 3.6.과 마찬가지로 코로나 확진자 발생 직후 국민들의 공포심과 경각심이 최대화되며, F-value를 보았을 때 큰 영향을 발휘하는 것은 2~3일 정도로 서울시 유동인구 데이터의 결과에 비해 아주 짧은 것을 확인할 수 있습니다.
이는 양 데이터의 유동인구수 증감률을 고려했을 때, 지방거주하는 출퇴근 인원에 대한 빠른 대처로 인한 긍정적인 효과로 보입니다.

4. [3.6.4. 검증] P-value 곡선이 +09일부터 급격하게 올라가다가 +15일째에 안정화가 되었는데 기차 탑승객 데이터에서의 Granger causality 결과가 서울 유동인구의 결과에 비해 전체적으로 절반정도 빠른 양상을 보인다는 점을 보면 이는 3.6.4.의 해석과 어느 정도 일치하는 것으로 보입니다.

5. [3.6. 검증] 동일한 접근법으로 상당히 비슷한 결과를 얻었으니 3.6.의 접근법은 유효한 것으로 보입니다.

***

<pre>
<code>
card_base_path = pth.join(data_base_path, 'card')
</code>
</pre>

<pre>
<code>
card_area_df = pd.read_csv(pth.join(card_base_path, 'DD_AREA.dat'), sep='|', header=None, )
columns = [
    '지역 구분', '시도 코드', '시군구 코드', '이용 지역 코드', 
    '시도 명', '시군구 명', '읍면동 명', 
]
card_area_df.columns = columns
# card_area_df = card_area_df[card_area_df['이용 지역 코드'] != 1100000000]

card_usertype_df = pd.read_csv(pth.join(card_base_path, 'DW_USER_TYPE.dat'), sep='|', header=None, )
columns = ['code', 'name']
card_usertype_df.columns = columns
card_area_df['지명'] = card_area_df['시도 명'] + ' ' + card_area_df['시군구 명']
card_area_dict = dict(card_area_df[['시군구 코드', '지명']].values)

df_chuck_list = []
for card_pubtrf_df in pd.read_csv(pth.join(card_base_path, 'DM_PUBTRF_USESTF_T.dat'), chunksize=10000000, sep='|', header=None, low_memory=False, ):
    columns = [
        '년도', '년월', '운행 일자', '요일 구분', 
        '이용자 유형 코드', '정산사 ID', '정산 지역 코드', 
        '교통수단 구분 코드', '노선 ID', '정류장 ID', 
        '시도 코드', '시군구 코드', '이용 지역 코드', '이용 인원',
    ] 
    card_pubtrf_df.columns = columns

    card_pubtrf_df = card_pubtrf_df[(card_pubtrf_df['시도 코드'] == 11)]
    card_pubtrf_df = card_pubtrf_df[
        ((card_pubtrf_df['운행 일자']>=20190102) <=20190531)) |
        ((card_pubtrf_df['운행 일자']>=20200101) <=20200529))
    ]
    card_pubtrf_df = card_pubtrf_df.drop(columns=['정산사 ID', '정산 지역 코드', '노선 ID', '정류장 ID', '교통수단 구분 코드','년도', '년월', '요일 구분', '시도 코드'])
    card_pubtrf_df = card_pubtrf_df.groupby(['운행 일자', '이용자 유형 코드', '시군구 코드', '이용 지역 코드'], as_index=False).sum()
    card_pubtrf_df = card_pubtrf_df[(card_pubtrf_df['이용 지역 코드'] != 1100000000) & (card_pubtrf_df['이용 지역 코드'] != 9999999999)]    

    if len(card_pubtrf_df) == 0:
        continue
    df_chuck_list.append(card_pubtrf_df)
card_pubtrf_df = pd.concat(df_chuck_list, ignore_index=True)

card_trcard_df = pd.read_csv(pth.join(card_base_path, 'DM_OD_TRCRD_T.dat'), sep='|', header=None, low_memory=False, )
columns = [
    '년도', '년월', '운행 일자', '요일 구분', '출발 시도 코드', 
    '출발 시군구 코드', '출발 지역 코드', '도착 시도 코드', 
    '도착 시군구 코드', '도착 지역 코드', '통행 인원', 
]
card_trcard_df.columns = columns

card_trcard_df = card_trcard_df[(card_trcard_df['출발 시도 코드'] == 11) | (card_trcard_df['도착 시도 코드'] == 11)]
card_trcard_df = pd.concat([
    card_trcard_df[(card_trcard_df['운행 일자']>=20190102) <=20190531)],
    card_trcard_df[(card_trcard_df['운행 일자']>=20200101) <=20200529)],
], ignore_index=True)
</code>
</pre>

card_area_df = pd.read_csv(pth.join(card_base_path, 'DD_AREA.dat'), sep='|', header=None, )
columns = [
    '지역 구분', '시도 코드', '시군구 코드', '이용 지역 코드', 
    '시도 명', '시군구 명', '읍면동 명', 
]
card_area_df.columns = columns
# card_area_df = card_area_df[card_area_df['이용 지역 코드'] != 1100000000]

card_usertype_df = pd.read_csv(pth.join(card_base_path, 'DW_USER_TYPE.dat'), sep='|', header=None, )
columns = ['code', 'name']
card_usertype_df.columns = columns
card_area_df['지명'] = card_area_df['시도 명'] + ' ' + card_area_df['시군구 명']
card_area_dict = dict(card_area_df[['시군구 코드', '지명']].values)

df_chuck_list = []
for card_pubtrf_df in pd.read_csv(pth.join(card_base_path, 'DM_PUBTRF_USESTF_T.dat'), chunksize=10000000, sep='|', header=None, low_memory=False, ):
    columns = [
        '년도', '년월', '운행 일자', '요일 구분', 
        '이용자 유형 코드', '정산사 ID', '정산 지역 코드', 
        '교통수단 구분 코드', '노선 ID', '정류장 ID', 
        '시도 코드', '시군구 코드', '이용 지역 코드', '이용 인원',
    ] 
    card_pubtrf_df.columns = columns

    card_pubtrf_df = card_pubtrf_df[(card_pubtrf_df['시도 코드'] == 11)]
    card_pubtrf_df = card_pubtrf_df[
        ((card_pubtrf_df['운행 일자']>=20190102) <=20190531)) |
        ((card_pubtrf_df['운행 일자']>=20200101) <=20200529))
    ]
    card_pubtrf_df = card_pubtrf_df.drop(columns=['정산사 ID', '정산 지역 코드', '노선 ID', '정류장 ID', '교통수단 구분 코드','년도', '년월', '요일 구분', '시도 코드'])
    card_pubtrf_df = card_pubtrf_df.groupby(['운행 일자', '이용자 유형 코드', '시군구 코드', '이용 지역 코드'], as_index=False).sum()
    card_pubtrf_df = card_pubtrf_df[(card_pubtrf_df['이용 지역 코드'] != 1100000000) & (card_pubtrf_df['이용 지역 코드'] != 9999999999)]    

    if len(card_pubtrf_df) == 0:
        continue
    df_chuck_list.append(card_pubtrf_df)
card_pubtrf_df = pd.concat(df_chuck_list, ignore_index=True)

card_trcard_df = pd.read_csv(pth.join(card_base_path, 'DM_OD_TRCRD_T.dat'), sep='|', header=None, low_memory=False, )
columns = [
    '년도', '년월', '운행 일자', '요일 구분', '출발 시도 코드', 
    '출발 시군구 코드', '출발 지역 코드', '도착 시도 코드', 
    '도착 시군구 코드', '도착 지역 코드', '통행 인원', 
]
card_trcard_df.columns = columns

card_trcard_df = card_trcard_df[(card_trcard_df['출발 시도 코드'] == 11) | (card_trcard_df['도착 시도 코드'] == 11)]
card_trcard_df = pd.concat([
    card_trcard_df[(card_trcard_df['운행 일자']>=20190102) <=20190531)],
    card_trcard_df[(card_trcard_df['운행 일자']>=20200101) <=20200529)],
], ignore_index=True)
</code>
</pre>


<pre>
<code>

!wget https://github.com/vuski/admdongkor/raw/master/ver20200401/HangJeongDong_ver20200401.geojson
os.environ['MAPBOX_API_KEY'] = "YOUR_KEY"

</code>
</pre>

<pre>
<code>
geo_data = 'HangJeongDong_ver20200401.geojson'
temp_geo_df = gpd.read_file(geo_data) 
</code>
</pre>

<pre>
<code>
def multipolygon_to_coordinates(x):
    if x.type == 'Polygon':
        lon, lat = x.exterior.xy
        return [[x, y] for x, y in zip(lon, lat)]
    else:
        result_list = []
        for each_x in x:
            lon, lat = each_x.exterior.xy
            for x_, y_ in zip(lon, lat):
                result_list.append([x_, y_])
        return result_list
</code>
</pre>

<pre>
<code>
temp_pubtrf_df = card_pubtrf_df[['시군구 코드', '이용 인원']].copy()
temp_pubtrf_df['시군구명'] = temp_pubtrf_df['시군구 코드'].apply(lambda x: card_area_dict[x])
temp_pubtrf_df = temp_pubtrf_df.groupby(['시군구명']).sum()
del temp_pubtrf_df['시군구 코드']
temp_pubtrf_df = temp_pubtrf_df.reset_index()

pub_trf_dict = dict(temp_pubtrf_df.values)

temp_gu_geo_df = temp_geo_df.copy()
del temp_gu_geo_df['adm_cd2']
temp_gu_geo_df['adm_nm'] = temp_gu_geo_df['adm_nm'].apply(lambda x: ' '.join(x.split(' ')[:2]))
temp_gu_geo_df['adm_cd'] = temp_gu_geo_df['adm_cd'].apply(lambda x: x[:5])
# temp_gu_geo_df['lng'] = temp_gu_geo_df['geometry'].apply(lambda x: x.centroid.x)
# temp_gu_geo_df['lat'] = temp_gu_geo_df['geometry'].apply(lambda x: x.centroid.y)
# del df['geometry']
temp_gu_geo_df = temp_gu_geo_df.dissolve(by=['adm_nm', 'adm_cd'], aggfunc='first')

temp_gu_geo_df['coordinates'] = temp_gu_geo_df['geometry'].apply(multipolygon_to_coordinates)
del temp_gu_geo_df['geometry']
del temp_gu_geo_df['OBJECTID']

temp_gu_geo_df = pd.DataFrame(temp_gu_geo_df)
temp_gu_geo_df = temp_gu_geo_df.reset_index()

temp_gu_geo_df['pop_count'] = temp_gu_geo_df['adm_nm'].apply(lambda x: pub_trf_dict.get(x, 0))
temp_gu_geo_df = temp_gu_geo_df[temp_gu_geo_df['adm_cd'] < '20000']
temp_gu_geo_df['Minmax'] = temp_gu_geo_df['pop_count']/temp_gu_geo_df['pop_count'].max()
temp_gu_geo_df.columns = ['지역명', '지역코드', '좌표', '대중교통_이용수', 'Minmax']


plt.figure(figsize=(12,4))
temp_gu_geo_df_2 = temp_gu_geo_df.sort_values(by='대중교통_이용수', ascending=False)
sns.barplot(x='지역명', y='대중교통_이용수', data=temp_gu_geo_df_2)
plt.xticks(np.arange(len(temp_gu_geo_df_2)), temp_gu_geo_df_2['지역명'].apply(lambda x: x.split(' ')[1]),rotation=90)
plt.xlabel('')
plt.title('교통카드 사용량에 따른 지역별 대중교통 유동인구 수', fontsize=28, y=1.1)
plt.show()


color_list = []
for each_val in temp_gu_geo_df['Minmax'].values:
    color_list.append([random.randint(25,100), int(each_val*255), random.randint(25,100)])
temp_gu_geo_df['color'] = color_list

layer = pdk.Layer(
    'PolygonLayer', # 사용할 Layer 타입
    temp_gu_geo_df, # 시각화에 쓰일 데이터프레임
    get_polygon='좌표', # geometry 정보를 담고있는 컬럼 이름
    get_fill_color='color', # 각 데이터 별 rgb 또는 rgba 값 (0~255)
    pickable=True, # 지도와 interactive 한 동작 on
    auto_highlight=True, # 마우스 오버(hover) 시 박스 출력
    extruded=True,
#     get_elevation="대중교통_이용수",
#     elevation_scale=0.00005,
    get_elevation="Minmax",
    elevation_scale=10000,
    opacity=0.7,
)

center = [126.986, 37.565]
view_state = pdk.ViewState(
    longitude=center[0],
    latitude=center[1],
    zoom=9,
    bearing=15,
    pitch=45,
    map_style=pdk.map_styles.LIGHT,
)

r = pdk.Deck(layers=[layer], initial_view_state=view_state)
r.to_html(
    filename='3_9_plot.html',
    iframe_width='100%',
    iframe_height=350,
    notebook_display=False
)

img = display.Image(url='https://github.com/BbChip0103/dacon_kooro_news_crawler/blob/master/image/pydeck_3_9_1.jpg?raw=true', width=550, height=250) 
display.display(img)

</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105449718-44a1e600-5cbc-11eb-99fb-a9518b51ea43.png)

<pre>
<code>
display.display(IFrame(src='http://bspl.korea.ac.kr/Board/Members_Only/Lab_Meeting/LWW/3_9_plot.html', width='95%', height=300))
</code>
</pre>


## 3.9. 교통카드 사용량에 따른 서울 지역 별 대중교통 유동인구 수 시각화

**접근법**

* 각 지역 별로 어떤 지역의 대중교통이 붐비는 지에 대해서 시각화를 해보았습니다.
* pydeck이 표시가 안되는 문제가 있어서 아쉽지만 이미지로 대체하였습니다

**결과**

1. 가장 붐비는 지역은 송파구, 강남구, 관악구, 강서구인데, 이는 일반적으로 우리가 출퇴근이나 생활을 할 때 필수적으로 지나치게 되는 교통의 요지입니다.
2. 반대로 가장 한적한 곳은 도봉구, 용산구, 종로구, 금천구인데, 가능하면 해당 지역을 지나는 경로가 보다 안전할 것입니다


***

<pre>
<code>
def name_parser(x):
    x = x.split(' ')[:2]
    x1 = x[1].split('시')
    if len(x1) >= 2:
        if x[1] == '시흥시':
            pass
        else:
            x[1] = x1[0]+'시'
    return ' '.join(x)
</code>
</pre>

<pre>
<code>
temp_gu_geo_df = temp_geo_df.copy()
del temp_gu_geo_df['OBJECTID'], temp_gu_geo_df['adm_cd'], temp_gu_geo_df['adm_cd2']
temp_gu_geo_df['adm_nm'] = temp_gu_geo_df['adm_nm'].apply(name_parser)
temp_gu_geo_df = temp_gu_geo_df.dissolve(by=['adm_nm'], aggfunc='sum')
temp_gu_geo_df = temp_gu_geo_df.reset_index()

temp_gu_geo_df['lon'] = temp_gu_geo_df['geometry'].apply(lambda x: x.centroid.x)
temp_gu_geo_df['lat'] = temp_gu_geo_df['geometry'].apply(lambda x: x.centroid.y)

temp_gu_lon_dict = dict(temp_gu_geo_df[['adm_nm', 'lon']].values)
temp_gu_lat_dict = dict(temp_gu_geo_df[['adm_nm', 'lat']].values)

temp_card_trcard_df = card_trcard_df.copy()
temp_card_trcard_df = temp_card_trcard_df[['운행 일자', '출발 시군구 코드', '도착 시군구 코드', '통행 인원']]
temp_card_trcard_df = temp_card_trcard_df[temp_card_trcard_df['도착 시군구 코드'] != '~']

del temp_card_trcard_df['운행 일자']
temp_card_trcard_df = temp_card_trcard_df.groupby(['출발 시군구 코드', '도착 시군구 코드'], as_index=False).sum()
temp_card_trcard_df['출발 시군구 코드'] = temp_card_trcard_df['출발 시군구 코드'].apply(lambda x: card_area_dict.get(int(x), np.nan))
temp_card_trcard_df['도착 시군구 코드'] = temp_card_trcard_df['도착 시군구 코드'].apply(lambda x: card_area_dict.get(int(x), np.nan))
temp_card_trcard_df = temp_card_trcard_df[~temp_card_trcard_df['도착 시군구 코드'].isna()]

include_index_1 = temp_card_trcard_df['출발 시군구 코드'].apply(lambda x: x.split(' ')[0] != x.split(' ')[1])
include_index_2 = temp_card_trcard_df['도착 시군구 코드'].apply(lambda x: x.split(' ')[0] != x.split(' ')[1])
temp_card_trcard_df = temp_card_trcard_df[include_index_1 & include_index_2].copy()

temp_card_trcard_df['출발 시군구 코드'] = temp_card_trcard_df['출발 시군구 코드'].apply(lambda x: ' '.join(x.split(' ')[:2]))
temp_card_trcard_df['도착 시군구 코드'] = temp_card_trcard_df['도착 시군구 코드'].apply(lambda x: ' '.join(x.split(' ')[:2]))

temp_card_trcard_df['orig_lon'] = temp_card_trcard_df['출발 시군구 코드'].apply(lambda x:temp_gu_lon_dict[x])
temp_card_trcard_df['orig_lat'] = temp_card_trcard_df['출발 시군구 코드'].apply(lambda x:temp_gu_lat_dict[x])
temp_card_trcard_df['dest_lon'] = temp_card_trcard_df['도착 시군구 코드'].apply(lambda x:temp_gu_lon_dict[x])
temp_card_trcard_df['dest_lat'] = temp_card_trcard_df['도착 시군구 코드'].apply(lambda x:temp_gu_lat_dict[x])
temp_card_trcard_df = temp_card_trcard_df[temp_card_trcard_df['출발 시군구 코드'] != temp_card_trcard_df['도착 시군구 코드']]

temp_card_trcard_df = temp_card_trcard_df[~temp_card_trcard_df['도착 시군구 코드'].apply(lambda x:x.startswith('서울'))]
temp_card_trcard_df['Percentage'] = temp_card_trcard_df['통행 인원'] / temp_card_trcard_df['통행 인원'].max()

temp_gu_geo_df = temp_geo_df.copy()
del temp_gu_geo_df['adm_cd2']
temp_gu_geo_df['adm_nm'] = temp_gu_geo_df['adm_nm'].apply(lambda x: ' '.join(x.split(' ')[:2]))
temp_gu_geo_df['adm_cd'] = temp_gu_geo_df['adm_cd'].apply(lambda x: x[:5])
# del df['geometry']
temp_gu_geo_df = temp_gu_geo_df.dissolve(by=['adm_nm', 'adm_cd'], aggfunc='first')

temp_gu_geo_df['coordinates'] = temp_gu_geo_df['geometry'].apply(multipolygon_to_coordinates)
del temp_gu_geo_df['geometry']
del temp_gu_geo_df['OBJECTID']

temp_gu_geo_df = pd.DataFrame(temp_gu_geo_df)
temp_gu_geo_df = temp_gu_geo_df.reset_index()

temp_gu_geo_df.columns = ['지역명', '지역코드', '좌표']


temp_card_trcard_df_2 = temp_card_trcard_df.groupby(by='도착 시군구 코드').sum()
temp_card_trcard_df_2 = temp_card_trcard_df_2.reset_index()
temp_card_trcard_df_2 = temp_card_trcard_df_2[['도착 시군구 코드', '통행 인원']]
</code>
</pre>

<pre>
<code>
plt.figure(figsize=(16,4))
sns.barplot(x='도착 시군구 코드', y='통행 인원', data=temp_card_trcard_df_2)
# plt.xticks(np.arange(len(temp_gu_geo_df_2)), temp_gu_geo_df_2['지역명'].apply(lambda x: x.split(' ')[1]),rotation=90)
plt.xticks(rotation=90)
plt.xlabel('')
plt.title('사랑제일교회 관련 서울 인접 지역 위험도 시각화', fontsize=32, y=1.1)
plt.show()


layer_base = pdk.Layer(
    'PolygonLayer', # 사용할 Layer 타입
    temp_gu_geo_df, # 시각화에 쓰일 데이터프레임
    get_polygon='좌표', # geometry 정보를 담고있는 컬럼 이름
    get_fill_color='[0,150, 0]', # 각 데이터 별 rgb 또는 rgba 값 (0~255)
    pickable=True, # 지도와 interactive 한 동작 on
    auto_highlight=True, # 마우스 오버(hover) 시 박스 출력
    extruded=True,
    opacity=0.3,
)

layer = pdk.Layer(
    'ArcLayer',
    temp_card_trcard_df,
    get_source_position='[orig_lon, orig_lat]',
    get_target_position='[dest_lon, dest_lat]',
    get_width='1 + 10 * Percentage',
    get_source_color='[255, 255, 120]',
    get_target_color='[255, 0, 0]',
    opacity=0.7,
    pickable=True,
    auto_highlight=True
)

view_state = pdk.data_utils.compute_view(temp_card_trcard_df[['dest_lon', 'dest_lat']].values)
view_state.zoom = 7
view_state.bearing = -35
view_state.pitch = 60

r = pdk.Deck(layers=[layer], initial_view_state=view_state)
r.to_html(
    filename='3_10_plot.html',
    iframe_width='100%',
    iframe_height=350,
    notebook_display=False
)

img = display.Image(url='https://github.com/BbChip0103/dacon_kooro_news_crawler/blob/master/image/pydeck_3_10_1.jpg?raw=true', width=550, height=250) 
display.display(img)
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105449972-c560e200-5cbc-11eb-8167-778803f6d53c.png)

<pre>
<code>
display.display(IFrame(src='http://bspl.korea.ac.kr/Board/Members_Only/Lab_Meeting/LWW/3_10_plot.html', width='95%', height=300))
</code>
</pre>

## 3.10. 사랑제일교회 관련 서울 인접 지역 위험도 시각화

**접근법**

* 현재 사랑제일교회 사태로 인해 서울에서 다른 지역으로 가는 경로에 대한 중요도가 높아졌습니다.
* 유동인구가 많다면 당연히 전파 확률도 높아질 것이고, 교통카드를 사용해서 갈 수 있는 지역이라면 접근성이 좋다는 의미이므로 더 전파 위험이 높을 것입니다.
* 따라서 서울 인접 지역 중 어떤 지역이 전파 위험이 가장 높을 지에 대해서 시각화를 해보았습니다.

**결과**

1. 가장 많은 통행 인원은 경기도 고양시, 경기도 부천시, 경기도 성남시인데, 서울 인근 경기권에서 출퇴근하는 인원이 가장 많은 비율을 차지한다는 것을 알 수 있습니다.
2. 시각화된 지도를 봤을 때, 상당히 많은 인원이 강원도, 충청북도 등 거리가 꽤나 있는 곳까지 가는 것으로 확인되었습니다.


***

# 4. 분석 결과들을 통한 심화된 결론 도출

**4단계 분석 결과 주요내용 간단 요약**

1.고연령 집단 관련
  1. 여가 모임이든 지역 사회든 고령층 집단이 단체로 모이는 곳은 집중 관리가 필요해 보입니다.
2. 20대 관련
  1. 20대의 넘치는 혈기를 사회적으로 기여할 수 있는 곳에 사용해볼 수는 없을까요?
3. 사회적 거리두기 관련
  1. 이제는 필수적으로 발생하는 유동인구에 대한 대책을 생각해 볼 때입니다.
  2. 사람들이 대략적으로 예상하는 것의 구체적인 통계적 지표를 제시할 수 있습니다.
  3. 예를 들어, [3.7.3.]의 승객 수에 비례한 중요시간과 같은 통계적 결과는, 우리가 해결책을 제시하는 데에 중요한 기준이 
     될 것입니다.
4. 효과적인 정보 전달과 경각심 관련
  1. 현재 사랑제일교회 사태의 연락두절자에 대해 회유나 설득을 할 것이 아니라, 사망이나 후유증, 국가가 강제하는 정책과 같 
     이 공포심과 경각심을 자극하는 것이 효과적일 수 있습니다.
5. 다가오는 추석 관련 1.[3.7.3.], [3.7.4.]의 분석과 같이 일반적으로 인파가 많이 몰릴만한 시간대는 미리 알려줄 수 있을 
   것입니다.
  1. 시간대 별 유동인구 제한을 둔다던가, 유동인구가 많은 구간은 돌아서 간다던가 하는 식으로, 시간이 조금 더 걸리더라도 
     안전한 경로를 탐색하는 것이 우선입니다.
  2. 마스크 착용이나 방역 등을 최대한 신경쓰는 것이 중요한데, 이를 국가적으로 단속하는 것도 좋은 방법인 듯 합니다.


***

## 4.1. 고연령 집단 관련


![](http://www.healthinnews.co.kr/news/photo/201710/348_268_4532.jpg)


* 정리
  * 전체 사망자 중 70%이상이 70대 이상이 초 고령 노인분들이며, 50대 이상 중고령대까지 포함한다면 96%에 육박합니다.
    가장 최근 데이터인 6월에 중고령대 같은 나이대끼리의 접촉으로 인한 감염사례가 급증했습니다.
    나이가 들 수록 경제활동의 일선에서 물러서고, 고령대 분들끼리의 사교가 늘어나는 만큼 주의가 필요해보입니다.
* 결론
  * 여가 모임이든 지역 사회든 고령층 집단이 단체로 모이는 곳은 집중 관리가 필요해 보입니다.
* 근거
  * [3.1.2.], [3.2.4.], [3.3.3.], [2.1.B.b]


***

## 4.2. 20대 관련

![](https://user-images.githubusercontent.com/38639197/105450394-b9295480-5cbd-11eb-8e79-f1b2cec1ee2b.png)

* 정리
  * 전체 확진자 중 20대가 가장 많이 차지하고, 신천지 사태의 핵심 연령대이며, 기간별로 봐도 꾸준히 상위권에 있는데다, 유 
    동인구까지 높은 연령대라 코로나 전파의 핵심이 아닌가 의심을 많이 받았습니다.
  * 그런 대형사건이 지나고 얼마 지나지 않아 유동인구는 금방 다시 회복되었고, 아니나 다를까 이태원 클럽 사태와 같은 20대 
    가 주역인 집단갑염사태가 또 발생하기까지 했습니다
  * 하지만 전파의 대부분은 신천지, 이태원 클럽과 같은 여가모임으로 인해 일어난 사건입니다.
  * 또한 코로나 확진자와 유동인구의 연령대의 높은 상관관계는 저, 고연령대의 추이가 그 이유이며, 유동인구로만 따지면 3~40 
    대가 가장 높은데 확진자 비율은 이에 비례하지는 않습니다.
  * 마지막으로 여가활동 제제와 관련된 다양한 정책이 시행된 6월은 50~60대 고령 확진자가 20대에 비해 훨씬 많았습니다.
* 결론
  * 남는 시간과 젊음의 결과는 결국 높은 유동인구로서 나타납니다.
  * 그렇다면 그 넘치는 혈기를 사회적으로 기여할 수 있는 곳에 사용해보면 어떨까요?
* 근거
 * [3.2.1.], [3.2.3.], [3.2.2.], [3.8.2.], [3.4.2.], [3.4.1.], [3.2.4.]


***

## 4.3. 사회적 거리두기 관련

![](https://user-images.githubusercontent.com/38639197/105450452-d2ca9c00-5cbd-11eb-9f98-386bb64adc30.png)

* 정리
  * 연령별 코로나 확진자 수와 유동인구에서 보다시피 10대는 사회적 거리두기를 가장 잘 실천한 예입니다.
  * 고연령대 또한 같은 연령대끼리의 접촉을 제외하면 사회적 거리두기를 잘 실천한 편이라고 할 수 있습니다.
  * 그런데 왜 다른 연령대는 사회적 거리두기를 실천하지 않았을까요? 혹시 안한 것이 아니라 못 한것이 아닐까요?
  * 유동인구의 대부분을 차지하는 20~50대는 경제활동의 1선에 있으며, 사실 유동인구의 가장 큰 부분은 출퇴근 시간과 같은 
    필수적인 이동이 차지하고 있습니다.
  * 집단감염의 대표적인 예시인 구로 콜센터나 둔산전자타운 같은 경우도, 여가활동이 아니라 필수적으로 해야 하는 생계활동에 
    해당됩니다.
  * 이 출퇴근 유동인구 때문에 서울 전역부터 지방까지, 평일 주말 할 것 없이 전국적으로 인구가 교류하게 되며, 이는 매우 큰 
    문제입니다.
  * 현재 사랑제일교회 사태와 같이 서울에서 집단전파가 유행하고 있는데, 이대로면 출퇴근 인구를 타고 전국적으로 전파될 가 
    능성이 매우 높습니다.
* 결론
  * 자의적으로 사람들과 거리는 두는 것은 이제 특이점이 온 듯 하며, 이제는 필수적으로 발생하는 유동인구에 대한 대책을 생 
    각해 볼 때입니다.
  * 우리는 데이터 분석을 통해 새로운 정보를 제시할 수도 있지만, 사람들이 대략적으로 예상하는 것의 구체적인 통계적 지표를 
    제시할 수도 있습니다.
  * [3.7.3.]의 승객 수에 비례한 중요시간과 같은 통계적 결과는, 우리가 해결책을 제시하는 데에 중요한 기준이 될 것입니다.
* 근거
  * [3.4.3.], [3.4.2.], [3.3.3.], [3.4.1.], [3.5.1.], [3.5.3.], [3.7.1.], [3.3.2.]
  * [3.7.3.] 현재 서울 코로나 집단감염 사태 전국 확산를 막기 위해서는, 평일 08시, 평일18시(특히 금요일)을 1순위로, 토 
    요일 9시와 일요일 19시를 2순위로 놓고 해당 시간대의 지방행 기차 승차객들을 더 신경써서 단속해야 한다


***

## 4.4. 효과적인 정보 전달과 경각심 관련

* 정리
  * 2월 신천지 사태가 종식된 지 어언 3~4달이 되었습니다. 코로나가 확진자 발생한 직후의 국민들의 공포심과 경각심이 최대가 
    됨에 따라 가져온 좋은 결과라고 볼 수 있습니다.
  * 코로나 사망자나 국가재난단계 격상과 같은 자극적이고 공포심을 조정하는 정보는 종종 효과적인 결과를 보여주었습니다.
  * 하지만 이후 신규 확진자 발생이 감소하는 4월즈음부터 서울 유동인구는 원래대로 돌아가기 시작했고, 통계적으로 코로나 확 
    진자 정보가 서울 시민들의 이동에 영향을 끼친 기간은 6일에서 11일에 불과했습니다.
  * 지방 통행객에 비해 서울 유동인구는 매우 빠르게 복구되었고, 얼마 지나지 않아 이태원 클럽 집단감염 사태가 발생했습니 
    다.
  * 인간은 망각의 동물이라고들 합니다. 우리는 이전의 심각했던 사태를 잊으면 안되며, 이는 또 다시 2월 신천지 사태, 8월 
    사랑제일교회 사태와 같은 재난을 초래할 것입니다.
  * 현재 사랑제일 교회 사태의 주요 연령대는 40.6%를 차지하고 있는 60대 이상 고연령대입니다.
* 결론
  * 집단감염이 발생하면 그 여파는 2~3달까지도 이어집니다. 항상 경각심을 잊으면 안됩니다.
  * 연락두절자에 대해 회유나 설득을 할 것이 아니라, 사망이나 후유증, 국가가 강제하는 정책과 같이 공포심과 경각심을 자극 
    하는 것이 효과적일 수 있습니다.
  * 2월 신천지사태와 같은 일은 8월에 또 다시 일어났습니다. 이와 같은 일은 언제든 다시 일어날 수 있으며, 똑같은 현상이 
    다시 일어났을 경우 빠르고 효과적으로 대처할 수 있는 방법을 미리 마련해놓는 것도 좋을 듯 합니다.
* 근거
  * [3.6.3., 3.8.3.], [3.6.1.], [3.6.3.], [3.6.2.], [3.8.2.], [3.8.2.], [3.8.2.], [3.3.1.], [3.1.2.], [3.1.1.], 
    [3.7.4.]
  * 보건복지부 코로나바이러스감염증-19 국내 발생 현황 (정례브리핑 9.3) 연령분포 부분 참고
  * YTN - 사랑제일교회·광복절 집회 중복 방문자 양성률 31%...연락 두절 8천 명 넘어

***

![](https://user-images.githubusercontent.com/38639197/105450627-35239c80-5cbe-11eb-80c4-4169bb3c14fa.png)

* 정리
  * 앞서 언급했듯이 20~30대 확진자 비율은 전체 기간 중 대부분 상위권애 속합니다.
  * 또한 20~50대는 서울 유동인구 상위권애 속하며, 전체의 80% 가까이 차지합니다.
  * 그리고 가장 최근인 6월 50~60대 확진자가 갑자기 급증하고 있습니다.
  * 마지막으로 코로나는 70대 이상 고령자들에게는 정말 치명적입니다.
  * 혹시 그리고 이 연령대들이 한 자리에 모이는 시기가 바로 명절입니다.
  * 서울에서 코로나 집단감염이 이렇게 유행하는 때에, 서울을 떠나서 지방 한 자리에 모인다면 전국적인 아비규환을 초래할 수 
    도 있습니다.
  * 하지만 현실적으로 "어머님, 아버님, 대면접촉이 위험하니 이번 차례는 영상통화로 지내는 것이 어떠신지요"같은 소리를 했 
    다간 아비규환이 집안에서 먼저 일어날 수도 있습니다.
  * 유동인구는 무조건 발생할 수밖에 없습니다. 이에 따른 대책이 필요합니다.
* 결론
  * [3.7.3.], [3.7.4.]의 분석과 같이 일반적으로 인파가 많이 몰릴만한 시간대는 미리 알려줄 수 있을 것입니다.
  * 시간대 별 유동인구 제한을 둔다던가, 유동인구가 많은 구간은 돌아서 간다던가 하는 식으로, 시간이 조금 더 걸리더라도 안 
    전한 경로를 탐색하는 것이 우선입니다.
  * 마스크 착용이나 방역 등을 최대한 신경쓰는 것이 중요한데, 이를 국가적으로 단속하는 것도 좋은 방법인 듯 합니다.
* 근거
  * [3.2.3.], [3.4.1.], [3.2.4.], [3.1.2.], [3.5.2.], [3.7.2.]
  * [3.7.3.] 현재 서울 코로나 집단감염 사태 전국 확산를 막기 위해서는, 평일 08시, 평일18시(특히 금요일)을 1순위로, 토 
    요일 9시와 일요일 19시를 2순위로 놓고 해당 시간대의 지방행 기차 승차객들을 더 신경써서 단속해야 한다
  * [3.7.4.] 대구 신천지 코로나 사태와 같은 지방 집단감염이 다시 일어났을 때 서울로 확산되는 것을 막기 위해서는, 평일 
    08시, 금요일19시, 토요일 11시, 토요일 15시, 일요일 15~19시를 1순위로, 평일 18시, 일요일 12시를 2순위로 놓고 해당 
   시간대의 기차 하차객들을 집중적으로 단속해야 한다


***

# 5. 심화된 결론을 바탕으로 국민들의 안전한 이동을 위한 솔루션 제시

## 5.1. 배경: 20대, 경제불황을 극복할 유일한 돌파구

![](https://user-images.githubusercontent.com/38639197/105450743-79af3800-5cbe-11eb-8790-76d0ea3d51ad.png)

* [1.8.]이나 [2.2.]에서 다뤄진 것처럼 코로나가 가져온 경제 타격은 심각합니다.
* 통계청에서 제시한 아래 청년실업자 통계에 따르면 코로나가 장기화됨에 따라 20대 청년실업률은 꾸준히 늘어나는 추이입니다.
* 소비는 줄어드니 경기는 불황이고, 정부는 긴급재난지원금 같은 정책으로서 소비를 늘리고자 하고 있으나, 국민들의 노동을 통한 경제 순환이 아니기 때문에 일시적인 대책일 뿐입니다.
* 이와 관련되어 살펴보던 중 흥미로운 분석 결과를 발견했습니다.

![](https://user-images.githubusercontent.com/38639197/105450835-afecb780-5cbe-11eb-9c12-51830ee9f31d.png)

*FYI: CGI지수가 100 이상이면 전년대비 소비가 늘어난 것입니다. 출처

* 바로 청년실업률을 최대로 찍고 있는 20대만 유일하게 소비가 늘었다는 점입니다.
* 하지만 수입이 없음에 따라, 점점 감소하는 추이를 보이더니, 5월에는 결국 작년대비 소비가 줄어들게 되었습니다.
* 저는 이 점을 경제문제 해결할 중요한 포인트라고 생각했습니다

# 20대는 돈 있으면 어떻게든 쓴다!

* 이 것이 경제 불황기인 포스트 코로나 시점에 소비를 늘릴 수 있는 유일한 돌파구입니다
* 힘과 시간이 남아도는 20대들에게 일자리만 주어진다면 어떻게든 대한민국의 경제를 순환시킬 수 있습니다.
* 저는 그에 따라, 국민들의 안전한 이동을 도와주면서, 경제문제도 해결하고, 국가의 정책과 방향이 맞으면서, 금방 도입할 수 있게 실용적인 아이디어들을 제안합니다

## 5.2. 제안 1: 유동인구 분석 결과를 활용한 따른 방역인력 일자리 제안

* 앞서 언급했듯이, 버스나 지하철에서의 유동인구는 출퇴근인원이 있는 이상 어쩔 수 없이 발생할 수 밖에 없기에 방역과 같은 대책이 중요합니다.
* 꾸준히 하고 있다고는 하나, 현재 지하철이나 버스에서의 방역은 사진과 같이 종점에서 사람들이 다 내렸을 때 행해지고 있는 상황입니다.
* 실상 사람들이 많이 부대낄 때 전파가 일어나는 것을 생각하면, 사람들이 없을 때가 아니라 사람들이 많을 때 더 방역을 해야 한다고 할 수 있습니다.
* 하지만 20대 인력을 투입한다고 해도 인력의 한계라는 것이 있으니, 그 방역인력분배를 저희 팀이 계산한 시간대 별 유동인구 지표를 활용해서 한다면 훨씬 효율적으로 방역을 할 수 있을 것입니다.
* 가장 중요한 것은 현실성입니다.
* 저희 팀의 분석 결과에 따라, 유동인구 수가 집중되는 특정 시간대에만 아르바이트 형식으로 인력을 고용한다면 저렴한 비용으로 큰 효과를 낼 수 있을 것입니다.
* 또한 방역에는 특별한 기술이나 힘이 필요하지 않기에 빠르게 새 인력을 투입하고 효과를 볼 수 있다는 점에서 더 현실적입니다.
* 저희 팀에 분석 결과를 보면 고령 인구에 대한 방역 또한 시급한 것을 알 수 있습니다.
* 분석 결과에 따라 고령화 인구가 밀집한 지역에 방역을 조금 더 신경쓴다면 고령 확진자 수를 줄일 수 있을 것입니다.

## 5.3. 제안 2: 마스크 착용 의무화에 따른 단속반 운영

![](https://user-images.githubusercontent.com/38639197/105450921-de6a9280-5cbe-11eb-9c54-8d435a13b9d0.png)

* 얼마 전에 지하철에서 마스크를 쓰지 않고 있는 남성에게 "마스크 써 달라"는 요청을 했다가 요청을 한 남성이 무자비하게 폭행당하는 일이 벌어졌습니다.
* 정부에서도 항상 마스크 착용을 권유할만큼 마스크 착용은 코로나 확산을 막기 위해서는 필수적이나, 일부 소수의 이기심으로 인해 다수가 피해를 보는 일은 항상 일어났습니다.
하지만....

# '권유'가 안된다면 '강제'하면 됩니다

![](https://user-images.githubusercontent.com/38639197/105450964-fb06ca80-5cbe-11eb-9d0b-b5c5f020f8b5.png)

* 이를 어길 시에는 10만원 이하의 과태료 또는 300만원 이하의 벌금을 부과한다고 하는데, 저희 팀의 분석 결과에서도 보여졌듯이 권유보다는 경각심을 조성하는 쪽이 더 효과적일 것으로 예상됩니다.
* 마스크 착용이 의무화 됨으로서, 저는 2019년 언더아머 단속반을 능가할, 2020년 '마스크 단속반'을 제안합니다.

![](https://user-images.githubusercontent.com/38639197/105451012-15d93f00-5cbf-11eb-9af9-f1d4fcac20ca.png)

* 지인과 이야기를 하면서 "혹시 마스크를 써달라고 한 사람이 50~60대 아저씨가 아니라 건장한 청년이었으면 어땠을까"라는 이야기가 나왔습니다.
* 그렇게 토의해 본 결과 여러 현실적인 방안을 내놓을 수 있었습니다.

**방안**

* 국가가 고용한다고 하더라도 20대 일반인이 법을 집행할 권리는 없습니다.
  하지만, 이를 사진을 찍어 경찰관한테 제보한다면 포상금을 주는 제도는 어떨까요?
  범법행위의 증거자료로서 촬영은 법적으로도 문제가 없다고 알려져 있습니다.
* 이로 인해서 20대 유동인구가 더 높아져도 관계없습니다.
  자신이 코로나 방역을 막기 위해 마스크 단속을 하고 다니는 입장인데, 코로나 전파를 촉진시킬만한 행동을 할 리는 없으니까요.
* 밖에서 많이 돌아다니다보니 자연스럽게 지역 상권이 살아날겁니다.
  계속 돌아다녀야하니 음식은 보통 테이크아웃할테니 현재 정부에서 시행하고 있는 정책의 방향과도 잘 맞습니다.
* 마스크를 착용하지 않은 사람이 있었을 때 일반적으로 유동인구가 높은 쪽이 더 위험할 것입니다.
  마스크 단속을 하는 경우에도 저희 팀의 교통 분석 데이터는 유용하게 사용될 수 있을 듯 합니다

## 5.4. 제안 3:명절맞이 유동인구 체크 인력 고용

![](https://user-images.githubusercontent.com/38639197/105451114-41f4c000-5cbf-11eb-972e-773e916b5f7b.png)

* 귀향길에 오르는 서울 거주민들 덕에 고속도로나 KTX, 새마을호 등은 명절마다 북적입니다.
* 저희 팀의 분석 결과에서도 명절에는 평소보다 기차 탑승객이 증가한다는 것이 검증되었습니다.
* [4.5.]에서 언급했듯이, 전국적으로 인구가 섞이는 이 시기에 코로나 환자가 섞여있다가는 자칫 아비규환이 벌어질 수 있습니다.

![](https://user-images.githubusercontent.com/38639197/105451148-5638bd00-5cbf-11eb-90b9-86a5379cd6ff.png)

* 요즘은 어디를 가든 출입 기록과 체온을 적고 출입하게 되어있습니다.
* 유동인구가 가장 많이 발생하는 대중교통은 이동 경로는 할 수 있을 지 몰라도 제일 중요한 체온을 체크할 수 없다는 맹점이 있습니다.
* 현재 대중교통 인력으로 이를 체크하는 것은 불가능에 가깝습니다.
* 따라서 저희 팀은 저희 팀은 대중교통 유동인구 체크 아르바이트를 제안합니다

* 이 제안의 장점은 명절이 아니라도 꼭 필요한 인력이며, 대중교통은 전국적으로 고르게 퍼져있기 때문에 일자리도 고르게 분포되어 있다는 점입니다.
* 또한 [5.3과 마찬가지로] 체온 체크에는 별다른 기술이나 자격이 필요 없기 때문에, 빠르게 새 인력을 투입하고 효과를 볼 수 있다는 점과 유동인구 수가 집중되는 특정 시간대에만 인력을 투입한다면 저렴한 비용으로 큰 효과를 볼 수 있다는 현실적인 점 또한 동일합니다.

## 5.5. 제안 4: 실시간 코로나 확진자 정보 반영 대중교통 정보 탐색

![](https://user-images.githubusercontent.com/38639197/105451194-71a3c800-5cbf-11eb-9480-809d5cf6b431.png)

* 위 사진은 네이버 경로검색으로 '노원역에서 신촌역'에 대한 대중교통 경로를 검색했을 때의 예시입니다.
* 일반적으로는 가장 빠르고 환승을 적게 하는 '동대문역사공원역'을 경유해 2호선을 타고 가겠지만 여기서 요즘 시기에만 발생하는 특이한 문제가 있습니다.

### 만약 지금 동대문에서 코로나 확진자들이 속출하고 있어도 똑같이 동대문으로 경유하시겠습니까?

* 저희 팀은 이러한 국민의 심리를 잘 반영하는 '실시간 코로나 확진자 정보 반영 대중교통 정보 탐색'을 제안합니다.
* 보통 사람들은 출발지와 목적지의 코로나 확진자는 검색해보더라도 경로 하나하나마다 검색해보지는 않습니다
* 제안하는 방법은 매우 간단하게, 탐색된 경로의 노드 옆마다 해당 지역의 실시간 코로나 확진자 수를 표시해주기만 하면 되며, 기존 시스템에서 크게 바꿀 필요가 없어서 매우 현실적이고 실용적으로 적용할 수 있습니다.
* 또한 3.9~10에서 분석한 대중교통 통행자 비율을 반영해서, 사람이 많이 다니지 않는 길로 안내해주는 것도 국민들의 불안을 줄이는데 큰 도움이 될 것입니다.
* 아래는 제안된 시스템의 예시입니다.

![](https://user-images.githubusercontent.com/38639197/105451258-94ce7780-5cbf-11eb-87cc-df14da32fe55.png)

본 저작물의 저작권은 Apache License v2.0을 따릅니다

