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
1. 전체 사망자 중 70% 이상이 70대 이상의 고령자들이다.
1. 확진자 연령대 별 분포 및 기간에 따른 연령대 별 확진자 추이
1. [2.1.C.d. 절반 검증] 확진자 중 20대와 50대 확진자가 가장 많은 비율을 차지한다.
1. [2.1.B.c. 검증] 20대 확진자 수가 급격하게 늘어난 시기는 2~3월 신천지 교회 집단감염 사태의 시기와 정확히 일치한다
1. 2, 30대 확진자 비율은 전체 기간 중 대부분 상위권에 위치한다.
1. 가장 최근인 6월에 갑자기 60대 환자의 비율이 급증하였고, 50대 환자의 비율 또한 증가하였다
1. 6월 5~60대 확진자들의 감염경로 분석
1. 개인의 코로나 잠복 및 발생은 14일 이내에 끝난다고 하더라도, 집단감염이 발생하면 그 여파는 2~3달까지도 이어질 수 있다.
1. 여가모임의 집단감염의 여파가 잠잠해진 가장 최근 시점에 주목되는 것은 지역사회의 집단감염이다.
1. [2.1.B.b. 검증] 5~60대 고령자들의 감염은 같은 연령대의 접촉에 의해 가장 많이 발생한 것으로 확인되었습니다.
1. 연령대 별 유동인구와 확진자의 상관관계 분석
1. 3~40대 유동인구가 가장 많으며, 2~50대 유동인구가 전체의 80% 가까이 된다.
1. 연령대 별 유동인구와 코로나 확진자의 상관성이 놀라울 정도로 높은데, 이는 저연령(0~10대)대와 고연령대(50~70대)의 추이가 비슷한 것이 그 이유이다.
1. 10대에서 코로나 확진자가 적은 이유는 사회적 거리두기를 잘 실천했기 때문이다.
1. 일, 요일, 시간대 별 유동인구 추이
1. 평일에 비해서 주말은 유동인구가 적고, 그 중 일요일이 유동인구가 가장 적다.
1. 설날, 추석, 삼일절 황금연휴와 같은 연휴에는 유동인구가 크게 감소하는데, 지방으로 내려가서 데이터에서 그렇게 보이는 것으로 추정된다.
1. 평일에 유동인구가 가장 높은 시간대는 출퇴근시간대인 08시, 18시이다.
1. Granger Causality를 통한 확진자 정보와 유동인구 변화의 인과관계 분석
1. 신규 확진자 발생이 감소함에 따라 4월부터 유동인구가 점차 회복되었다.
1. 코로나 확진자 정보는 최대 11일까지 서울 시민들의 이동량 변화에 중요한 영향을 미친다
1. [2.1.B.a. 검증] 코로나 확진자 발생 직후 국민들의 공포심과 경각심이 최대화된다
1. 코로나 확진자 정보가 서울 유동인구에 가장 큰 영향력을 발휘할 때는 6일 이내이다
1. 기간 별 기차 탑승객 분석 및 3.5~3.6 결과의 검증
1. [3.5.1. 검증] 지방에 거주하지만 서울로 출퇴근하는 인구가 상당히 많다.
1. [3.6.1. 검증] 명절에는 기차 이용객이 '지방에 거주하지만 서울로 출퇴근하는 인원 + 명절을 맞아 기차타고 귀향하는 인원'이므로 더 많아진다
1. 현재 서울 코로나 집단감염 사태 전국 확산를 막기 위해서는, 평일 08시, 평일18시(특히 금요일)을 1순위로, 토요일 9시와 일요일 19시를 2순위로 놓고 해당 시간대의 지방행 기차 승차객들을 더 신경써서 단속해야 한다
1. 대구 신천지 코로나 사태와 같은 지방 집단감염이 다시 일어났을 때 서울로 확산되는 것을 막기 위해서는, 평일 08시, 금요일19시, 토요일 11시, 토요일 15시, 일요일 15~19시를 1순위로, 평일 18시, 일요일 12시를 2순위로 놓고 해당 시간대의 기차 하차객들을 집중적으로 단속해야 한다
1. Granger Causality를 통한 확진자 정보와 기차 탑승객 변화의 인과관계 분석 및 3.6 검증
1. [3.6.2. 검증] 전체적인 승객의 수는 2~3월 코로나 관련 사건 이후로 크게 급감하였는데, 재택근무로 전환된 인원은 아예 서울에 오지 않거나 지방으로 내려가지 않기 때문으로 볼 수 있습니다.
1. [3.6.2. 검증] 지방 통행객에 비해 서울 유동인구는 매우 빠르게 회복되었고 얼마 지나지 않아 이태원 클럽 집단감염 사태가 일어난 것을 보아 서울 시민들은 경각심을 더 가져야 한다.
1. [3.6.3. 검증] 코로나 확진자 발생 직후 국민들의 공포심과 경각심이 최대화되며, 최대 5일까지 서울 기차역 탑승객의 변화에 중요한 영향을 미친다.
1. [3.6.5. 검증] 코로나 확진자 정보가 미치는 기간이 서울시 유동인구 데이터에 비해 절반정도로 짧은데, 이는 지방거주하는 출퇴근 인원에 대한 빠른 대처로 인한 긍정적인 효과이다.
1. 교통카드 사용량에 따른 서울 지역 별 대중교통 유동인구 수 시각화
1. 가장 붐비는 지역은 송파구, 강남구, 관악구, 강서구인데, 이는 출퇴근이나 일상생활을 할 때 필수적으로 지나치게 되는 교통의 요지입니다.
1. 가장 한적한 곳은 도봉구, 용산구, 종로구, 금천구인데, 해당 지역을 지나는 경로가 보다 안전할 것입니다.
1. 사랑제일교회 관련 서울 인접 지역 위험도 시각화
1. 가장 통행인원이 많은 지역은 경기도 고양시, 경기도 부천시, 경기도 성남시입니다.
1. 상당히 많은 인원이 강원도, 충청북도 등 거리가 꽤나 있는 곳까지 가는 것으로 확인되었습니다.


***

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