---

magic: "UDOC/1"

limits: { hard_min: -2147483648, hard_max: 2147483647 }

caster_key:
  default: null

defines:
  type: map
  key_pattern: "^[A-Za-z0-9_-]+$"
  value:
    type: integer | enum [ hard_min, hard_max ]

groups:
  type: map
  required: false
  key_pattern: "^[A-Za-z0-9_-]+$"
  value:
    type: array
    min_items: 1
    items:
      type: delta_ref

templates:
  generic_state_stat<name, delta_min=-100>:
    type: object
    required: true
    properties:
      "{name}_default": { type: integer, kind: stored, unit: point, minimum: 0, maximum: hard_max, default: 0 }
      "{name}_change": { type: integer, kind: delta, unit: percent, minimum: "{delta_min}", maximum: hard_max, default: 0 }
      "{name}_current": { type: integer, kind: state, unit: point }

  generic_hidden_stat<name, delta_name="{name}_change", delta_min=-100>:
    type: object
    required: false
    properties:
      "{name}_default": { type: integer, kind: stored, unit: point, minimum: 0, maximum: hard_max, default: 0 }
      "{delta_name}": { type: integer, kind: delta, unit: percent, minimum: "{delta_min}", maximum: hard_max, default: 0 }
      "{name}_current": { type: integer, kind: hidden, unit: point }

schema:
  max_hp:
    type: object
    required: true
    properties:
      max_hp_default: { type: integer, kind: stored, unit: point, minimum: 0, maximum: hard_max, default: 0 }
      max_hp_change: { type: integer, kind: delta, unit: percent, minimum: -100, maximum: hard_max, default: 0 }
      max_hp_current: { type: integer, kind: state, unit: point }
      hp_current: { type: integer, kind: state, unit: point }
      lost_hp_current: { type: integer, kind: state, unit: point }

  damage: { use: "generic_state_stat<damage>" }
  movement_speed: { use: "generic_state_stat<movement_speed>" }
  attack_speed: { use: "generic_state_stat<attack_speed, delta_min=-99>" }

  tick_interval: { use: "generic_hidden_stat<tick_interval, delta_name=tick_speed_change, delta_min=-99>" }
  tick_duration: { use: "generic_hidden_stat<tick_duration>" }
  projectile_aoe: { use: "generic_hidden_stat<projectile_aoe>" }
  projectile_duration: { use: "generic_hidden_stat<projectile_duration>" }
  projectile_speed: { use: "generic_hidden_stat<projectile_speed>" }

entities:
  type: map
  key_pattern: "^[A-Za-z0-9_-]+$"
  value:
    type: object
    properties:
      values:
        type: object
        default: null
        schema_fields:
          - max_hp_default
          - damage_default
          - movement_speed_default
          - attack_speed_default

places:
  type: map
  key_pattern: "^[A-Za-z0-9_-]+$"
  value:
    type: object
    schema_fields:
      - tick_interval_default
      - tick_duration_default
    properties:
      tick_factor:
        type: integer
        unit: percent
        minimum: hard_min
        maximum: hard_max
        default: 0
      action:
        type: string
        default: null

actions:
  type: map
  key_pattern: "^[A-Za-z0-9_-]+$"
  value:
    type: object
    schema_fields:
      - projectile_aoe_default
      - projectile_duration_default
      - projectile_speed_default
    properties:
      tags:
        type: array
        items:
          type: string
      applies:
        type: array
        items:
          type: string
      on_hit:
        type: string
      on_impact:
        type: string

applies:
  type: map
  key_pattern: "^[A-Za-z0-9_-]+$"
  value:
    type: object
    properties:
      caster:
        type: string
        default: null
      targets:
        type: array
        default: null
        items:
          type: enum
          values: [ ally, enemy ]
      dest:
        type: string
        default: null
      holder:
        type: string
        default: null
      source:
        type: string
        default: null
      ratio:
        type: integer
        unit: percent
        minimum: hard_min
        maximum: hard_max
        default: 100
      fixed:
        type: boolean
        default: false

sequences:
  type: map
  key_pattern: "^[A-Za-z0-9_-]+$"
  value:
    type: object
    properties:
      steps:
        type: array
        min_items: 1
        default: null
        items:
          type: object
          properties:
            action:
              type: string
              default: null
            windup:
              type: integer
              unit: point
              minimum: 0
              maximum: hard_max
              default: 0
            recovery:
              type: integer
              unit: point
              minimum: 0
              maximum: hard_max
              default: 0
            repeat:
              type: integer
              unit: point
              minimum: 100
              maximum: hard_max
              default: 100

---

* **magic**
  - 문서 형식 식별자
* **caster_key**
  - 런타임 caster 태그의 접두사
* **defines**
  - 문서 내 재사용할 상수 명칭 매핑 테이블
  - `limits` 범위 내의 정수 리터럴 또는 `hard_min`, `hard_max` 키워드 허용
  - 정의되지 않은 키를 참조하거나 순환 참조 시 검증 실패
  - 파싱 전처리 단계에서 모든 `integer` 필드의 명칭을 실제 정수로 치환한 뒤 타입 및 `minimum`/`limits` 검증 수행
* **groups**
  - 복수의 `delta` 항목을 하나의 이름으로 묶는 매크로 매핑 테이블
  - `schema`에 정의된 `kind: delta` 항목만 원소로 허용(`state`, `hidden` 또는 미정의 항목 포함 시 검증 실패)
  - `defines`, `schema` 필드명, 예약어와 키가 중복되면 검증 실패
  - `applies.dest`에서 참조 시 목록에 포함된 모든 `delta`에 동일한 `source`, `ratio`, `fixed` 조건을 일괄 적용
* **templates & schema**
  - `schema`는 모든 능력치 필드의 타입, 단위, 경계값(`minimum`/`maximum`), 기본값의 단일 기준점
  - `templates` 정의 키는 `<` 앞부분을 템플릿 식별자로, `<...>` 내부를 기본값이 포함된 매개변수 목록으로 파싱
  - `use`는 `"템플릿명<인자...>"` 문자열을 받아 `<` 앞 이름으로 템플릿을 조회하고, 지정된 인자를 바인딩하며 생략된 인자는 템플릿의 기본값으로 채워 전개(치환 변수는 문자열이 아닌 실제 타입으로 파싱)
  - `required`는 런타임 인스턴스 할당 범위 지정 항목
    + `true`: 모든 개체(`entities`)에 상시 할당되는 기본 능력치 그룹
    + `false`: 투사체·장판 등 인스턴스 생성 시점에만 스냅샷으로 할당되는 선택(히든) 능력치 그룹
  - 최종 연산 필드(`state`, `hidden`)는 바깥 `schema` 그룹 키와의 이름 충돌을 피하기 위해 모두 `{그룹명}_current` 형태로 통일(`hp_current`, `lost_hp_current`는 `max_hp` 그룹에 속하는 파생 항목 예외)
  - `entities.values`, `places`, `actions`의 `schema_fields`에 나열된 항목은 `schema`에 선언된 동일 명칭 필드의 속성을 그대로 상속
  - `minimum`과 `maximum`은 파싱 검증뿐 아니라 런타임 `delta` 누적 연산 시에도 클램핑 기준으로 동일하게 적용
  - 모든 수식의 중간 곱셈은 64비트 정수로 처리한 뒤 최종 결과를 `[hard_min, hard_max]` 범위로 클램핑
* **caster**
  - 시전자 태그 항목
  - 런타임에서 `caster_key#(고유ID)` 형식으로 발급
  - 문서에 직접 기입한 값은 런타임 테스트 전용 고정 태그
  - 배치된 actions의 능력치는 배치 시점에 새로 스냅샷을 생성
  - 배치된 actions의 캐스팅 위치는 배치된 지점, 방향은 투사체의 진행 방향
* **unit**
  - 모든 숫자는 **point (%p), percent (%)** 스타일로 표기
  - 모든 시간은 **1ms당 1%p** 스타일로 표기
    + 시간 0은 생략이 아닌 즉시 처리
  - 모든 횟수는 **1회당 100%p** 스타일로 표기
* **kind**
  - stored는 기본 능력치의 magic_number를 기입하는 정적 point 항목
  - delta는 능력치 변동 목록 dest의 최종 연산값을 나타내는 동적 percent 항목
  - state는 stored와 delta의 최종 연산값을 나타내는 동적 point 항목
  - hidden은 source로 읽을 수 없으며 stored와 delta의 최종 연산값을 나타내는 동적 point 항목
  - 적용된 모든 능력치는 캐스팅 시기의 스냅샷으로 고정
* **default**
  - null은 필수 기입 항목
  - default 항목에 값이 있을 경우 생략 시 해당 값으로 적용
  - default 항목이 없을 경우 생략 시 미적용
  - 선택 항목에 null 기입 시 생략으로 처리
* **max_hp_current**
  - `max_hp_default`와 `max_hp_change`의 최종 연산값인 최대 체력 항목
* **hp_current**
  - 런타임에 증감하는 현재 체력 동적 항목
  - `[0, max_hp_current]` 범위로 제한
* **lost_hp_current**
  - `max_hp_current - hp_current`
* **entities**
  - 개체명을 키로 하는 개체 목록 항목
  - 주인과 소환수는 같은 깊이에 배치하고 주종 관계는 런타임에서 정의
  - values
    + 개체 단위 stored 데이터가 저장된 항목
    + 불변 자료형 사용
  - applies의 caster와 holder는 entities의 개체명 또는 target 예약어
* **applies**
  - caster, holder 항목의 value는 entities에 없을 경우(target 제외) 검증 실패
  - dest
    + 수치 변동 대상 범용 능력치 항목(단일 `state`/`delta` 또는 `groups` 키)
  - holder
    + source를 불러올 target 항목
    + target은 적중 대상의 런타임 확정 예약어
  - source
    + holder의 모든 state 능력치 항목
  - ratio
    + dest에 적용할 source 증폭량 delta 수치 항목
    + 음수 허용
  - fixed
    + state dest 능력치 전용
    + change 무시 여부 항목
* **dest**
  - state
    + hp_current
  - delta
    + `*_change` 또는 `groups` 키
* **places**
  - 하위 능력치는 투사체 단위로 개별 관리
  - 하위 능력치의 default는 places와 actions가 가지며, `tick_*_change`, `projectile_*_change` 등의 change는 caster가 가진 값을 배치, 발사 시점에 스냅샷으로 적용
  - `tick_duration_current == 0`인 경우에는 `tick_interval_current`와 무관하게 즉시 1회 발동
  - `tick_interval_current == 0 && tick_duration_current != 0`인 경우에는 경고, **SIGKILL 각오하고** 사용
  - 그 외에는 `ceil(tick_duration_current / tick_interval_current)`회 발동, k번째 배치 시점은 `min(k * tick_interval_current, tick_duration_current)`
  - **tick_interval_default**
    + 배치 간격 수치 항목
    + `tick_interval_current` 능력치 1%p당 1ms
    + `tick_speed_change` 능력치 연동, `tick_interval_default * 100 / (100 + tick_speed_change)`
    + `tick_speed_change`는 -99 미만으로 감소하지 않음(분모 최소 1 보장)
    + `tick_interval_default > 0`인 경우 정수 나눗셈 결과가 0이 되더라도 최종 결과(`tick_interval_current`)는 최소 1로 보정(0이면 0 유지)
    + 생략 시 0
  - **tick_duration_default**
    + `tick_duration_change` 능력치 연동, `tick_duration_default * (100 + tick_duration_change) / 100`
    + 최종 연산 결과(`tick_duration_current`)는 0 이상으로 제한
    + 생략 시 0
  - tick_factor
    + 배치 순번당 ratio 변동 백분율 항목
    + 1부터 시작하는 배치 순번 n번째 action applies의 ratio는 `(100 + tick_factor * n)`을 64비트 정수로 먼저 계산해 `[0, hard_max]`로 클램핑한 뒤, `ratio * (클램핑된 값) / 100`을 계산하여 `[hard_min, hard_max]`로 클램핑한 값으로 산출
    + 첫 번째 배치부터 발동
    + 양수 사용 시 ratio의 절댓값 증가, 음수 사용 시 ratio의 절댓값이 최소 0까지 감소하며 부호는 바뀌지 않음
    + 생략 시 0, ratio 변동 없음
  - action
    + actions 지속 효과 항목
    + actions에 존재하지 않는 이름은 검증 실패
    + 순환 참조는 경고, **SIGKILL 각오하고** 사용
* **actions**
  - 스킬명을 키로 하는 스킬 목록 항목
  - 스킬 단위는 다단히트가 아닌 단일 타격
  - on_hit, on_impact 항목의 value는 places에 없을 경우 검증 실패
  - applies 항목의 value는 applies에 없을 경우 검증 실패
  - projectile movement and destruction
    + 투사체 이동 거리는 `projectile_duration_current * projectile_speed_current` 방식으로 결정
    + 생성 즉시 적중 판정 후 파괴 검사 수행(`projectile_duration_current`가 0일 경우에도 적중 판정 수행)
    + 각 투사체는 독립적인 벡터를 지니고 타겟당 한 번만 적중 가능
  - **projectile_aoe_default**
    + `projectile_aoe_change` 능력치 연동(`projectile_aoe_default * (100 + projectile_aoe_change) / 100`)
    + 최종 결과(`projectile_aoe_current`)는 0 이상으로 제한
    + 생략 시 0
  - **projectile_duration_default**
    + `projectile_duration_change` 능력치 연동(`projectile_duration_default * (100 + projectile_duration_change) / 100`)
    + 최종 결과(`projectile_duration_current`)는 0 이상으로 제한
    + 생략 시 0
  - **projectile_speed_default**
    + `projectile_speed_change` 능력치 연동(`projectile_speed_default * (100 + projectile_speed_change) / 100`)
    + 최종 결과(`projectile_speed_current`)는 0 이상으로 제한
    + 생략 시 0
  - on_hit
    + 적중 시 발동하는 places 항목
    + 적중 시점의 타겟 위치에 배치
  - on_impact
    + 착탄 시 발동하는 places 항목
    + 적중에 무관한 투사체 파괴 지점에 배치
  - tags
    + actions 단위 속성 라벨
    + 동일 단위 applies 간 공유
  - applies
    + 단일 타격을 구성하는 applies 객체 나열 목록
    + 생략 시 투사체가 applies 효과를 발동하지 않음(도발 표현 등을 위해 사용)
  - 각 action 객체는 독립적인 on_hit와 on_impact를 보유(부모의 능력치와 무관)
* **sequences**
  - 점사명을 키로 하는 점사 목록 항목
  - steps
    + 점사를 구성하는 step 나열 목록
    + 위에서 아래로 순서대로 진행
  - action
    + 해당 step에서 호출할 actions 항목명
    + actions에 없는 이름은 검증 실패
  - windup
    + step 시작부터 타격이 들어가기까지의 지연 수치 항목
    + `attack_speed_change`만 직접 연동(`windup * 100 / (100 + attack_speed_change)`), `attack_speed_default` 및 `attack_speed_current`(`state`)는 `applies.source` 참조 전용
    + `attack_speed_change`는 -99 미만으로 감소하지 않음(분모 최소 1 보장)
    + 원래 값이 0보다 크면 정수 나눗셈 결과가 0이 되더라도 최소 1로 보정(0이면 0 유지)
    + 생략 시 0
  - recovery
    + 타격 이후 다음 step 시작까지의 지연 수치 항목
    + `attack_speed_change`만 직접 연동(`recovery * 100 / (100 + attack_speed_change)`), `attack_speed_default` 및 `attack_speed_current`(`state`)는 `applies.source` 참조 전용
    + `attack_speed_change`는 -99 미만으로 감소하지 않음(분모 최소 1 보장)
    + 원래 값이 0보다 크면 정수 나눗셈 결과가 0이 되더라도 최소 1로 보정(0이면 0 유지)
    + 생략 시 0
    + 마지막 step은 점사 종료까지의 지연
  - repeat
    + 해당 step의 windup, actions, recovery 전체 반복 횟수 항목
    + repeat 100%p당 1회
    + 100%p 단위 미만 시 내림
    + 생략 시 100
