# TagLedger

[English](../../README.md) · [简体中文](../../README.zh-CN.md) · [기여 안내](../../CONTRIBUTING.md)

Git 저장소의 태그와 객체 ID를 JSON에 기록해 두고, 나중에 다시 가져온 값과 비교합니다. 의존 프로젝트에서 태그가 추가되거나 사라졌는지, 다른 객체를 가리키거나 다시 만들어졌는지 확인할 수 있습니다. `verify`는 읽어 온 태그로 차이만 보고합니다. 기준 파일을 갱신하려면 별도의 작업이 필요합니다.

## 설치

Python 3.11 이상과 Git 2.30 이상이 필요합니다. TagLedger 소스 디렉터리에서 실행합니다.

```console
python -m pip install .
tagledger --version
```

## 기록과 비교

예시 URL은 확인을 마친 저장소의 주소로 바꿉니다. 로컬 Git 저장소 경로도 사용할 수 있습니다.

```console
tagledger snapshot https://github.com/OWNER/REPOSITORY.git --output .tagledger/repository.json --mutable stable
tagledger verify .tagledger/repository.json
```

예시의 `stable`은 이동할 수 있는 태그로 표시됩니다. 실제 태그 운영 방식에 맞춰 `--mutable` 인수를 바꾸세요. `verify`에 `--html` 또는 `--sarif`와 저장 경로를 추가하면 보고서를 남길 수 있습니다. 기존 출력 파일은 기본 설정에서 덮어쓰지 않습니다.

- `0`: 오류나 경고가 없습니다. 새 태그가 정보로 표시될 수는 있습니다.
- `1`: 고정 버전 태그가 바뀌었거나 검토가 필요한 경고가 있습니다.
- `2`: 입력, Git 실행 또는 보고서 저장에서 오류가 발생했습니다.

객체 ID는 Git 객체를 식별합니다. 최초 기준을 만들기 전에 신뢰할 수 있는 경로로 릴리스와 태그를 확인하세요. 기준 파일과 보고서에는 URL, 로컬 경로, 태그 이름 등이 담길 수 있습니다. 공유 전에 내용을 확인하고 URL에 인증 정보를 넣지 마세요.

[MIT 라이선스](../../LICENSE)를 따릅니다.
