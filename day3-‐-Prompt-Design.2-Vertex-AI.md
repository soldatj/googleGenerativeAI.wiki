개요
LLM이란 무엇입니까?
대규모 언어 모델(LLM)은 대규모 텍스트 데이터 세트에서 훈련된 딥 러닝 모델입니다. LLM은 언어를 번역하고, 텍스트를 요약하고, 창의적 글쓰기를 생성하고, 코드를 생성하고, 챗봇과 가상 도우미를 강화하고, 검색 엔진과 추천 시스템을 보완할 수 있습니다.

손바닥
이전 모델인 [PaLM에](https://colab.research.google.com/corgiredirector?site=https%3A%2F%2Fai.googleblog.com%2F2022%2F04%2Fpathways-language-model-palm-scaling-to.html) 이어 [PaLM 2](https://colab.research.google.com/corgiredirector?site=https%3A%2F%2Fai.google%2Fdiscover%2Fpalm2) 는 Google의 기계 학습 및 책임 있는 AI에 대한 획기적인 연구 유산을 기반으로 하는 Google의 차세대 대규모 언어 모델입니다. PaLM 2는 구축 방식으로 인해 고급 추론, 번역 및 코드 생성과 같은 작업에서 탁월합니다.

PaLM 2는 코드 및 수학, 분류 및 질문 답변, 번역 및 다국어 숙련도, 자연어 생성 등 고급 추론 작업에서 PaLM을 포함한 이전의 최신 LLM보다 뛰어납니다 [. ](https://colab.research.google.com/corgiredirector?site=https%3A%2F%2Fai.google%2Fstatic%2Fdocuments%2Fpalm2techreport.pdf)컴퓨팅 최적화 확장, 개선된 데이터 세트 혼합 및 모델 아키텍처 개선을 결합하여 구축된 방식으로 인해 이러한 작업을 수행할 수 있습니다.

PaLM 2는 책임감 있는 AI 구축 및 배포에 대한 Google의 접근 방식을 기반으로 합니다. 연구 및 제품 내 응용 프로그램의 잠재적인 피해와 편향, 기능 및 다운스트림 사용에 대해 엄격하게 평가되었습니다. Med-PaLM 2 및 Sec-PaLM과 같은 다른 최첨단 모델에서 사용되고 있으며 Bard 및 PaLM API와 같은 Google의 생성 AI 기능 및 도구를 지원하고 있습니다.

PaLM은 특정 작업 없이 비지도 학습 방식을 사용하여 광범위한 텍스트 데이터에 대해 사전 훈련됩니다. 이 사전 훈련 과정에서 PaLM은 이전 단어가 주어졌을 때 문장의 다음 단어를 예측하는 방법을 배웁니다. 이를 통해 모델은 사람의 글과 유사한 일관되고 유창한 텍스트를 생성할 수 있습니다. 이 큰 크기 덕분에 언어의 복잡한 패턴과 관계를 학습하고 다양한 애플리케이션을 위한 고품질 텍스트를 생성할 수 있습니다. 이것이 PaLM과 같은 모델을 "기본 모델"이라고 부르는 이유입니다.

LLM을 생성하려면 방대한 양의 데이터, 상당한 컴퓨팅 리소스 및 전문 기술이 필요합니다. LLM은 생성하는 데 많은 투자가 필요하기 때문에 특정 사용 사례가 아닌 광범위한 사용 사례를 대상으로 합니다. Vertex AI에서는 신속한 설계 및 모델 튜닝을 사용하여 보다 구체적인 작업 또는 지식 도메인에 대한 기반 모델을 사용자 지정할 수 있습니다.

Vertex AI PaLM API
[2023년 5월 10일에 출시된](https://colab.research.google.com/corgiredirector?site=https%3A%2F%2Fcloud.google.com%2Fvertex-ai%2Fdocs%2Fgenerative-ai%2Frelease-notes%23may_10_2023) Vertex AI PaLM API는 [PaLM 2](https://colab.research.google.com/corgiredirector?site=https%3A%2F%2Fai.google%2Fdiscover%2Fpalm2) 로 구동됩니다 .

Vertex AI PaLM API 사용
다음 방법을 사용하여 Vertex AI PaLM API와 상호작용할 수 있습니다.

[빠른 테스트 및 명령 생성을 위해 Generative AI Studio를](https://colab.research.google.com/corgiredirector?site=https%3A%2F%2Fcloud.google.com%2Fgenerative-ai-studio) 사용하십시오 .
Cloud Shell에서 cURL 명령을 사용합니다.
Jupyter 노트북에서 Python SDK 사용
이 노트북은 Python SDK를 사용하여 Vertex AI PaLM API를 호출하는 데 중점을 둡니다. [코드를 작성하지 않고 Generative AI Studio를 사용하는 방법에 대한 자세한 내용은 UI 지침으로 시작하기를](https://github.com/GoogleCloudPlatform/generative-ai/blob/main/language/intro_generative_ai_studio.md) 탐색할 수 있습니다.

자세한 내용은 [Vertex AI에 대한 생성 AI 지원 문서를](https://colab.research.google.com/corgiredirector?site=https%3A%2F%2Fcloud.google.com%2Fvertex-ai%2Fdocs%2Fgenerative-ai%2Flearn%2Foverview) 확인하세요 .

목표
이 자습서에서는 Python SDK와 함께 PaLM API를 사용하고 다양한 매개 변수를 탐색하는 방법을 배웁니다.

temperature노트북이 끝날 무렵에는 , top_k, 와 같은 생성 모델 매개변수의 다양한 뉘앙스 top_p와 각 매개변수가 결과에 미치는 영향을 이해할 수 있어야 합니다 .

수행되는 단계는 다음과 같습니다.

파이썬 SDK 설치
Vertex AI PaLM API 사용
텍스트 생성 모델text-bison@001
모델 매개변수 이해( temperature, max_output_token, top_k, top_p)
채팅 모델chat-bison@001
임베딩 모델textembedding-gecko@001
소송 비용
이 가이드에서는 청구 가능한 Google Cloud 구성요소를 사용합니다.

Vertex AI 생성 AI 스튜디오
[Vertex AI 가격 책정](https://colab.research.google.com/corgiredirector?site=https%3A%2F%2Fcloud.google.com%2Fvertex-ai%2Fpricing) 에 대해 알아보고 [가격 계산기를](https://colab.research.google.com/corgiredirector?site=https%3A%2F%2Fcloud.google.com%2Fproducts%2Fcalculator%2F) 사용하여 예상 사용량을 기반으로 비용 추정치를 생성합니다.

데이터 거버넌스 및 보안
자세한 내용은 Google Cloud의 [데이터 거버넌스 및 생성 AI](https://colab.research.google.com/corgiredirector?site=https%3A%2F%2Fcloud.google.com%2Fvertex-ai%2Fdocs%2Fgenerative-ai%2Fdata-governance) 문서를 참조하세요 .

책임감 있는 AI
대규모 언어 모델(LLM)은 언어를 번역하고, 텍스트를 요약하고, 창의적 글쓰기를 생성하고, 코드를 생성하고, 챗봇 및 가상 도우미를 강화하고, 검색 엔진 및 추천 시스템을 보완할 수 있습니다. 동시에 초기 단계 기술로서 진화하는 기능과 용도는 오용, 오용 및 의도하지 않거나 예측하지 못한 결과의 가능성을 만듭니다. 대규모 언어 모델은 공격적이거나 무감각하거나 사실과 다른 텍스트를 포함하여 예상하지 못한 출력을 생성할 수 있습니다.

게다가 LLM의 놀라운 다재다능함은 LLM이 생성할 수 있는 의도하지 않거나 예측하지 못한 출력의 종류를 정확히 예측하기 어렵게 만드는 요인이기도 합니다. 이러한 위험과 복잡성을 감안할 때 PaLM API는 [Google의 AI 원칙을](https://colab.research.google.com/corgiredirector?site=https%3A%2F%2Fai.google%2Fprinciples%2F) 염두에 두고 설계되었습니다. 그러나 개발자가 모델을 이해하고 테스트하여 안전하고 책임감 있게 배포하는 것이 중요합니다. 개발자를 지원하기 위해 Generative AI Studio에는 콘텐츠 필터링이 내장되어 있으며 PaLM API에는 고객이 Google의 안전 필터를 테스트하고 사용 사례 및 비즈니스에 적합한 신뢰 임계값을 정의하는 데 도움이 되는 안전 속성 점수가 있습니다. 자세한 내용은 [안전 필터 및 속성](https://colab.research.google.com/corgiredirector?site=https%3A%2F%2Fcloud.google.com%2Fvertex-ai%2Fdocs%2Fgenerative-ai%2Flearn%2Fresponsible-ai%23safety_filters_and_attributes) 섹션을 참조하십시오 .

PaLM API가 고객의 고유한 사용 사례 및 컨텍스트에 통합되면 책임 있는 추가 AI 고려 사항 및 [PaLM 제한 사항을](https://colab.research.google.com/corgiredirector?site=https%3A%2F%2Fcloud.google.com%2Fvertex-ai%2Fdocs%2Fgenerative-ai%2Flearn%2Fresponsible-ai%23palm_limitations) 고려해야 할 수 있습니다. [고객이 공정성, 해석 가능성, 개인 정보 보호 및 보안 권장 사례를](https://colab.research.google.com/corgiredirector?site=https%3A%2F%2Fai.google%2Fresponsibilities%2Fresponsible-ai-practices%2F) 활용하도록 권장합니다 .

시작하기
Vertex AI SDK 설치
[ ]
!pip install google-cloud-aiplatform --upgrade --user
요구사항이 이미 충족됨: /root/.local/lib/python3.10/site-packages(1.29.0)의 google-cloud-aiplatform
요구사항이 이미 충족됨: google-api-core[grpc]!=2.0.*,!=2.1.*,!=2.2.*,!=2.3.*,!=2.4.*,!=2.5.*,!= 2.6.*,!=2.7.*,<3.0.0dev,>=1.32.0 in /usr/local/lib/python3.10/dist-packages (from google-cloud-aiplatform) (2.11.1)
요구사항이 이미 충족됨: proto-plus<2.0.0dev,>=1.22.0 in /usr/local/lib/python3.10/dist-packages (from google-cloud-aiplatform) (1.22.3)
요구 사항이 이미 충족됨: protobuf!=3.20.0,!=3.20.1,!=4.21.0,!=4.21.1,!=4.21.2,!=4.21.3,!=4.21.4,!=4.21 .5,<5.0.0dev,>=3.19.5 in /usr/local/lib/python3.10/dist-packages (from google-cloud-aiplatform) (3.20.3)
요구사항이 이미 충족됨: packaging>=14.3 in /usr/local/lib/python3.10/dist-packages (from google-cloud-aiplatform) (23.1)
요구사항이 이미 충족됨: /usr/local/lib/python3.10/dist-packages의 google-cloud-storage<3.0.0dev,>=1.32.0(google-cloud-aiplatform에서)(2.8.0)
요구사항이 이미 충족됨: /usr/local/lib/python3.10/dist-packages의 google-cloud-bigquery<4.0.0dev,>=1.15.0(google-cloud-aiplatform에서)(3.10.0)
요구사항이 이미 충족됨: /root/.local/lib/python3.10/site-packages의 google-cloud-resource-manager<3.0.0dev,>=1.3.3(google-cloud-aiplatform에서)(1.10.3)
요구 사항이 이미 충족됨: /root/.local/lib/python3.10/site-packages의 shapely<2.0.0(google-cloud-aiplatform에서)(1.8.5.post1)
요구사항이 이미 충족됨: googleapis-common-protos<2.0.dev0,>=1.56.2 in /usr/local/lib/python3.10/dist-packages (from google-api-core[grpc]!=2.0.*, !=2.1.*,!=2.2.*,!=2.3.*,!=2.4.*,!=2.5.*,!=2.6.*,!=2.7.*,<3.0.0dev,>=1.32 .0->google-cloud-aiplatform) (1.59.1)
요구사항이 이미 충족됨: /usr/local/lib/python3.10/dist-packages의 google-auth<3.0.dev0,>=2.14.1(google-api-core[grpc]!=2.0.*,!=에서) 2.1.*,!=2.2.*,!=2.3.*,!=2.4.*,!=2.5.*,!=2.6.*,!=2.7.*,<3.0.0dev,>=1.32.0 ->google-cloud-aiplatform) (2.17.3)
요구사항이 이미 충족됨: /usr/local/lib/python3.10/dist-packages의 requests<3.0.0.dev0,>=2.18.0(google-api-core[grpc]!=2.0.*,!=에서) 2.1.*,!=2.2.*,!=2.3.*,!=2.4.*,!=2.5.*,!=2.6.*,!=2.7.*,<3.0.0dev,>=1.32.0 ->google-cloud-aiplatform) (2.27.1)
요구사항이 이미 충족됨: grpcio<2.0dev,>=1.33.2 in /usr/local/lib/python3.10/dist-packages (from google-api-core[grpc]!=2.0.*,!=2.1.* ,!=2.2.*,!=2.3.*,!=2.4.*,!=2.5.*,!=2.6.*,!=2.7.*,<3.0.0dev,>=1.32.0->구글 -클라우드-aiplatform) (1.56.2)
요구사항이 이미 충족됨: grpcio-status<2.0.dev0,>=1.33.2 in /usr/local/lib/python3.10/dist-packages (from google-api-core[grpc]!=2.0.*,!= 2.1.*,!=2.2.*,!=2.3.*,!=2.4.*,!=2.5.*,!=2.6.*,!=2.7.*,<3.0.0dev,>=1.32.0 ->google-cloud-aiplatform) (1.48.2)
요구사항이 이미 충족됨: /usr/local/lib/python3.10/dist-packages의 google-cloud-core<3.0.0dev,>=1.6.0(google-cloud-bigquery<4.0.0dev,>=1.15. 0->google-cloud-aiplatform) (2.3.3)
요구사항이 이미 충족됨: /usr/local/lib/python3.10/dist-packages의 google-resumable-media<3.0dev,>=0.6.0(google-cloud-bigquery<4.0.0dev,>=1.15.0에서) ->google-cloud-aiplatform) (2.5.0)
요구사항이 이미 충족됨: python-dateutil<3.0dev,>=2.7.2 in /usr/local/lib/python3.10/dist-packages (from google-cloud-bigquery<4.0.0dev,>=1.15.0-> google-cloud-aiplatform) (2.8.2)
요구사항이 이미 충족됨: grpc-google-iam-v1<1.0.0dev,>=0.12.4 in /usr/local/lib/python3.10/dist-packages (from google-cloud-resource-manager<3.0.0dev, >=1.3.3->google-cloud-aiplatform) (0.12.6)
요구사항이 이미 충족됨: cachetools<6.0,>=2.0.0 in /usr/local/lib/python3.10/dist-packages (from google-auth<3.0.dev0,>=2.14.1->google-api-core [grpc]!=2.0.*,!=2.1.*,!=2.2.*,!=2.3.*,!=2.4.*,!=2.5.*,!=2.6.*,!=2.7.* ,<3.0.0dev,>=1.32.0->google-cloud-aiplatform) (5.3.1)
요구 사항이 이미 충족됨: /usr/local/lib/python3.10/dist-packages의 pyasn1-modules>=0.2.1(google-auth<3.0.dev0,>=2.14.1->google-api-core에서[ grpc]!=2.0.*,!=2.1.*,!=2.2.*,!=2.3.*,!=2.4.*,!=2.5.*,!=2.6.*,!=2.7.*, <3.0.0dev,>=1.32.0->google-cloud-aiplatform) (0.3.0)
요구 사항이 이미 충족됨: /usr/local/lib/python3.10/dist-packages에서 six>=1.9.0(google-auth<3.0.dev0,>=2.14.1->google-api-core[grpc]에서) !=2.0.*,!=2.1.*,!=2.2.*,!=2.3.*,!=2.4.*,!=2.5.*,!=2.6.*,!=2.7.*,<3.0 .0dev,>=1.32.0->google-cloud-aiplatform) (1.16.0)
요구사항이 이미 충족됨: /usr/local/lib/python3.10/dist-packages의 rsa<5,>=3.1.4(google-auth<3.0.dev0,>=2.14.1->google-api-core에서) [grpc]!=2.0.*,!=2.1.*,!=2.2.*,!=2.3.*,!=2.4.*,!=2.5.*,!=2.6.*,!=2.7.* ,<3.0.0dev,>=1.32.0->google-cloud-aiplatform) (4.9)
요구사항이 이미 충족됨: /usr/local/lib/python3.10/dist-packages의 google-crc32c<2.0dev,>=1.0(google-resumable-media<3.0dev,>=0.6.0->google-cloud에서) -bigquery<4.0.0dev,>=1.15.0->google-cloud-aiplatform) (1.5.0)
요구사항이 이미 충족됨: /usr/local/lib/python3.10/dist-packages의 urllib3<1.27,>=1.21.1(requests<3.0.0.dev0,>=2.18.0->google-api-core에서) [grpc]!=2.0.*,!=2.1.*,!=2.2.*,!=2.3.*,!=2.4.*,!=2.5.*,!=2.6.*,!=2.7.* ,<3.0.0dev,>=1.32.0->google-cloud-aiplatform) (1.26.16)
요구 사항이 이미 충족됨: certifi>=2017.4.17 in /usr/local/lib/python3.10/dist-packages (from requests<3.0.0.dev0,>=2.18.0->google-api-core[grpc] !=2.0.*,!=2.1.*,!=2.2.*,!=2.3.*,!=2.4.*,!=2.5.*,!=2.6.*,!=2.7.*,<3.0 .0dev,>=1.32.0->google-cloud-aiplatform) (2023.7.22)
요구사항이 이미 충족됨: charset-normalizer~=2.0.0 in /usr/local/lib/python3.10/dist-packages (from requests<3.0.0.dev0,>=2.18.0->google-api-core[ grpc]!=2.0.*,!=2.1.*,!=2.2.*,!=2.3.*,!=2.4.*,!=2.5.*,!=2.6.*,!=2.7.*, <3.0.0dev,>=1.32.0->google-cloud-aiplatform) (2.0.12)
요구 사항이 이미 충족됨: /usr/local/lib/python3.10/dist-packages의 idna<4,>=2.5(requests<3.0.0.dev0,>=2.18.0->google-api-core[grpc에서) ]!=2.0.*,!=2.1.*,!=2.2.*,!=2.3.*,!=2.4.*,!=2.5.*,!=2.6.*,!=2.7.*,< 3.0.0dev,>=1.32.0->google-cloud-aiplatform) (3.4)
요구 사항이 이미 충족됨: /usr/local/lib/python3.10/dist-packages의 pyasn1<0.6.0,>=0.4.6(pyasn1-modules>=0.2.1->google-auth<3.0.dev0, >=2.14.1->google-api-core[grpc]!=2.0.*,!=2.1.*,!=2.2.*,!=2.3.*,!=2.4.*,!=2.5.* ,!=2.6.*,!=2.7.*,<3.0.0dev,>=1.32.0->google-cloud-aiplatform) (0.5.0)
Colab에만 해당: 다음 셀의 주석을 제거하여 커널을 다시 시작하거나 버튼을 사용하여 커널을 다시 시작합니다. Vertex AI Workbench의 경우 상단의 버튼을 사용하여 터미널을 다시 시작할 수 있습니다.

[ ]
# # Automatically restart kernel after installs so that your environment can access the new packages
# import IPython

# app = IPython.Application.instance()
# app.kernel.do_shutdown(True)
노트북 환경 인증
Colab을 사용하여 이 노트북을 실행하는 경우 아래 셀의 주석을 해제하고 계속 진행하세요.
Vertex AI Workbench를 사용하는 경우 [여기에서](https://github.com/GoogleCloudPlatform/generative-ai/tree/main/setup-env) 설정 지침을 확인하십시오 .
[ ]
# from google.colab import auth
# auth.authenticate_user()
Vertex AI PaLM API 모델
Vertex AI PaLM API를 사용하면 PaLM이라는 Google의 대규모 언어 모델(LLM) 인스턴스를 테스트, 맞춤설정 및 배포할 수 있으므로 애플리케이션에서 PaLM의 기능을 활용할 수 있습니다.

모델 명명 체계
기초 모델 이름에는 사용 사례, 모델 크기 및 버전 번호의 세 가지 구성 요소가 있습니다. 명명 규칙은 다음과 같은 형식입니다.
<use case>-<model size>@<version number>

예를 들어 text-bison@001은 Bison 텍스트 모델 버전 001을 나타냅니다.

모델 크기는 다음과 같습니다.

Bison : 성능과 비용면에서 최고의 가치.
Gecko : 간단한 작업을 위한 가장 작고 저렴한 모델.
사용 가능한 모델
Vertex AI PaLM API는 현재 세 가지 모델을 지원합니다.

text-bison@001: 자연어 지시를 따르도록 미세 조정되어 다양한 언어 작업에 적합합니다.
chat-bison@001: 챗봇 구축과 같은 다단계 대화 사용 사례에 맞게 미세 조정되었습니다.
textembedding-gecko@001: 텍스트 입력에 대한 모델 임베딩을 반환합니다.
[Generative AI Studio 설명서에서](https://colab.research.google.com/corgiredirector?site=https%3A%2F%2Fcloud.google.com%2Fvertex-ai%2Fdocs%2Fgenerative-ai%2Flearn%2Fmodels%23foundation_models) 이러한 기본 모델의 속성에 대한 자세한 정보를 찾을 수 있습니다 .

라이브러리 가져오기
Colab에만 해당: 다음 셀의 주석 처리를 제거하여 Vertex AI SDK를 초기화합니다. Vertex AI Workbench의 경우 이를 실행할 필요가 없습니다.

[ ]
# import vertexai

# PROJECT_ID = "[your-project-id]"  # @param {type:"string"}
# vertexai.init(project=PROJECT_ID, location="us-central1")
[ ]
import pandas as pd
import seaborn as sns
from IPython.display import Markdown, display
from sklearn.metrics.pairwise import cosine_similarity
from vertexai.language_models import TextGenerationModel, \
                                     TextEmbeddingModel, \
                                     ChatModel, \
                                     InputOutputTextPair

텍스트 생성text-bison@001
이 노트북에서 사용할 PaLM API의 텍스트 생성 모델은 text-bison@001. 자연어 지침을 따르도록 미세 조정되었으며 다음과 같은 다양한 언어 작업에 적합합니다.

분류
감정 분석
엔티티 추출
추출 질문 답변
요약
다른 스타일로 텍스트 다시 쓰기
광고 카피 생성
개념 구상
개념 단순화
하중 모델
[ ]
generation_model = TextGenerationModel.from_pretrained("text-bison@001")
신속한 디자인
프롬프트 디자인은 언어 모델에서 원하는 응답을 이끌어내는 프롬프트를 만드는 프로세스입니다. 프롬프트 디자인은 비전문가가 최소한의 오버헤드로 모델의 출력을 제어할 수 있기 때문에 언어 모델 사용의 중요한 부분입니다. 프롬프트를 신중하게 만들어 모델을 조금씩 움직여 원하는 결과를 생성할 수 있습니다. 신속한 설계는 특정 사용 사례에 대해 LLM을 조정하여 실험하는 효율적인 방법이 될 수 있습니다. 반복적으로 프롬프트를 업데이트하고 모델의 응답을 평가하는 반복 프로세스를 프롬프트 엔지니어링이라고도 합니다.

헬로팜
첫 번째 프롬프트를 생성하고 텍스트 생성 모델로 보냅니다.

[ ]
prompt = "What is a large language model?"

response = generation_model.predict(prompt=prompt)

print(response.text)
자신의 프롬프트를 시도하십시오
의료 산업이 직면한 가장 큰 과제는 무엇입니까?
자동차 산업의 최신 개발은 무엇입니까?
소매 산업에서 가장 큰 기회는 무엇입니까?
(자신의 프롬프트를 시도하십시오!)
[ ]
prompt = """Create a numbered list of 10 items. Each item in the list should be a trend in the tech industry.

Each trend should be less than 5 words.""" # try your own prompt

response = generation_model.predict(prompt=prompt)

print(response.text)
프롬프트 템플릿
프롬프트 템플릿은 재사용할 수 있는 프롬프트를 구성하는 좋은 방법을 찾은 경우에 유용합니다. 이것은 또한 자유 형식 프롬프트의 제한이 없는 것을 제한하는 데 도움이 될 수 있습니다. 프롬프트 템플릿을 구현하는 방법에는 여러 가지가 있으며 아래는 f-문자열을 사용하는 한 가지 예입니다.

[ ]
my_industry = "tech" # try changing this to a different industry

response = generation_model.predict(
    prompt=f"""Create a numbered list of 10 items. Each item in the list should
    be a trend in the {my_industry} industry.

    Each trend should be less than 5 words."""
)

print(response.text)
에 대한 모델 매개변수text-bison@001
다음에 대한 매개변수를 사용하여 프롬프트에 응답하여 PaLM API가 작동하는 방식을 사용자 정의할 수 있습니다 text-bison@001.

temperature: 높을수록 "창의적인" 응답이 많음을 의미합니다.
max_output_tokens: 출력의 최대 토큰 수를 설정합니다.
top_p: 높을수록 누적 확률에 따라 더 많은 다음 토큰에서 가져올 것임을 의미합니다.
top_k: 높을수록 더 많은 가능한 다음 토큰에서 샘플링함을 의미합니다.
아래 섹션에서는 각 매개변수와 사용 방법에 대해 설명합니다.

매개 temperature변수(범위: 0.0 - 1.0, 기본값 0)
온도는 무엇입니까 ?
온도는 top_p 및 top_k가 적용될 때 발생하는 응답 생성 중 샘플링에 사용됩니다. 온도는 토큰 선택의 임의성 정도를 제어합니다.

온도는 응답에 어떤 영향을 줍니까 ?
더 낮은 온도는 보다 결정적이고 덜 제한적인 응답이 필요한 프롬프트에 적합합니다. 이에 비해 온도가 높을수록 더 "창의적"이거나 다양한 결과를 얻을 수 있습니다. 의 온도는 0결정론적입니다. 가장 높은 확률 응답이 항상 선택됩니다. 대부분의 사용 사례에서 온도를 0.2.

온도 값이 높을수록 희귀하거나 특이한 단어나 구를 생성할 가능성이 더 높은 탐색적 출력이 생성됩니다. 반대로 온도 값이 낮을수록 일반적이거나 예상되는 단어나 구를 생성할 가능성이 높아져 보다 보수적인 출력이 생성됩니다.

예:
예를 들어,

temperature = 0.0:

고양이는 소파에 앉아 밖에 있는 새들을 관찰했습니다.
고양이는 창턱에 앉아 햇볕을 쬐고 있었습니다.
temperature = 0.9:

고양이는 달 위에 앉아 별을 보며 야옹거렸다.
고양이는 치즈버거 위에 앉아 즐겁게 가르랑거렸다.
참고 : 온도 매개변수는 더 다양하고 흥미로운 텍스트를 생성하는 데 도움이 될 수 있지만 무의미하거나 부적절한 텍스트(예: 환각)를 생성할 가능성도 높일 수 있습니다. 따라서 원하는 결과를 고려하여 신중하게 사용하는 것이 중요합니다.

텍스트 모델의 매개변수 에 대한 자세한 내용은 [모델 매개변수 문서를](https://colab.research.google.com/corgiredirector?site=https%3A%2F%2Fcloud.google.com%2Fvertex-ai%2Fdocs%2Fgenerative-ai%2Flearn%2Fmodels%23text_model_parameters)temperature 참조하십시오 .

다음 셀을 여러 번 실행하면 temperature=0결정적이므로 항상 동일한 응답을 반환해야 합니다.

[ ]
temp_val = 0.0
prompt_temperature = "Complete the sentence: As I prepared the picture frame, I reached into my toolkit to fetch my:"

response = generation_model.predict(
    prompt=prompt_temperature,
    temperature=temp_val,
)

print(f"[temperature = {temp_val}]")
print(response.text)
다음 셀을 여러 번 실행하면 프롬프트가 위의 셀과 동일하더라도 더 높은 온도 값이 더 다양한 결과로 이어질 수 있으므로 다른 응답을 반환할 수 있습니다.

[ ]
temp_val = 1.0

response = generation_model.predict(
    prompt=prompt_temperature,
    temperature=temp_val,
)

print(f"[temperature = {temp_val}]")
print(response.text)
매개 max_output_tokens변수(범위: 1 - 1024, 기본값 128)
토큰
단일 토큰은 단어보다 작을 수 있습니다. 예를 들어 토큰은 약 4자입니다. 따라서 100개의 토큰은 대략 60-80개의 단어에 해당합니다. 모델에는 입력 및 출력 토큰에 대한 제한이 있으므로 토큰 크기를 알고 있어야 합니다.

max_output_tokens 란 무엇입니까 ?
max_output_tokens응답에서 생성할 수 있는 최대 토큰 수입니다.

max_output_tokens는 응답에 어떤 영향을 줍니까?
짧은 응답에는 낮은 값을 지정하고 긴 응답에는 높은 값을 지정하십시오. 토큰은 단어보다 작을 수 있습니다. 토큰은 약 4자입니다. 100 토큰은 대략 60-80 단어에 해당합니다.

텍스트 모델의 매개변수 에 대한 자세한 내용은 [모델 매개변수 문서를](https://colab.research.google.com/corgiredirector?site=https%3A%2F%2Fcloud.google.com%2Fvertex-ai%2Fdocs%2Fgenerative-ai%2Flearn%2Fmodels%23text_model_parameters)max_output_tokens 참조하십시오 .

[ ]
max_output_tokens_val = 5

response = generation_model.predict(
    prompt="List ten ways that generative AI can help improve the online shopping experience for users",
    max_output_tokens=max_output_tokens_val,
)

print(f"[max_output_tokens = {max_output_tokens_val}]")
print(response.text)
[ ]
max_output_tokens_val = 500

response = generation_model.predict(
    prompt="List ten ways that generative AI can help improve the online shopping experience for users",
    max_output_tokens=max_output_tokens_val,
)

print(f"[max_output_tokens = {max_output_tokens_val}]")
print(response.text)
쉽게 읽을 수 있도록 Jupyter에서 Markdown을 렌더링할 수도 있습니다.

[ ]
display(Markdown(response.text))
매개 top_p변수(범위: 0.0 - 1.0, 기본값 0.95)
top_p 는 무엇입니까 ?
top_p누적 확률 컷오프를 기반으로 생성된 텍스트에서 다음 단어의 확률 분포를 조정하여 모델이 출력용 토큰을 선택하는 방법을 제어합니다. 특히 누적 확률이 주어진 컷오프 확률 p 를 초과하는 가장 작은 토큰 세트를 선택 하고 이 세트에서 균일하게 샘플링합니다.

예를 들어 토큰 A, B, C의 확률이 0.3, 0.2, 0.1이고 값이 top_p0.5라고 가정합니다. 이 경우 모델은 top_p의 누적 확률이 <= 0.5이기 때문에 A 또는 B를 다음 토큰(온도 사용)으로 선택하고 C를 고려하지 않습니다. 무작위 응답이 적으면 낮은 값을 지정하고 무작위 응답이 많으면 높은 값을 지정하십시오.

top_p는 응답에 어떤 영향을 줍니까?
이 top_p매개변수는 생성된 텍스트의 다양성을 제어하는 ​​데 사용됩니다. 매개변수 값이 높을 top_p수록 더 "다양하고" "흥미로운" 출력이 생성되며 모델이 더 큰 가능성 풀에서 샘플링할 수 있습니다. 반대로 top_p매개변수 값이 낮을수록 더 예측 가능한 결과가 나왔고 모델은 더 작은 가능한 토큰 세트로 제한되었습니다.

예:
top_p = 0.1:

고양이는 매트 위에 앉았다.
고양이는 바닥에 앉았다.
top_p = 0.9:

고양이는 창턱에 앉아 햇빛을 흡수했습니다.
고양이는 침대 가장자리에 앉아 밖에 있는 새들을 관찰했습니다.
텍스트 모델의 매개변수 에 대한 자세한 내용은 [모델 매개변수 문서를](https://colab.research.google.com/corgiredirector?site=https%3A%2F%2Fcloud.google.com%2Fvertex-ai%2Fdocs%2Fgenerative-ai%2Flearn%2Fmodels%23text_model_parameters)top_p 참조하십시오 .

[ ]
top_p_val = 0.0
prompt_top_p_example = (
    "Create a marketing campaign for jackets that involves blue elephants and avocados."
)

response = generation_model.predict(
    prompt=prompt_top_p_example, temperature=0.9, top_p=top_p_val
)

print(f"[top_p = {top_p_val}]")
print(response.text)
[ ]
top_p_val = 1.0

response = generation_model.predict(
    prompt=prompt_top_p_example, temperature=0.9, top_p=top_p_val
)

print(f"[top_p = {top_p_val}]")
print(response.text)
매개 top_k변수(범위: 0.0 - 40, 기본값 40)
top_k 는 무엇입니까 ?
top_k모델이 출력을 위해 토큰을 선택하는 방법을 변경합니다. 1의 A는 top_k선택된 토큰이 모델의 어휘에 있는 모든 토큰 중에서 가장 가능성이 높다는 것을 의미합니다(그리디 디코딩이라고도 함). 반대로 a top_k가 3이면 가장 가능성이 높은 상위 3개 토큰(온도 사용)에서 다음 토큰이 선택됨을 의미합니다. 각 토큰 선택 단계에서 top_k확률이 가장 높은 토큰이 샘플링됩니다. top_p그런 다음 온도 샘플링을 사용하여 선택한 최종 토큰을 기준으로 토큰을 추가로 필터링합니다 .

top_k는 응답에 어떤 영향을 줍니까?
무작위 응답이 적으면 낮은 값을 지정하고 무작위 응답이 많으면 높은 값을 지정하십시오.

텍스트 모델의 매개변수 에 대한 자세한 내용은 [모델 매개변수 문서를](https://colab.research.google.com/corgiredirector?site=https%3A%2F%2Fcloud.google.com%2Fvertex-ai%2Fdocs%2Fgenerative-ai%2Flearn%2Fmodels%23text_model_parameters)top_k 참조하십시오 .

[ ]
prompt_top_k_example = "Write a 2-day itinerary for France."
top_k_val = 1

response = generation_model.predict(
    prompt=prompt_top_k_example, max_output_tokens=300, temperature=0.9, top_k=top_k_val
)

print(f"[top_k = {top_k_val}]")
print(response.text)
[ ]
top_k_val = 40

response = generation_model.predict(
    prompt=prompt_top_k_example,
    max_output_tokens=300,
    temperature=0.9,
    top_k=top_k_val,
)

print(f"[top_k = {top_k_val}]")
print(response.text)
채팅 모델chat-bison@001
이 chat-bison@001모델을 사용하면 여러 차례에 걸쳐 자유로운 대화를 나눌 수 있습니다. 응용 프로그램은 이전에 대화에서 말한 내용을 추적합니다. 따라서 애플리케이션에서 대화를 사용하려는 경우 chat-bison@001다중 전환 대화 사용 사례에 맞게 미세 조정된 모델을 사용하십시오.

[ ]
chat_model = ChatModel.from_pretrained("chat-bison@001")

chat = chat_model.start_chat()

print(
    chat.send_message(
        """
Hello! Can you write a 300 word abstract for a research paper I need to write about the impact of AI on society?
"""
    )
)
아래와 같이 모델은 대화에서 이전에 말한 내용에 따라 응답해야 합니다.

[ ]
print(
    chat.send_message(
        """
Could you give me a catchy title for the paper?
"""
    )
)
SDK를 사용한 고급 채팅 모델
모델에 context및를 제공할 수도 있습니다 . examples그런 다음 모델은 제공된 컨텍스트와 예제를 기반으로 응답합니다. temperature, max_output_tokens, top_p및 를 사용할 수도 있습니다 top_k. 이 매개변수는 와 채팅을 시작할 때 사용해야 합니다 chat_model.start_chat().

[채팅 모델에 대한 자세한 내용은 채팅 모델 매개변수 문서를](https://colab.research.google.com/corgiredirector?site=https%3A%2F%2Fcloud.google.com%2Fvertex-ai%2Fdocs%2Fgenerative-ai%2Flearn%2Fmodels%23chat_model_parameters) 참조하십시오 .

[ ]
chat = chat_model.start_chat(
    context="My name is Ned. You are my personal assistant. My favorite movies are Lord of the Rings and Hobbit.",
    examples=[
        InputOutputTextPair(
            input_text="Who do you work for?",
            output_text="I work for Ned.",
        ),
        InputOutputTextPair(
            input_text="What do I like?",
            output_text="Ned likes watching movies.",
        ),
    ],
    temperature=0.3,
    max_output_tokens=200,
    top_p=0.8,
    top_k=40,
)
print(chat.send_message("Are my favorite movies based on a book series?"))
[ ]
print(chat.send_message("When where these books published?"))
임베딩 모델textembedding-gecko@001
텍스트 임베딩은 두 콘텐츠가 의미론적으로 유사할 경우 각각의 임베딩이 임베딩 벡터 공간에서 서로 가까이 위치하도록 콘텐츠의 조밀하고 종종 저차원 벡터 표현입니다. 이 표현은 다음과 같은 일반적인 NLP 작업을 해결하는 데 사용할 수 있습니다.

Semantic search : 의미론적 유사성에 따라 순위가 매겨진 텍스트를 검색합니다.
권장 사항 : 주어진 텍스트와 유사한 텍스트 속성을 가진 항목을 반환합니다.
분류 : 주어진 텍스트와 텍스트 속성이 유사한 항목의 클래스를 반환합니다.
클러스터링 : 텍스트 속성이 주어진 텍스트와 유사한 항목을 클러스터링합니다.
Outlier Detection : 텍스트 속성이 주어진 텍스트와 가장 관련이 적은 항목을 반환합니다.
자세한 내용은 [텍스트 임베딩 모델 문서를](https://colab.research.google.com/corgiredirector?site=https%3A%2F%2Fcloud.google.com%2Fvertex-ai%2Fdocs%2Fgenerative-ai%2Fembeddings%2Fget-text-embeddings) 참조하십시오 .

[ ]
embedding_model = TextEmbeddingModel.from_pretrained("textembedding-gecko@001")

embeddings = embedding_model.get_embeddings(["What is life?"])

for embedding in embeddings:
    vector = embedding.values
    print(f"Length = {len(vector)}")
    print(vector)
임베딩 및 Pandas DataFrames
텍스트가 DataFrame의 열에 저장된 경우 아래 예를 사용하여 임베딩을 사용하여 새 열을 만들 수 있습니다.

[ ]
text = [
    "i really enjoyed the movie last night",
    "so many amazing cinematic scenes yesterday",
    "had a great time writing my Python scripts a few days ago",
    "huge sense of relief when my .py script finally ran without error",
    "O Romeo, Romeo, wherefore art thou Romeo?",
]

df = pd.DataFrame(text, columns=["text"])
df
임베딩 모델이 있는 pandas의 [적용](https://colab.research.google.com/corgiredirector?site=https%3A%2F%2Fpandas.pydata.org%2Fdocs%2Freference%2Fapi%2Fpandas.DataFrame.apply.html)embeddings 기능을 사용하여 새 열을 만듭니다 .

[ ]
df["embeddings"] = [
    emb.values for emb in embedding_model.get_embeddings(df.text.values)
]
df
코사인 유사도를 이용한 텍스트 예제의 유사도 비교
텍스트를 임베딩으로 변환하여 유사성 점수를 계산할 수 있습니다. 유사성 점수를 계산하는 방법에는 여러 가지가 있으며 일반적인 기술 중 하나는 [코사인 유사성을](https://colab.research.google.com/corgiredirector?site=https%3A%2F%2Fen.wikipedia.org%2Fwiki%2FCosine_similarity) 사용하는 것입니다 .

위의 예에서 열의 두 문장은 영화를text 즐기는 것과 관련이 있고 나머지 두 문장은 코딩을 즐기는 것과 관련이 있습니다 . 코사인 유사성 점수는 의미적으로 관련된 문장 사이의 쌍대 비교를 할 때 더 높아야 하고(1.0에 가까움), 의미적으로 다른 문장 사이에서는 점수가 낮아야 합니다.

아래의 DataFrame 출력은 임베딩 간의 결과 코사인 유사성 점수를 보여줍니다.

[ ]
cos_sim_array = cosine_similarity(list(df.embeddings.values))

# display as DataFrame
df = pd.DataFrame(cos_sim_array, index=text, columns=text)
df
이를 이해하기 쉽게 하기 위해 히트맵을 사용할 수 있습니다. 당연히 텍스트는 동일할 때 가장 유사합니다(점수 1.0). 다음으로 높은 점수는 문장이 의미상 유사할 때입니다. 가장 낮은 점수는 문장의 의미가 상당히 다른 경우입니다.

[ ]
ax = sns.heatmap(df, annot=True, cmap="crest")
ax.xaxis.tick_top()
ax.set_xticklabels(text, rotation=90)개요
LLM이란 무엇입니까?
대규모 언어 모델(LLM)은 대규모 텍스트 데이터 세트에서 훈련된 딥 러닝 모델입니다. LLM은 언어를 번역하고, 텍스트를 요약하고, 창의적 글쓰기를 생성하고, 코드를 생성하고, 챗봇과 가상 도우미를 강화하고, 검색 엔진과 추천 시스템을 보완할 수 있습니다.

손바닥
이전 모델인 [PaLM에](https://colab.research.google.com/corgiredirector?site=https%3A%2F%2Fai.googleblog.com%2F2022%2F04%2Fpathways-language-model-palm-scaling-to.html) 이어 [PaLM 2](https://colab.research.google.com/corgiredirector?site=https%3A%2F%2Fai.google%2Fdiscover%2Fpalm2) 는 Google의 기계 학습 및 책임 있는 AI에 대한 획기적인 연구 유산을 기반으로 하는 Google의 차세대 대규모 언어 모델입니다. PaLM 2는 구축 방식으로 인해 고급 추론, 번역 및 코드 생성과 같은 작업에서 탁월합니다.

PaLM 2는 코드 및 수학, 분류 및 질문 답변, 번역 및 다국어 숙련도, 자연어 생성 등 고급 추론 작업에서 PaLM을 포함한 이전의 최신 LLM보다 뛰어납니다 [. ](https://colab.research.google.com/corgiredirector?site=https%3A%2F%2Fai.google%2Fstatic%2Fdocuments%2Fpalm2techreport.pdf)컴퓨팅 최적화 확장, 개선된 데이터 세트 혼합 및 모델 아키텍처 개선을 결합하여 구축된 방식으로 인해 이러한 작업을 수행할 수 있습니다.

PaLM 2는 책임감 있는 AI 구축 및 배포에 대한 Google의 접근 방식을 기반으로 합니다. 연구 및 제품 내 응용 프로그램의 잠재적인 피해와 편향, 기능 및 다운스트림 사용에 대해 엄격하게 평가되었습니다. Med-PaLM 2 및 Sec-PaLM과 같은 다른 최첨단 모델에서 사용되고 있으며 Bard 및 PaLM API와 같은 Google의 생성 AI 기능 및 도구를 지원하고 있습니다.

PaLM은 특정 작업 없이 비지도 학습 방식을 사용하여 광범위한 텍스트 데이터에 대해 사전 훈련됩니다. 이 사전 훈련 과정에서 PaLM은 이전 단어가 주어졌을 때 문장의 다음 단어를 예측하는 방법을 배웁니다. 이를 통해 모델은 사람의 글과 유사한 일관되고 유창한 텍스트를 생성할 수 있습니다. 이 큰 크기 덕분에 언어의 복잡한 패턴과 관계를 학습하고 다양한 애플리케이션을 위한 고품질 텍스트를 생성할 수 있습니다. 이것이 PaLM과 같은 모델을 "기본 모델"이라고 부르는 이유입니다.

LLM을 생성하려면 방대한 양의 데이터, 상당한 컴퓨팅 리소스 및 전문 기술이 필요합니다. LLM은 생성하는 데 많은 투자가 필요하기 때문에 특정 사용 사례가 아닌 광범위한 사용 사례를 대상으로 합니다. Vertex AI에서는 신속한 설계 및 모델 튜닝을 사용하여 보다 구체적인 작업 또는 지식 도메인에 대한 기반 모델을 사용자 지정할 수 있습니다.

Vertex AI PaLM API
[2023년 5월 10일에 출시된](https://colab.research.google.com/corgiredirector?site=https%3A%2F%2Fcloud.google.com%2Fvertex-ai%2Fdocs%2Fgenerative-ai%2Frelease-notes%23may_10_2023) Vertex AI PaLM API는 [PaLM 2](https://colab.research.google.com/corgiredirector?site=https%3A%2F%2Fai.google%2Fdiscover%2Fpalm2) 로 구동됩니다 .

Vertex AI PaLM API 사용
다음 방법을 사용하여 Vertex AI PaLM API와 상호작용할 수 있습니다.

[빠른 테스트 및 명령 생성을 위해 Generative AI Studio를](https://colab.research.google.com/corgiredirector?site=https%3A%2F%2Fcloud.google.com%2Fgenerative-ai-studio) 사용하십시오 .
Cloud Shell에서 cURL 명령을 사용합니다.
Jupyter 노트북에서 Python SDK 사용
이 노트북은 Python SDK를 사용하여 Vertex AI PaLM API를 호출하는 데 중점을 둡니다. [코드를 작성하지 않고 Generative AI Studio를 사용하는 방법에 대한 자세한 내용은 UI 지침으로 시작하기를](https://github.com/GoogleCloudPlatform/generative-ai/blob/main/language/intro_generative_ai_studio.md) 탐색할 수 있습니다.

자세한 내용은 [Vertex AI에 대한 생성 AI 지원 문서를](https://colab.research.google.com/corgiredirector?site=https%3A%2F%2Fcloud.google.com%2Fvertex-ai%2Fdocs%2Fgenerative-ai%2Flearn%2Foverview) 확인하세요 .

목표
이 자습서에서는 Python SDK와 함께 PaLM API를 사용하고 다양한 매개 변수를 탐색하는 방법을 배웁니다.

temperature노트북이 끝날 무렵에는 , top_k, 와 같은 생성 모델 매개변수의 다양한 뉘앙스 top_p와 각 매개변수가 결과에 미치는 영향을 이해할 수 있어야 합니다 .

수행되는 단계는 다음과 같습니다.

파이썬 SDK 설치
Vertex AI PaLM API 사용
텍스트 생성 모델text-bison@001
모델 매개변수 이해( temperature, max_output_token, top_k, top_p)
채팅 모델chat-bison@001
임베딩 모델textembedding-gecko@001
소송 비용
이 가이드에서는 청구 가능한 Google Cloud 구성요소를 사용합니다.

Vertex AI 생성 AI 스튜디오
[Vertex AI 가격 책정](https://colab.research.google.com/corgiredirector?site=https%3A%2F%2Fcloud.google.com%2Fvertex-ai%2Fpricing) 에 대해 알아보고 [가격 계산기를](https://colab.research.google.com/corgiredirector?site=https%3A%2F%2Fcloud.google.com%2Fproducts%2Fcalculator%2F) 사용하여 예상 사용량을 기반으로 비용 추정치를 생성합니다.

데이터 거버넌스 및 보안
자세한 내용은 Google Cloud의 [데이터 거버넌스 및 생성 AI](https://colab.research.google.com/corgiredirector?site=https%3A%2F%2Fcloud.google.com%2Fvertex-ai%2Fdocs%2Fgenerative-ai%2Fdata-governance) 문서를 참조하세요 .

책임감 있는 AI
대규모 언어 모델(LLM)은 언어를 번역하고, 텍스트를 요약하고, 창의적 글쓰기를 생성하고, 코드를 생성하고, 챗봇 및 가상 도우미를 강화하고, 검색 엔진 및 추천 시스템을 보완할 수 있습니다. 동시에 초기 단계 기술로서 진화하는 기능과 용도는 오용, 오용 및 의도하지 않거나 예측하지 못한 결과의 가능성을 만듭니다. 대규모 언어 모델은 공격적이거나 무감각하거나 사실과 다른 텍스트를 포함하여 예상하지 못한 출력을 생성할 수 있습니다.

게다가 LLM의 놀라운 다재다능함은 LLM이 생성할 수 있는 의도하지 않거나 예측하지 못한 출력의 종류를 정확히 예측하기 어렵게 만드는 요인이기도 합니다. 이러한 위험과 복잡성을 감안할 때 PaLM API는 [Google의 AI 원칙을](https://colab.research.google.com/corgiredirector?site=https%3A%2F%2Fai.google%2Fprinciples%2F) 염두에 두고 설계되었습니다. 그러나 개발자가 모델을 이해하고 테스트하여 안전하고 책임감 있게 배포하는 것이 중요합니다. 개발자를 지원하기 위해 Generative AI Studio에는 콘텐츠 필터링이 내장되어 있으며 PaLM API에는 고객이 Google의 안전 필터를 테스트하고 사용 사례 및 비즈니스에 적합한 신뢰 임계값을 정의하는 데 도움이 되는 안전 속성 점수가 있습니다. 자세한 내용은 [안전 필터 및 속성](https://colab.research.google.com/corgiredirector?site=https%3A%2F%2Fcloud.google.com%2Fvertex-ai%2Fdocs%2Fgenerative-ai%2Flearn%2Fresponsible-ai%23safety_filters_and_attributes) 섹션을 참조하십시오 .

PaLM API가 고객의 고유한 사용 사례 및 컨텍스트에 통합되면 책임 있는 추가 AI 고려 사항 및 [PaLM 제한 사항을](https://colab.research.google.com/corgiredirector?site=https%3A%2F%2Fcloud.google.com%2Fvertex-ai%2Fdocs%2Fgenerative-ai%2Flearn%2Fresponsible-ai%23palm_limitations) 고려해야 할 수 있습니다. [고객이 공정성, 해석 가능성, 개인 정보 보호 및 보안 권장 사례를](https://colab.research.google.com/corgiredirector?site=https%3A%2F%2Fai.google%2Fresponsibilities%2Fresponsible-ai-practices%2F) 활용하도록 권장합니다 .

시작하기
Vertex AI SDK 설치
[ ]
!pip install google-cloud-aiplatform --upgrade --user
요구사항이 이미 충족됨: /root/.local/lib/python3.10/site-packages(1.29.0)의 google-cloud-aiplatform
요구사항이 이미 충족됨: google-api-core[grpc]!=2.0.*,!=2.1.*,!=2.2.*,!=2.3.*,!=2.4.*,!=2.5.*,!= 2.6.*,!=2.7.*,<3.0.0dev,>=1.32.0 in /usr/local/lib/python3.10/dist-packages (from google-cloud-aiplatform) (2.11.1)
요구사항이 이미 충족됨: proto-plus<2.0.0dev,>=1.22.0 in /usr/local/lib/python3.10/dist-packages (from google-cloud-aiplatform) (1.22.3)
요구 사항이 이미 충족됨: protobuf!=3.20.0,!=3.20.1,!=4.21.0,!=4.21.1,!=4.21.2,!=4.21.3,!=4.21.4,!=4.21 .5,<5.0.0dev,>=3.19.5 in /usr/local/lib/python3.10/dist-packages (from google-cloud-aiplatform) (3.20.3)
요구사항이 이미 충족됨: packaging>=14.3 in /usr/local/lib/python3.10/dist-packages (from google-cloud-aiplatform) (23.1)
요구사항이 이미 충족됨: /usr/local/lib/python3.10/dist-packages의 google-cloud-storage<3.0.0dev,>=1.32.0(google-cloud-aiplatform에서)(2.8.0)
요구사항이 이미 충족됨: /usr/local/lib/python3.10/dist-packages의 google-cloud-bigquery<4.0.0dev,>=1.15.0(google-cloud-aiplatform에서)(3.10.0)
요구사항이 이미 충족됨: /root/.local/lib/python3.10/site-packages의 google-cloud-resource-manager<3.0.0dev,>=1.3.3(google-cloud-aiplatform에서)(1.10.3)
요구 사항이 이미 충족됨: /root/.local/lib/python3.10/site-packages의 shapely<2.0.0(google-cloud-aiplatform에서)(1.8.5.post1)
요구사항이 이미 충족됨: googleapis-common-protos<2.0.dev0,>=1.56.2 in /usr/local/lib/python3.10/dist-packages (from google-api-core[grpc]!=2.0.*, !=2.1.*,!=2.2.*,!=2.3.*,!=2.4.*,!=2.5.*,!=2.6.*,!=2.7.*,<3.0.0dev,>=1.32 .0->google-cloud-aiplatform) (1.59.1)
요구사항이 이미 충족됨: /usr/local/lib/python3.10/dist-packages의 google-auth<3.0.dev0,>=2.14.1(google-api-core[grpc]!=2.0.*,!=에서) 2.1.*,!=2.2.*,!=2.3.*,!=2.4.*,!=2.5.*,!=2.6.*,!=2.7.*,<3.0.0dev,>=1.32.0 ->google-cloud-aiplatform) (2.17.3)
요구사항이 이미 충족됨: /usr/local/lib/python3.10/dist-packages의 requests<3.0.0.dev0,>=2.18.0(google-api-core[grpc]!=2.0.*,!=에서) 2.1.*,!=2.2.*,!=2.3.*,!=2.4.*,!=2.5.*,!=2.6.*,!=2.7.*,<3.0.0dev,>=1.32.0 ->google-cloud-aiplatform) (2.27.1)
요구사항이 이미 충족됨: grpcio<2.0dev,>=1.33.2 in /usr/local/lib/python3.10/dist-packages (from google-api-core[grpc]!=2.0.*,!=2.1.* ,!=2.2.*,!=2.3.*,!=2.4.*,!=2.5.*,!=2.6.*,!=2.7.*,<3.0.0dev,>=1.32.0->구글 -클라우드-aiplatform) (1.56.2)
요구사항이 이미 충족됨: grpcio-status<2.0.dev0,>=1.33.2 in /usr/local/lib/python3.10/dist-packages (from google-api-core[grpc]!=2.0.*,!= 2.1.*,!=2.2.*,!=2.3.*,!=2.4.*,!=2.5.*,!=2.6.*,!=2.7.*,<3.0.0dev,>=1.32.0 ->google-cloud-aiplatform) (1.48.2)
요구사항이 이미 충족됨: /usr/local/lib/python3.10/dist-packages의 google-cloud-core<3.0.0dev,>=1.6.0(google-cloud-bigquery<4.0.0dev,>=1.15. 0->google-cloud-aiplatform) (2.3.3)
요구사항이 이미 충족됨: /usr/local/lib/python3.10/dist-packages의 google-resumable-media<3.0dev,>=0.6.0(google-cloud-bigquery<4.0.0dev,>=1.15.0에서) ->google-cloud-aiplatform) (2.5.0)
요구사항이 이미 충족됨: python-dateutil<3.0dev,>=2.7.2 in /usr/local/lib/python3.10/dist-packages (from google-cloud-bigquery<4.0.0dev,>=1.15.0-> google-cloud-aiplatform) (2.8.2)
요구사항이 이미 충족됨: grpc-google-iam-v1<1.0.0dev,>=0.12.4 in /usr/local/lib/python3.10/dist-packages (from google-cloud-resource-manager<3.0.0dev, >=1.3.3->google-cloud-aiplatform) (0.12.6)
요구사항이 이미 충족됨: cachetools<6.0,>=2.0.0 in /usr/local/lib/python3.10/dist-packages (from google-auth<3.0.dev0,>=2.14.1->google-api-core [grpc]!=2.0.*,!=2.1.*,!=2.2.*,!=2.3.*,!=2.4.*,!=2.5.*,!=2.6.*,!=2.7.* ,<3.0.0dev,>=1.32.0->google-cloud-aiplatform) (5.3.1)
요구 사항이 이미 충족됨: /usr/local/lib/python3.10/dist-packages의 pyasn1-modules>=0.2.1(google-auth<3.0.dev0,>=2.14.1->google-api-core에서[ grpc]!=2.0.*,!=2.1.*,!=2.2.*,!=2.3.*,!=2.4.*,!=2.5.*,!=2.6.*,!=2.7.*, <3.0.0dev,>=1.32.0->google-cloud-aiplatform) (0.3.0)
요구 사항이 이미 충족됨: /usr/local/lib/python3.10/dist-packages에서 six>=1.9.0(google-auth<3.0.dev0,>=2.14.1->google-api-core[grpc]에서) !=2.0.*,!=2.1.*,!=2.2.*,!=2.3.*,!=2.4.*,!=2.5.*,!=2.6.*,!=2.7.*,<3.0 .0dev,>=1.32.0->google-cloud-aiplatform) (1.16.0)
요구사항이 이미 충족됨: /usr/local/lib/python3.10/dist-packages의 rsa<5,>=3.1.4(google-auth<3.0.dev0,>=2.14.1->google-api-core에서) [grpc]!=2.0.*,!=2.1.*,!=2.2.*,!=2.3.*,!=2.4.*,!=2.5.*,!=2.6.*,!=2.7.* ,<3.0.0dev,>=1.32.0->google-cloud-aiplatform) (4.9)
요구사항이 이미 충족됨: /usr/local/lib/python3.10/dist-packages의 google-crc32c<2.0dev,>=1.0(google-resumable-media<3.0dev,>=0.6.0->google-cloud에서) -bigquery<4.0.0dev,>=1.15.0->google-cloud-aiplatform) (1.5.0)
요구사항이 이미 충족됨: /usr/local/lib/python3.10/dist-packages의 urllib3<1.27,>=1.21.1(requests<3.0.0.dev0,>=2.18.0->google-api-core에서) [grpc]!=2.0.*,!=2.1.*,!=2.2.*,!=2.3.*,!=2.4.*,!=2.5.*,!=2.6.*,!=2.7.* ,<3.0.0dev,>=1.32.0->google-cloud-aiplatform) (1.26.16)
요구 사항이 이미 충족됨: certifi>=2017.4.17 in /usr/local/lib/python3.10/dist-packages (from requests<3.0.0.dev0,>=2.18.0->google-api-core[grpc] !=2.0.*,!=2.1.*,!=2.2.*,!=2.3.*,!=2.4.*,!=2.5.*,!=2.6.*,!=2.7.*,<3.0 .0dev,>=1.32.0->google-cloud-aiplatform) (2023.7.22)
요구사항이 이미 충족됨: charset-normalizer~=2.0.0 in /usr/local/lib/python3.10/dist-packages (from requests<3.0.0.dev0,>=2.18.0->google-api-core[ grpc]!=2.0.*,!=2.1.*,!=2.2.*,!=2.3.*,!=2.4.*,!=2.5.*,!=2.6.*,!=2.7.*, <3.0.0dev,>=1.32.0->google-cloud-aiplatform) (2.0.12)
요구 사항이 이미 충족됨: /usr/local/lib/python3.10/dist-packages의 idna<4,>=2.5(requests<3.0.0.dev0,>=2.18.0->google-api-core[grpc에서) ]!=2.0.*,!=2.1.*,!=2.2.*,!=2.3.*,!=2.4.*,!=2.5.*,!=2.6.*,!=2.7.*,< 3.0.0dev,>=1.32.0->google-cloud-aiplatform) (3.4)
요구 사항이 이미 충족됨: /usr/local/lib/python3.10/dist-packages의 pyasn1<0.6.0,>=0.4.6(pyasn1-modules>=0.2.1->google-auth<3.0.dev0, >=2.14.1->google-api-core[grpc]!=2.0.*,!=2.1.*,!=2.2.*,!=2.3.*,!=2.4.*,!=2.5.* ,!=2.6.*,!=2.7.*,<3.0.0dev,>=1.32.0->google-cloud-aiplatform) (0.5.0)
Colab에만 해당: 다음 셀의 주석을 제거하여 커널을 다시 시작하거나 버튼을 사용하여 커널을 다시 시작합니다. Vertex AI Workbench의 경우 상단의 버튼을 사용하여 터미널을 다시 시작할 수 있습니다.

[ ]
# # Automatically restart kernel after installs so that your environment can access the new packages
# import IPython

# app = IPython.Application.instance()
# app.kernel.do_shutdown(True)
노트북 환경 인증
Colab을 사용하여 이 노트북을 실행하는 경우 아래 셀의 주석을 해제하고 계속 진행하세요.
Vertex AI Workbench를 사용하는 경우 [여기에서](https://github.com/GoogleCloudPlatform/generative-ai/tree/main/setup-env) 설정 지침을 확인하십시오 .
[ ]
# from google.colab import auth
# auth.authenticate_user()
Vertex AI PaLM API 모델
Vertex AI PaLM API를 사용하면 PaLM이라는 Google의 대규모 언어 모델(LLM) 인스턴스를 테스트, 맞춤설정 및 배포할 수 있으므로 애플리케이션에서 PaLM의 기능을 활용할 수 있습니다.

모델 명명 체계
기초 모델 이름에는 사용 사례, 모델 크기 및 버전 번호의 세 가지 구성 요소가 있습니다. 명명 규칙은 다음과 같은 형식입니다.
<use case>-<model size>@<version number>

예를 들어 text-bison@001은 Bison 텍스트 모델 버전 001을 나타냅니다.

모델 크기는 다음과 같습니다.

Bison : 성능과 비용면에서 최고의 가치.
Gecko : 간단한 작업을 위한 가장 작고 저렴한 모델.
사용 가능한 모델
Vertex AI PaLM API는 현재 세 가지 모델을 지원합니다.

text-bison@001: 자연어 지시를 따르도록 미세 조정되어 다양한 언어 작업에 적합합니다.
chat-bison@001: 챗봇 구축과 같은 다단계 대화 사용 사례에 맞게 미세 조정되었습니다.
textembedding-gecko@001: 텍스트 입력에 대한 모델 임베딩을 반환합니다.
[Generative AI Studio 설명서에서](https://colab.research.google.com/corgiredirector?site=https%3A%2F%2Fcloud.google.com%2Fvertex-ai%2Fdocs%2Fgenerative-ai%2Flearn%2Fmodels%23foundation_models) 이러한 기본 모델의 속성에 대한 자세한 정보를 찾을 수 있습니다 .

라이브러리 가져오기
Colab에만 해당: 다음 셀의 주석 처리를 제거하여 Vertex AI SDK를 초기화합니다. Vertex AI Workbench의 경우 이를 실행할 필요가 없습니다.

[ ]
# import vertexai

# PROJECT_ID = "[your-project-id]"  # @param {type:"string"}
# vertexai.init(project=PROJECT_ID, location="us-central1")
[ ]
import pandas as pd
import seaborn as sns
from IPython.display import Markdown, display
from sklearn.metrics.pairwise import cosine_similarity
from vertexai.language_models import TextGenerationModel, \
                                     TextEmbeddingModel, \
                                     ChatModel, \
                                     InputOutputTextPair

텍스트 생성text-bison@001
이 노트북에서 사용할 PaLM API의 텍스트 생성 모델은 text-bison@001. 자연어 지침을 따르도록 미세 조정되었으며 다음과 같은 다양한 언어 작업에 적합합니다.

분류
감정 분석
엔티티 추출
추출 질문 답변
요약
다른 스타일로 텍스트 다시 쓰기
광고 카피 생성
개념 구상
개념 단순화
하중 모델
[ ]
generation_model = TextGenerationModel.from_pretrained("text-bison@001")
신속한 디자인
프롬프트 디자인은 언어 모델에서 원하는 응답을 이끌어내는 프롬프트를 만드는 프로세스입니다. 프롬프트 디자인은 비전문가가 최소한의 오버헤드로 모델의 출력을 제어할 수 있기 때문에 언어 모델 사용의 중요한 부분입니다. 프롬프트를 신중하게 만들어 모델을 조금씩 움직여 원하는 결과를 생성할 수 있습니다. 신속한 설계는 특정 사용 사례에 대해 LLM을 조정하여 실험하는 효율적인 방법이 될 수 있습니다. 반복적으로 프롬프트를 업데이트하고 모델의 응답을 평가하는 반복 프로세스를 프롬프트 엔지니어링이라고도 합니다.

헬로팜
첫 번째 프롬프트를 생성하고 텍스트 생성 모델로 보냅니다.

[ ]
prompt = "What is a large language model?"

response = generation_model.predict(prompt=prompt)

print(response.text)
자신의 프롬프트를 시도하십시오
의료 산업이 직면한 가장 큰 과제는 무엇입니까?
자동차 산업의 최신 개발은 무엇입니까?
소매 산업에서 가장 큰 기회는 무엇입니까?
(자신의 프롬프트를 시도하십시오!)
[ ]
prompt = """Create a numbered list of 10 items. Each item in the list should be a trend in the tech industry.

Each trend should be less than 5 words.""" # try your own prompt

response = generation_model.predict(prompt=prompt)

print(response.text)
프롬프트 템플릿
프롬프트 템플릿은 재사용할 수 있는 프롬프트를 구성하는 좋은 방법을 찾은 경우에 유용합니다. 이것은 또한 자유 형식 프롬프트의 제한이 없는 것을 제한하는 데 도움이 될 수 있습니다. 프롬프트 템플릿을 구현하는 방법에는 여러 가지가 있으며 아래는 f-문자열을 사용하는 한 가지 예입니다.

[ ]
my_industry = "tech" # try changing this to a different industry

response = generation_model.predict(
    prompt=f"""Create a numbered list of 10 items. Each item in the list should
    be a trend in the {my_industry} industry.

    Each trend should be less than 5 words."""
)

print(response.text)
에 대한 모델 매개변수text-bison@001
다음에 대한 매개변수를 사용하여 프롬프트에 응답하여 PaLM API가 작동하는 방식을 사용자 정의할 수 있습니다 text-bison@001.

temperature: 높을수록 "창의적인" 응답이 많음을 의미합니다.
max_output_tokens: 출력의 최대 토큰 수를 설정합니다.
top_p: 높을수록 누적 확률에 따라 더 많은 다음 토큰에서 가져올 것임을 의미합니다.
top_k: 높을수록 더 많은 가능한 다음 토큰에서 샘플링함을 의미합니다.
아래 섹션에서는 각 매개변수와 사용 방법에 대해 설명합니다.

매개 temperature변수(범위: 0.0 - 1.0, 기본값 0)
온도는 무엇입니까 ?
온도는 top_p 및 top_k가 적용될 때 발생하는 응답 생성 중 샘플링에 사용됩니다. 온도는 토큰 선택의 임의성 정도를 제어합니다.

온도는 응답에 어떤 영향을 줍니까 ?
더 낮은 온도는 보다 결정적이고 덜 제한적인 응답이 필요한 프롬프트에 적합합니다. 이에 비해 온도가 높을수록 더 "창의적"이거나 다양한 결과를 얻을 수 있습니다. 의 온도는 0결정론적입니다. 가장 높은 확률 응답이 항상 선택됩니다. 대부분의 사용 사례에서 온도를 0.2.

온도 값이 높을수록 희귀하거나 특이한 단어나 구를 생성할 가능성이 더 높은 탐색적 출력이 생성됩니다. 반대로 온도 값이 낮을수록 일반적이거나 예상되는 단어나 구를 생성할 가능성이 높아져 보다 보수적인 출력이 생성됩니다.

예:
예를 들어,

temperature = 0.0:

고양이는 소파에 앉아 밖에 있는 새들을 관찰했습니다.
고양이는 창턱에 앉아 햇볕을 쬐고 있었습니다.
temperature = 0.9:

고양이는 달 위에 앉아 별을 보며 야옹거렸다.
고양이는 치즈버거 위에 앉아 즐겁게 가르랑거렸다.
참고 : 온도 매개변수는 더 다양하고 흥미로운 텍스트를 생성하는 데 도움이 될 수 있지만 무의미하거나 부적절한 텍스트(예: 환각)를 생성할 가능성도 높일 수 있습니다. 따라서 원하는 결과를 고려하여 신중하게 사용하는 것이 중요합니다.

텍스트 모델의 매개변수 에 대한 자세한 내용은 [모델 매개변수 문서를](https://colab.research.google.com/corgiredirector?site=https%3A%2F%2Fcloud.google.com%2Fvertex-ai%2Fdocs%2Fgenerative-ai%2Flearn%2Fmodels%23text_model_parameters)temperature 참조하십시오 .

다음 셀을 여러 번 실행하면 temperature=0결정적이므로 항상 동일한 응답을 반환해야 합니다.

[ ]
temp_val = 0.0
prompt_temperature = "Complete the sentence: As I prepared the picture frame, I reached into my toolkit to fetch my:"

response = generation_model.predict(
    prompt=prompt_temperature,
    temperature=temp_val,
)

print(f"[temperature = {temp_val}]")
print(response.text)
다음 셀을 여러 번 실행하면 프롬프트가 위의 셀과 동일하더라도 더 높은 온도 값이 더 다양한 결과로 이어질 수 있으므로 다른 응답을 반환할 수 있습니다.

[ ]
temp_val = 1.0

response = generation_model.predict(
    prompt=prompt_temperature,
    temperature=temp_val,
)

print(f"[temperature = {temp_val}]")
print(response.text)
매개 max_output_tokens변수(범위: 1 - 1024, 기본값 128)
토큰
단일 토큰은 단어보다 작을 수 있습니다. 예를 들어 토큰은 약 4자입니다. 따라서 100개의 토큰은 대략 60-80개의 단어에 해당합니다. 모델에는 입력 및 출력 토큰에 대한 제한이 있으므로 토큰 크기를 알고 있어야 합니다.

max_output_tokens 란 무엇입니까 ?
max_output_tokens응답에서 생성할 수 있는 최대 토큰 수입니다.

max_output_tokens는 응답에 어떤 영향을 줍니까?
짧은 응답에는 낮은 값을 지정하고 긴 응답에는 높은 값을 지정하십시오. 토큰은 단어보다 작을 수 있습니다. 토큰은 약 4자입니다. 100 토큰은 대략 60-80 단어에 해당합니다.

텍스트 모델의 매개변수 에 대한 자세한 내용은 [모델 매개변수 문서를](https://colab.research.google.com/corgiredirector?site=https%3A%2F%2Fcloud.google.com%2Fvertex-ai%2Fdocs%2Fgenerative-ai%2Flearn%2Fmodels%23text_model_parameters)max_output_tokens 참조하십시오 .

[ ]
max_output_tokens_val = 5

response = generation_model.predict(
    prompt="List ten ways that generative AI can help improve the online shopping experience for users",
    max_output_tokens=max_output_tokens_val,
)

print(f"[max_output_tokens = {max_output_tokens_val}]")
print(response.text)
[ ]
max_output_tokens_val = 500

response = generation_model.predict(
    prompt="List ten ways that generative AI can help improve the online shopping experience for users",
    max_output_tokens=max_output_tokens_val,
)

print(f"[max_output_tokens = {max_output_tokens_val}]")
print(response.text)
쉽게 읽을 수 있도록 Jupyter에서 Markdown을 렌더링할 수도 있습니다.

[ ]
display(Markdown(response.text))
매개 top_p변수(범위: 0.0 - 1.0, 기본값 0.95)
top_p 는 무엇입니까 ?
top_p누적 확률 컷오프를 기반으로 생성된 텍스트에서 다음 단어의 확률 분포를 조정하여 모델이 출력용 토큰을 선택하는 방법을 제어합니다. 특히 누적 확률이 주어진 컷오프 확률 p 를 초과하는 가장 작은 토큰 세트를 선택 하고 이 세트에서 균일하게 샘플링합니다.

예를 들어 토큰 A, B, C의 확률이 0.3, 0.2, 0.1이고 값이 top_p0.5라고 가정합니다. 이 경우 모델은 top_p의 누적 확률이 <= 0.5이기 때문에 A 또는 B를 다음 토큰(온도 사용)으로 선택하고 C를 고려하지 않습니다. 무작위 응답이 적으면 낮은 값을 지정하고 무작위 응답이 많으면 높은 값을 지정하십시오.

top_p는 응답에 어떤 영향을 줍니까?
이 top_p매개변수는 생성된 텍스트의 다양성을 제어하는 ​​데 사용됩니다. 매개변수 값이 높을 top_p수록 더 "다양하고" "흥미로운" 출력이 생성되며 모델이 더 큰 가능성 풀에서 샘플링할 수 있습니다. 반대로 top_p매개변수 값이 낮을수록 더 예측 가능한 결과가 나왔고 모델은 더 작은 가능한 토큰 세트로 제한되었습니다.

예:
top_p = 0.1:

고양이는 매트 위에 앉았다.
고양이는 바닥에 앉았다.
top_p = 0.9:

고양이는 창턱에 앉아 햇빛을 흡수했습니다.
고양이는 침대 가장자리에 앉아 밖에 있는 새들을 관찰했습니다.
텍스트 모델의 매개변수 에 대한 자세한 내용은 [모델 매개변수 문서를](https://colab.research.google.com/corgiredirector?site=https%3A%2F%2Fcloud.google.com%2Fvertex-ai%2Fdocs%2Fgenerative-ai%2Flearn%2Fmodels%23text_model_parameters)top_p 참조하십시오 .

[ ]
top_p_val = 0.0
prompt_top_p_example = (
    "Create a marketing campaign for jackets that involves blue elephants and avocados."
)

response = generation_model.predict(
    prompt=prompt_top_p_example, temperature=0.9, top_p=top_p_val
)

print(f"[top_p = {top_p_val}]")
print(response.text)
[ ]
top_p_val = 1.0

response = generation_model.predict(
    prompt=prompt_top_p_example, temperature=0.9, top_p=top_p_val
)

print(f"[top_p = {top_p_val}]")
print(response.text)
매개 top_k변수(범위: 0.0 - 40, 기본값 40)
top_k 는 무엇입니까 ?
top_k모델이 출력을 위해 토큰을 선택하는 방법을 변경합니다. 1의 A는 top_k선택된 토큰이 모델의 어휘에 있는 모든 토큰 중에서 가장 가능성이 높다는 것을 의미합니다(그리디 디코딩이라고도 함). 반대로 a top_k가 3이면 가장 가능성이 높은 상위 3개 토큰(온도 사용)에서 다음 토큰이 선택됨을 의미합니다. 각 토큰 선택 단계에서 top_k확률이 가장 높은 토큰이 샘플링됩니다. top_p그런 다음 온도 샘플링을 사용하여 선택한 최종 토큰을 기준으로 토큰을 추가로 필터링합니다 .

top_k는 응답에 어떤 영향을 줍니까?
무작위 응답이 적으면 낮은 값을 지정하고 무작위 응답이 많으면 높은 값을 지정하십시오.

텍스트 모델의 매개변수 에 대한 자세한 내용은 [모델 매개변수 문서를](https://colab.research.google.com/corgiredirector?site=https%3A%2F%2Fcloud.google.com%2Fvertex-ai%2Fdocs%2Fgenerative-ai%2Flearn%2Fmodels%23text_model_parameters)top_k 참조하십시오 .

[ ]
prompt_top_k_example = "Write a 2-day itinerary for France."
top_k_val = 1

response = generation_model.predict(
    prompt=prompt_top_k_example, max_output_tokens=300, temperature=0.9, top_k=top_k_val
)

print(f"[top_k = {top_k_val}]")
print(response.text)
[ ]
top_k_val = 40

response = generation_model.predict(
    prompt=prompt_top_k_example,
    max_output_tokens=300,
    temperature=0.9,
    top_k=top_k_val,
)

print(f"[top_k = {top_k_val}]")
print(response.text)
채팅 모델chat-bison@001
이 chat-bison@001모델을 사용하면 여러 차례에 걸쳐 자유로운 대화를 나눌 수 있습니다. 응용 프로그램은 이전에 대화에서 말한 내용을 추적합니다. 따라서 애플리케이션에서 대화를 사용하려는 경우 chat-bison@001다중 전환 대화 사용 사례에 맞게 미세 조정된 모델을 사용하십시오.

[ ]
chat_model = ChatModel.from_pretrained("chat-bison@001")

chat = chat_model.start_chat()

print(
    chat.send_message(
        """
Hello! Can you write a 300 word abstract for a research paper I need to write about the impact of AI on society?
"""
    )
)
아래와 같이 모델은 대화에서 이전에 말한 내용에 따라 응답해야 합니다.

[ ]
print(
    chat.send_message(
        """
Could you give me a catchy title for the paper?
"""
    )
)
SDK를 사용한 고급 채팅 모델
모델에 context및를 제공할 수도 있습니다 . examples그런 다음 모델은 제공된 컨텍스트와 예제를 기반으로 응답합니다. temperature, max_output_tokens, top_p및 를 사용할 수도 있습니다 top_k. 이 매개변수는 와 채팅을 시작할 때 사용해야 합니다 chat_model.start_chat().

[채팅 모델에 대한 자세한 내용은 채팅 모델 매개변수 문서를](https://colab.research.google.com/corgiredirector?site=https%3A%2F%2Fcloud.google.com%2Fvertex-ai%2Fdocs%2Fgenerative-ai%2Flearn%2Fmodels%23chat_model_parameters) 참조하십시오 .

[ ]
chat = chat_model.start_chat(
    context="My name is Ned. You are my personal assistant. My favorite movies are Lord of the Rings and Hobbit.",
    examples=[
        InputOutputTextPair(
            input_text="Who do you work for?",
            output_text="I work for Ned.",
        ),
        InputOutputTextPair(
            input_text="What do I like?",
            output_text="Ned likes watching movies.",
        ),
    ],
    temperature=0.3,
    max_output_tokens=200,
    top_p=0.8,
    top_k=40,
)
print(chat.send_message("Are my favorite movies based on a book series?"))
[ ]
print(chat.send_message("When where these books published?"))
임베딩 모델textembedding-gecko@001
텍스트 임베딩은 두 콘텐츠가 의미론적으로 유사할 경우 각각의 임베딩이 임베딩 벡터 공간에서 서로 가까이 위치하도록 콘텐츠의 조밀하고 종종 저차원 벡터 표현입니다. 이 표현은 다음과 같은 일반적인 NLP 작업을 해결하는 데 사용할 수 있습니다.

Semantic search : 의미론적 유사성에 따라 순위가 매겨진 텍스트를 검색합니다.
권장 사항 : 주어진 텍스트와 유사한 텍스트 속성을 가진 항목을 반환합니다.
분류 : 주어진 텍스트와 텍스트 속성이 유사한 항목의 클래스를 반환합니다.
클러스터링 : 텍스트 속성이 주어진 텍스트와 유사한 항목을 클러스터링합니다.
Outlier Detection : 텍스트 속성이 주어진 텍스트와 가장 관련이 적은 항목을 반환합니다.
자세한 내용은 [텍스트 임베딩 모델 문서를](https://colab.research.google.com/corgiredirector?site=https%3A%2F%2Fcloud.google.com%2Fvertex-ai%2Fdocs%2Fgenerative-ai%2Fembeddings%2Fget-text-embeddings) 참조하십시오 .

[ ]
embedding_model = TextEmbeddingModel.from_pretrained("textembedding-gecko@001")

embeddings = embedding_model.get_embeddings(["What is life?"])

for embedding in embeddings:
    vector = embedding.values
    print(f"Length = {len(vector)}")
    print(vector)
임베딩 및 Pandas DataFrames
텍스트가 DataFrame의 열에 저장된 경우 아래 예를 사용하여 임베딩을 사용하여 새 열을 만들 수 있습니다.

[ ]
text = [
    "i really enjoyed the movie last night",
    "so many amazing cinematic scenes yesterday",
    "had a great time writing my Python scripts a few days ago",
    "huge sense of relief when my .py script finally ran without error",
    "O Romeo, Romeo, wherefore art thou Romeo?",
]

df = pd.DataFrame(text, columns=["text"])
df
임베딩 모델이 있는 pandas의 [적용](https://colab.research.google.com/corgiredirector?site=https%3A%2F%2Fpandas.pydata.org%2Fdocs%2Freference%2Fapi%2Fpandas.DataFrame.apply.html)embeddings 기능을 사용하여 새 열을 만듭니다 .

[ ]
df["embeddings"] = [
    emb.values for emb in embedding_model.get_embeddings(df.text.values)
]
df
코사인 유사도를 이용한 텍스트 예제의 유사도 비교
텍스트를 임베딩으로 변환하여 유사성 점수를 계산할 수 있습니다. 유사성 점수를 계산하는 방법에는 여러 가지가 있으며 일반적인 기술 중 하나는 [코사인 유사성을](https://colab.research.google.com/corgiredirector?site=https%3A%2F%2Fen.wikipedia.org%2Fwiki%2FCosine_similarity) 사용하는 것입니다 .

위의 예에서 열의 두 문장은 영화를text 즐기는 것과 관련이 있고 나머지 두 문장은 코딩을 즐기는 것과 관련이 있습니다 . 코사인 유사성 점수는 의미적으로 관련된 문장 사이의 쌍대 비교를 할 때 더 높아야 하고(1.0에 가까움), 의미적으로 다른 문장 사이에서는 점수가 낮아야 합니다.

아래의 DataFrame 출력은 임베딩 간의 결과 코사인 유사성 점수를 보여줍니다.

[ ]
cos_sim_array = cosine_similarity(list(df.embeddings.values))

# display as DataFrame
df = pd.DataFrame(cos_sim_array, index=text, columns=text)
df
이를 이해하기 쉽게 하기 위해 히트맵을 사용할 수 있습니다. 당연히 텍스트는 동일할 때 가장 유사합니다(점수 1.0). 다음으로 높은 점수는 문장이 의미상 유사할 때입니다. 가장 낮은 점수는 문장의 의미가 상당히 다른 경우입니다.

[ ]
ax = sns.heatmap(df, annot=True, cmap="crest")
ax.xaxis.tick_top()
ax.set_xticklabels(text, rotation=90)