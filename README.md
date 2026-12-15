# DFXISP 튜토리얼

DFX(Dynamic Function eXchange, 동적 부분 재구성) 기반 AI-ISP 연구를 처음부터 끝까지 따라 하며 배우는 튜토리얼 모음입니다. 어두운 장면에서는 저조도용 ISP로, 밝은 장면에서는 일반 ISP로 FPGA 회로 일부를 바꿔 끼우고, 그 영상에서 물체 검출 AI가 사람·자동차·자전거를 찾는 시스템을 다룹니다.

## 저장소 받기

`JNU_DFXISP_Tutorials`는 전체 튜토리얼의 안내와 테스트 데이터셋(`Dataset/`)을 제공합니다. 각 장(1~5장)의 문서와 실습 코드는 아래의 개별 GitHub 저장소에서 받을 수 있습니다.

```bash
git clone https://github.com/haengmini/JNU_DFXISP_Tutorials.git
cd JNU_DFXISP_Tutorials
```

## 장별 튜토리얼

| 장 | 내용 | 저장소 |
|---|---|---|
| 1 | Vitis HLS로 Normal ISP 생성 | [JNU_DFXISP_ISP](https://github.com/haengmini/JNU_DFXISP_ISP) |
| 2A · 2B | DFX 전환 제어 회로와 부분 재구성 통합 | [JNU_DFXISP_DFX](https://github.com/haengmini/JNU_DFXISP_DFX) |
| 3 · 4 | Vitis AI 양자화·컴파일, Vivado DPU 통합 및 XSA 생성 | [JNU_DFXISP_AI](https://github.com/haengmini/JNU_DFXISP_AI) |
| 5 | 통합 XSA로 PetaLinux 이미지 빌드·패키징 | [JNU_DFXISP_Petalinux](https://github.com/haengmini/JNU_DFXISP_Petalinux) |

1장부터 5장 순서대로 진행하는 것을 권합니다. 각 장의 PDF 교재는 해당 저장소의 `docs/` 아래에 있습니다.

## 테스트 이미지

튜토리얼을 끝까지 테스트할 수 있도록 샘플 이미지를 포함했습니다.

| 폴더 | 출처 | 구성 |
|---|---|---|
| [Dataset/Day](Dataset/Day/) | [PASCALRAW](https://purl.stanford.edu/hq050zr7488) (주간) | 10장 — FPGA/HLS 입력용 12-bit RGGB 바이너리(`*_raw12_1368x912.bin`) + 확인용 `.jpg` |
| [Dataset/Night](Dataset/Night/) | [SonyNOD (RAW-NOD)](https://github.com/igor-morawski/RAW-NOD) (야간) | 10장 — FPGA/HLS 입력용 12-bit RGGB 바이너리(`*_raw12_1368x912.bin`) + 확인용 `.jpg` |

## 필요한 환경

아래는 이 튜토리얼을 검증한 환경입니다.

| 항목 | 사양 |
|---|---|
| 컴퓨터 | AMD Ryzen 7, 메모리 14GB, NVIDIA RTX 5060 Laptop GPU 8GB (GPU는 모델 양자화에만 사용) |
| 운영체제 | Ubuntu 22.04.5 LTS |
| FPGA 도구 | Vivado 2024.1, Vitis HLS 2024.1, Vitis 2024.1 (AMD 계정으로 직접 설치) |
| 보드용 리눅스 | PetaLinux 2024.1 |
| 모델 양자화 | Docker, Vitis AI 3.5 이미지 |
| 컴파일러, 언어 | g++ 11.4, Python 3.10 |
| 보드 | AMD ZCU104 (Zynq UltraScale+ `xczu7ev-ffvc1156-2-e`), USB-UART |
| DPU 설정 | `DPUCZDX8G_ISA1_B4096` |
| 목표 클럭 | 5.0ns (200MHz) |

디스크는 Vivado 합성과 PetaLinux 빌드를 하려면 여유 공간 300GB 이상을 권합니다.

## 한계

- 이 튜토리얼이 따라 하게 해 주는 것은 **연구 과정과 측정 방법**이고, 결과 수치가 항상 같게 나온다는 보장은 아닙니다. 보드 실험은 샘플 프레임을 재사용했고 새 장면으로 검증하지 않았습니다.
- 데이터셋 원본(RAW 영상)은 이 저장소에 넣지 않았습니다. 원 배포처의 이용 약관을 따라 직접 받아야 하고, 프레임 목록과 해시로 같은 영상인지 확인합니다.
