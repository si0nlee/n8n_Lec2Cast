# n8n_Lec2Cast

## 📌Lec2Cast AI Agent
**Upstage Solar Pro를 활용한 멀티모달 학습 보조 AI 에이전트**

## 📢프로젝트 소개
전공 서적이나 논문 같은 딱딱한 PDF 자료를 '라디오 대본'으로 변환하여 
학습 진입 장벽을 낮추고, 시각화 자료와 퀴즈로 학습 효율을 극대화합니다.

## 🎯시스템 구성 및 활용 기술
- **Document Parse (Upstage)**: 복잡한 레이아웃의 PDF에서 수식, 표, 텍스트를 고정밀로 추출합니다. 
- **Solar Pro LLM (Upstage)**: 추출된 데이터를 분석하여 라디오 대본 작성, Mermaid 구조화 코드 생성, JSON 퀴즈 생성을 담당합니다. 
- **n8n (Low-code Tool)**: 전체 워크플로우를 자동화하고 에이전트 로직을 설계했습니다. 
- **OpenAI TTS**: 생성된 대본을 오디오로 변환하여 '듣는 학습' 환경을 제공합니다.
  
## ⚙️주요 기능
1. **Audio & Script**: 교안을 라디오 토크쇼 대본으로 변환 및 음성 생성 
2. **Visual Mindmap**: 복잡한 개념을 Mermaid 코드로 시각화
3. **Active Learning**: 즉각적인 인출 연습을 위한 객관식 퀴즈 제공
   
## 🗂️파일 구성
- `workflow.json`: n8n 워크플로우 실행 파일
- `발표자료.pdf`: 프로젝트 기획 및 상세 설명서
- '대표이미지.png': 프로젝트 설명 대표 이미지
- `데모영상.mp4`: 실제 서비스 구동 영상
- 'Sonsu_Report.html': 실제 생성된 피일 예시
