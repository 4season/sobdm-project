# 🚌 SOBDM

**성남시 109번 버스 지연 시간 예측 모델** (Seongnam-si 109 Bus Delay Prediction Model)

> 성남시 109번 버스가 **정류장에 언제 도착할지**를 교통량·날씨·시간대 정보로 예측하는 딥러닝(MLP) 프로젝트입니다.

## 1. 소개

버스 도착 시간은 시간대, 요일, 도로 상황, 날씨에 따라 달라집니다. 하지만 이 정보들은 서로 다른 곳에서 서로 다른 시간 간격으로 수집됩니다.

## 2. 목표

흩어진 버스·교통·날씨 데이터를 하나로 모으고, 이를 이용해 109번 버스의 도착 시각을 예측하는 모델을 만듭니다.

## 3. 구현 과정

1. **데이터 수집과 통합**: 버스 운행 기록, 도로 교통량, 날씨 데이터를 모아 시간 기준으로 맞춰 합쳤습니다.
2. **시간을 "둥글게" 표현하기**: 23시와 0시가 가깝다는 것을 모델이 알 수 있도록 시간·요일을 sin/cos 값으로 바꿨습니다.
3. **모델 학습**: 여러 층의 신경망(MLP)에 과적합을 막는 장치(배치 정규화, 드롭아웃, 조기 종료)를 더해 학습했습니다. ReLU를 썼을 때 예측이 한 값으로 굳어 버리는 문제(Dying ReLU)가 생겨, 활성화 함수를 Swish로 바꿨습니다.
4. **오차 분석**: 예측이 크게 틀린 경우를 따로 모아 어떤 상황인지 살펴봤습니다.

## 4. 결과

| 예측값과 실제값 비교 | 학습 중 오차 변화 |
|:---:|:---:|
| ![예측값과 실제값 비교](results/pred_vs_actual.jpg) | ![학습 중 오차 변화](results/error_curve.jpg) |

- 버스·교통·날씨를 시간 기준으로 통합한 데이터셋과 학습된 예측 모델을 만들었습니다.
- 학습 오차와 검증 오차가 함께 줄어든 뒤 비슷한 수준에서 안정되었습니다.
- 데이터 분석에서 출퇴근 시간대(7–9시, 17–19시)에 지연이 늘고, 평일과 주말의 교통 패턴이 뚜렷하게 다르다는 것을 확인했습니다.

<img src="gragh/HeatMap.png" width="420" alt="요일·시간대별 교통량"/>

## 5. 고찰

좋은 예측은 모델 구조보다 **데이터를 어떻게 맞추고 표현하느냐**에서 먼저 결정된다는 것을 배웠습니다. 따로 수집된 데이터의 시간을 맞추는 일과, 시간처럼 돌고 도는 값을 표현하는 방법이 이후 프로젝트에서도 중요한 기초가 되었습니다.

한계도 분명했습니다. 공공 도로 데이터처럼 버스를 간접적으로 보여 주는 정보만으로는 정밀한 예측에 한계가 있었고, 학습 데이터를 늘려도 오차가 일정 수준에서 더 줄지 않았습니다(Plateau). 이를 통해 **모델보다 데이터의 정밀도가 먼저 성능의 상한을 정한다**는 것을 배웠고, 버스에 직접 붙은 GNSS 같은 실시간 위치 데이터와 노이즈를 걸러 낸 정제가 필요하다는 것을 알게 되었습니다.

<details>
<summary>실행 방법</summary>

```bash
pip install tensorflow keras pandas numpy scikit-learn matplotlib
python preprocess_data.py   # 데이터 통합·전처리
python main.py              # 모델 학습·평가
```
</details>

📄 [발표 자료](109_DNN_발표자료.pdf) · [논문 초안](20213803_허준호_논문초안.pdf) · 도구: Python (TensorFlow/Keras, Pandas), Rust, R · MIT License

## 참고문헌

1. 이진우, 이현미, 이현수 (2017). Levenberg-Marquardt 알고리즘을 이용한 시내버스 지연요소 추정. *한국전자통신학회 논문지*, 12(3), 493–498. https://doi.org/10.13067/JKIECS.2017.12.3.493
2. 한국ITS학회 (2009). Markov Chain을 이용한 버스지체시간 예측. *한국ITS학회 논문지*, 8(3), 1–10. [KCI](https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART001362124)
3. Ramachandran, P., Zoph, B., & Le, Q. V. (2017). Swish: a Self-Gated Activation Function. *arXiv:1710.05941*. https://arxiv.org/abs/1710.05941
4. Wikidocs. Swish Activation Function. https://wikidocs.net/175381
5. Velog (iissaacc). Swish-function. https://velog.io/@iissaacc/Swish-function
6. Tistory (eehoeskrap). Batch Normalization. https://eehoeskrap.tistory.com/430
7. Wikidocs. AdamW Optimizer. https://wikidocs.net/195019
