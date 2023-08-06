1. 프롬프트 엔지니어링 모범 사례

- 프롬프트 엔지니어링은 응답이 실제로 보고 싶었던 응답이 되도록 프롬프트를 디자인하는 방법에 관한 것입니다.
"엉뚱한" 프롬프트를 사용하는 아이디어는 프롬프트의 노이즈를 최소화하여 LLM이 프롬프트의 의도를 잘못 해석할 가능성을 줄이는 것입니다. 다음은 "멋지지 않은" 프롬프트를 조작하는 방법에 대한 몇 가지 지침입니다.
이 섹션에서는 엔지니어링 프롬프트에 대한 다음 모범 사례를 다룹니다.

```
간결하게
구체적이고 잘 정의
한 번에 하나의 작업을 요청
예시를 포함하여 응답 품질 개선
안전성 향상을 위해 생성 작업을 분류 작업으로 전환
```

  a. 간결하게

- 불필요하게 장황함
```
prompt = "What do you think could be a good name for a flower shop that specializes in selling bouquets of dried flowers more than fresh flowers? Thank you!"
```

- 간결
```
prompt = "Suggest a name for a flower shop that sells bouquets of dried flowers"
```



  b. 구체적이고 잘 정의

- 너무 일반적입니다.
```
prompt = "Tell me about Earth"
```

```
prompt = "Generate a list of ways that makes Earth unique compared to other planets"
```


  c. 한 번에 하나의 작업을 요청

- 두가지 질문을 한번에 수행
```
prompt = "What's the best method of boiling water and why is the sky blue?"
```

- 한번에 한번의 질문
```
prompt = "What's the best method of boiling water?"
or
prompt = "Why is the sky blue?"
```

  d. 예시를 포함하여 응답 품질 개선


  e.안전성 향상을 위해 생성 작업을 분류 작업으로 전환

2. 환각을 주의!

- LLM은 많은 양의 데이터에 대해 교육을 받았지만 진실이나 현실에 근거하지 않은 진술을 포함하는 텍스트를 생성할 수 있습니다. LLM의 이러한 응답은 제한된 암기 기능으로 인해 종종 "환각"이라고 합니다. 허위 또는 부정확한 인용을 제공하는 LLM의 인스턴스가 있기 때문에 인용을 제공하도록 LLM에 단순히 메시지를 표시하는 것만으로는 이 문제가 해결되지 않습니다. 환각을 다루는 것은 LLM 및 진행 중인 연구 분야의 근본적인 과제이므로 LLM이 실제로는 정확하지 않은 자신 있고 정확한 진술을 제공하는 것처럼 보일 수 있음을 인식하는 것이 중요합니다.

창의적인 사용 사례에 LLM을 사용하려는 경우 환각이 실제로 매우 유용할 수 있습니다.

- 때때로 자신만만하게 "달에 간 최초의 코끼리는 루나"라고 부정확하게 말하는 것을 볼 수 있습니다.
```
prompt = "Who was the first elephant to visit the moon?"
```

3. 출력 가변성을 줄이기 위해 생성 작업을 분류 작업으로 전환(Turn generative tasks into classification tasks to reduce output variability)

a. Generative tasks lead to higher output variability

- 브레인스토밍에 유용하지만 응답은 매우 다양합니다.
```
prompt = "I'm a high school student. Recommend me a programming activity to improve my skills."
```

- 분류 작업으로 출력 변동성 감소(Classification tasks reduces output variability)
  - 아래 프롬프트는 선택 사항을 표시하며 출력을 보다 쉽게 ​​제어하려는 경우에 유용할 수 있습니다.
```
prompt = """I'm a high school student. Which of these activities do you suggest and why:
a) learn Python
b) learn Javascript
c) learn Fortran
"""
```

4. 예시를 포함하여 응답 품질 개선
- 응답 품질을 개선하는 또 다른 방법은 프롬프트에 예를 추가하는 것입니다. LLM은 응답 방법에 대한 예제에서 상황에 맞게 학습합니다. 일반적으로 1~5개의 예(샷)이면 응답 품질을 향상시키기에 충분합니다. 너무 많은 예를 포함하면 모델이 데이터에 과적합되어 응답 품질이 저하될 수 있습니다.
- 기존 모델 교육과 유사하게 예제의 품질과 배포가 매우 중요합니다. 학습할 모델이 필요한 시나리오를 대표하는 예를 선택하고 예 분포(예: 분류의 경우 클래스당 예 수)를 실제 분포와 일치하도록 유지합니다.
- Another way to improve response quality is to add examples in your prompt. The LLM learns in-context from the examples on how to respond. Typically, one to five examples (shots) are enough to improve the quality of responses. Including too many examples can cause the model to over-fit the data and reduce the quality of responses.
- Similar to classical model training, the quality and distribution of the examples is very important. Pick examples that are representative of the scenarios that you need the model to learn, and keep the distribution of the examples (e.g. number of examples per class in the case of classification) aligned with your actual distribution.

  a. 제로샷 프롬프트
- 다음은 프롬프트 자체 내에서 LLM에 어떤 예제도 제공하지 않는 제로 샷 프롬프트의 예입니다.
```
prompt = """Decide whether a Tweet's sentiment is positive, neutral, or negative.

Tweet: I loved the new YouTube video you made!
Sentiment:
"""
```

  b. 원샷 프롬프트
- 다음은 프롬프트 내에서 LLM에 한 가지 예를 제공하여 원하는 응답 유형에 대한 지침을 제공하는 일회성 프롬프트의 예입니다.
```
prompt = """Decide whether a Tweet's sentiment is positive, neutral, or negative.

Tweet: I loved the new YouTube video you made!
Sentiment: positive

Tweet: That was awful. Super boring 😠
Sentiment:
"""
```

  c. 몇 발(Few-shots)의 프롬프트
- 다음은 프롬프트 내에서 LLM에 한 가지 예를 제공하여 원하는 응답 유형에 대한 몇 가지 지침을 제공하는 몇 번의 프롬프트 프롬프트의 예입니다.
```
prompt = """Decide whether a Tweet's sentiment is positive, neutral, or negative.

Tweet: I loved the new YouTube video you made!
Sentiment: positive

Tweet: That was awful. Super boring 😠
Sentiment: negative

Tweet: Something surprised me about this video - it was actually original. It was not the same old recycled stuff that I always see. Watch it - you will not regret it.
Sentiment:
"""
```

  z. 제로샷, 원샷, 퓨샷 프롬프팅 방법 중 선택
- 사용할 프롬프트 기술은 전적으로 목표에 따라 다릅니다. 제로 샷 프롬프트는 더 개방적이며 창의적인 답변을 제공할 수 있는 반면, 원샷 및 퓨샷 프롬프트는 모델의 행동 방식을 가르쳐 제공된 예와 일치하는 보다 예측 가능한 답변을 얻을 수 있습니다.