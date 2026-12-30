# 테스트에 쓴 프롬프트 모음

모든 생성은 같은 조건으로 했습니다: FLUX.2-klein-4B(GGUF Q4), 뼈대 그림을 참조 이미지로 입력, 시드 42, 스텝 4, cfg 1.0.
모든 프롬프트는 `Follow the exact body pose shown in the skeleton reference image.` 로 시작합니다.

| 번호 | 사용한 뼈대 | 프롬프트(뒷부분) | 결과 파일 | 해상도 |
|---|---|---|---|---|
| 1 (7단계 기준) | pose_01 | A young man in a navy blue suit, standing with both hands on his hips, full body, studio background, photorealistic | samples/baseline_suit_pose01.png | 768×1152 |
| 2 (실험 A) | pose_01 | A gazelle wearing a pink dress, standing upright with both front legs placed on its hips, full body, studio background, photorealistic | samples/exp_a_gazelle_pose01.png | 768×1152 |
| 3 (실험 B, 정장) | pose_01 | A young man in a navy blue suit, full body, studio background, photorealistic | samples/exp_b_suit_pose01.png | 768×1152 |
| 4 (실험 B, 정장) | pose_02 | 3번과 같음 | samples/exp_b_suit_pose02.png | 1024×576 |
| 5 (실험 B, 가젤) | pose_01 | A gazelle wearing a pink dress, full body, studio background, photorealistic | samples/output_01.png | 768×1152 |
| 6 (실험 B, 가젤) | pose_02 | 5번과 같음 | samples/output_02.png | 1024×576 |

## 한국어 원문 (2번)
- "핑크색 드레스를 입은 가젤이 두 앞발을 허리에 올리고 서 있다."

모델이 영어 프롬프트에서 더 안정적이라고 보고 영어로 옮겨 넣었습니다.
