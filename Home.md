<a name="add"></a>

## add(item) ⇒ <code>Array</code> \| <code>String</code>
**Kind**: global function  
**Returns**: <code>Array</code> \| <code>String</code> - `item`을 `this.wrap`에 추가한 값  

| Param | Type |
| --- | --- |
| item | <code>\*</code> | 

<a name="at"></a>

## at(index) ⇒ <code>Any</code>
`at`은 배열의 특정 인덱스에 있는 요소를 반환합니다. 음수 인덱스는 배열의 끝에서부터 요소를 반환합니다.

**Kind**: global function  
**Returns**: <code>Any</code> - `array`의 `index`번째 요소  

| Param | Type |
| --- | --- |
| index | <code>Number</code> | 

<a name="chuck"></a>

## chuck(size) ⇒ <code>Array</code>
배열을 지정한 크기로 나누어 반환합니다.

**Kind**: global function  
**Returns**: <code>Array</code> - 배열을 `size`개씩 나눈 배열  

| Param | Type |
| --- | --- |
| size | <code>Number</code> | 

<a name="compact"></a>

## compact(array) ⇒ <code>Array</code>
falsy한 값을 제거한 배열를 반환합니다.

**Kind**: global function  
**Returns**: <code>Array</code> - 배열에서 falsy한 값이 제거된 배열  

| Param | Type |
| --- | --- |
| array | <code>Array</code> | 

<a name="count"></a>

## count(item) ⇒ <code>Number</code>
배열에 `item`이 몇개 있는지 반환합니다.

**Kind**: global function  
**Returns**: <code>Number</code> - `item`의 개수  

| Param | Type |
| --- | --- |
| item | <code>Any</code> | 

<a name="countBy"></a>

## countBy(item, by) ⇒ <code>Number</code>
배열에 `item`이 몇개 있는지 반환합니다.

**Kind**: global function  
**Returns**: <code>Number</code> - `item`의 개수  

| Param | Type | Description |
| --- | --- | --- |
| item | <code>Any</code> |  |
| by | <code>function</code> | `item`과 비교할 함수 |

<a name="each"></a>

## each(viewer) ⇒ <code>undefined</code>
각 요소에 대해 반환값이 없는 `viewer` 함수를 실행합니다.

**Kind**: global function  
**Returns**: <code>undefined</code> - `undefined`  

| Param | Type |
| --- | --- |
| viewer | <code>function</code> | 

<a name="endsWith"></a>

## endsWith(item) ⇒ <code>Boolean</code>
객체의 마지막 요소와 인자로 받은 item이 같은지 비교합니다.

**Kind**: global function  
**Returns**: <code>Boolean</code> - 마지막 요소와 인자로 받은 item이 같으면 true, 아니면 false  

| Param | Type |
| --- | --- |
| item | <code>Any</code> | 

<a name="equal"></a>

## equal(item1, item2) ⇒ <code>Boolean</code>
**Kind**: global function  
**Returns**: <code>Boolean</code> - 두 값이 같으면 true, 다르면 false  

| Param | Type |
| --- | --- |
| item1 | <code>Any</code> | 
| item2 | <code>Any</code> | 

<a name="every"></a>

## every(condition) ⇒ <code>Boolean</code>
배열의 모든 요소가 조건을 만족하는지 확인합니다.

**Kind**: global function  
**Returns**: <code>Boolean</code> - 모든 요소가 조건을 만족하면 `true`, 아니면 `false`  

| Param | Type |
| --- | --- |
| condition | <code>function</code> | 

<a name="filter"></a>

## filter(condition) ⇒ <code>Set</code> \| <code>String</code> \| <code>Array</code> \| <code>Map</code> \| <code>Object</code>
객체의 요소를 조건에 맞게 필터링합니다.

**Kind**: global function  
**Returns**: <code>Set</code> \| <code>String</code> \| <code>Array</code> \| <code>Map</code> \| <code>Object</code> - 조건에 맞는 요소들로 이루어진 객체  

| Param | Type |
| --- | --- |
| condition | <code>function</code> | 

<a name="filterNot"></a>

## filterNot(condition) ⇒ <code>Set</code> \| <code>String</code> \| <code>Array</code> \| <code>Map</code> \| <code>Object</code>
객체에서 조건에 맞지 않는 요소들을 반환합니다.

**Kind**: global function  
**Returns**: <code>Set</code> \| <code>String</code> \| <code>Array</code> \| <code>Map</code> \| <code>Object</code> - 조건에 맞지 않는 요소들로 이루어진 객체  

| Param | Type |
| --- | --- |
| condition | <code>function</code> | 

<a name="find"></a>

## find(value) ⇒ <code>Number</code>
객체에서 `value`와 일치하는 첫번째 요소의 인덱스를 반환합니다.

**Kind**: global function  
**Returns**: <code>Number</code> - `value`의 인덱스, 없으면 `null`  

| Param | Type |
| --- | --- |
| value | <code>Any</code> | 

<a name="flatten"></a>

## flatten() ⇒ <code>Array</code>
배열을 한 번 평탄화 시킨다.

**Kind**: global function  
**Returns**: <code>Array</code> - 한 번 평탄화된 배열  
<a name="flattenAll"></a>

## flattenAll() ⇒ <code>Array</code>
배열을 모두 평탄화 시킨다.

**Kind**: global function  
**Returns**: <code>Array</code> - 모두 평탄화된 배열  
<a name="flattenDepth"></a>

## flattenDepth(depth) ⇒ <code>Array</code>
배열을 지정된 깊이만큼 평탄화합니다.

**Kind**: global function  
**Returns**: <code>Array</code> - `depth`번 평탄화된 배열  

| Param | Type |
| --- | --- |
| depth | <code>Number</code> | 

<a name="format"></a>

## format(options) ⇒ <code>String</code>
문자열을 포매팅합니다.

**Kind**: global function  
**Returns**: <code>String</code> - 포맷 문자열을 반환합니다.  

| Param | Type | Description |
| --- | --- | --- |
| options | <code>Object</code> \| <code>Any</code> | 포맷 문자열에 대입할 값입니다. |

<a name="getDepth"></a>

## getDepth() ⇒ <code>Number</code>
배열의 깊이를 구한다.

**Kind**: global function  
**Returns**: <code>Number</code> - 배열의 깊이  
<a name="has"></a>

## has(item) ⇒ <code>Boolean</code>
객체에 `item`이 있는지 확인합니다.

**Kind**: global function  
**Returns**: <code>Boolean</code> - `item`이 있으면 `true`, 없으면 `false`  

| Param | Type |
| --- | --- |
| item | <code>Any</code> | 

<a name="head"></a>

## head() ⇒ <code>Any</code>
배열의 첫번째 요소를 반환한다.

**Kind**: global function  
**Returns**: <code>Any</code> - 배열의 첫번째 요소  
<a name="items"></a>

## items() ⇒ <code>Array.&lt;Item&gt;</code> \| <code>Set.&lt;Item&gt;</code>
객체의 요소들을 Item 객체로 변환하여 반환합니다.

**Kind**: global function  
**Returns**: <code>Array.&lt;Item&gt;</code> \| <code>Set.&lt;Item&gt;</code> - 객체의 요소들을 Item 객체로 변환하여 반환합니다.  
<a name="keys"></a>

## keys() ⇒ <code>Set</code> \| <code>Array</code>
객체의 키값들을 반환합니다. Array, String은 Object, Map은 Set으로 반환합니다.

**Kind**: global function  
**Returns**: <code>Set</code> \| <code>Array</code> - 키값들의 컨테이너  
<a name="len"></a>

## len(item) ⇒ <code>Number</code>
`item`의 길이를 반환합니다.

**Kind**: global function  
**Returns**: <code>Number</code> - `item`의 길이  

| Param | Type |
| --- | --- |
| item | <code>Any</code> | 

<a name="map"></a>

## map(transformer) ⇒ <code>Array</code> \| <code>Set</code> \| <code>String</code> \| <code>Map</code> \| <code>Object</code>
객체의 각 요소에 대해 주어진 함수를 호출한 결과를 모아 새로운 객체를 반환합니다.

**Kind**: global function  
**Returns**: <code>Array</code> \| <code>Set</code> \| <code>String</code> \| <code>Map</code> \| <code>Object</code> - 각 요소에 대해 `transformer`를 호출한 결과를 모은 배열  

| Param | Type |
| --- | --- |
| transformer | <code>function</code> | 

<a name="max"></a>

## max() ⇒ <code>Any</code>
배열의 최대값을 반환합니다.

**Kind**: global function  
**Returns**: <code>Any</code> - 배열의 최대값  
<a name="maxBy"></a>

## maxBy(by) ⇒ <code>Any</code>
배열의 요소 중 `by` 함수의 반환값이 가장 큰 요소를 반환합니다.

**Kind**: global function  
**Returns**: <code>Any</code> - `by` 함수의 반환값이 가장 큰 요소  

| Param | Type |
| --- | --- |
| by | <code>function</code> | 

<a name="min"></a>

## min() ⇒ <code>Any</code>
배열의 최솟값을 반환합니다.

**Kind**: global function  
**Returns**: <code>Any</code> - 배열의 최솟값  
<a name="minBy"></a>

## minBy(by) ⇒ <code>Any</code>
배열의 요소 중 `by` 함수의 반환값이 가장 작은 요소를 반환합니다.

**Kind**: global function  
**Returns**: <code>Any</code> - `by` 함수의 반환값이 가장 작은 요소  

| Param | Type |
| --- | --- |
| by | <code>function</code> | 

<a name="pad"></a>

## pad(length, pad) ⇒ <code>String</code> \| <code>Array</code>
**Kind**: global function  
**Returns**: <code>String</code> \| <code>Array</code> - `this.wrap`을 `length`만큼 `pad`로 채운 값  

| Param | Type |
| --- | --- |
| length | <code>Number</code> | 
| pad | <code>String</code> \| <code>Array</code> | 

<a name="padEnd"></a>

## padEnd(length, pad) ⇒ <code>String</code> \| <code>Array</code>
**Kind**: global function  
**Returns**: <code>String</code> \| <code>Array</code> - `this.wrap`을 `length`만큼 `pad`로 채운 값  

| Param | Type |
| --- | --- |
| length | <code>Number</code> | 
| pad | <code>String</code> \| <code>Array</code> | 

<a name="padStart"></a>

## padStart(length, pad) ⇒ <code>String</code> \| <code>Array</code>
**Kind**: global function  
**Returns**: <code>String</code> \| <code>Array</code> - `this.wrap`을 `length`만큼 `pad`로 채운 값  

| Param | Type |
| --- | --- |
| length | <code>Number</code> | 
| pad | <code>String</code> \| <code>Array</code> | 

<a name="pop"></a>

## pop(idx) ⇒ <code>Array</code>
배열의 `idx`번째 요소를 제거한 배열을 반환합니다. 음수 인덱스는 배열의 끝에서부터의 거리로 계산됩니다.

**Kind**: global function  
**Returns**: <code>Array</code> - `idx`번째 요소를 제거한 배열  

| Param | Type |
| --- | --- |
| idx | <code>Number</code> | 

<a name="product"></a>

## product() ⇒ <code>Any</code>
배열의 모든 요소의 곱을 반환합니다.

**Kind**: global function  
**Returns**: <code>Any</code> - 배열의 모든 요소의 곱  
<a name="productBy"></a>

## productBy(transform) ⇒ <code>Any</code>
배열의 모든 요소의 곱을 반환합니다.

**Kind**: global function  
**Returns**: <code>Any</code> - 배열의 모든 요소의 곱  

| Param | Type | Description |
| --- | --- | --- |
| transform | <code>function</code> | 요소를 변환하는 함수 |

<a name="pull"></a>

## pull() ⇒ <code>Array</code>
배열에서 주어진 요소를 제거한 배열을 반환합니다.

**Kind**: global function  
**Returns**: <code>Array</code> - 배열에서 주어진 요소를 제거한 배열  
<a name="pullAll"></a>

## pullAll(elements) ⇒ <code>Array</code>
배열에서 주어진 요소를 제거한 배열을 반환합니다.

**Kind**: global function  
**Returns**: <code>Array</code> - 배열에서 주어진 요소를 제거한 배열  

| Param | Type |
| --- | --- |
| elements | <code>Array</code> | 

<a name="push"></a>

## push(...arguments) ⇒ <code>Array</code>
`array`에 `arguments`를 추가합니다.

**Kind**: global function  
**Returns**: <code>Array</code> - `arguments`가 추가된 `array`  

| Param | Type |
| --- | --- |
| ...arguments | <code>Any</code> | 

<a name="pushAll"></a>

## pushAll(args) ⇒ <code>Array</code>
`array`에 `args`를 추가합니다.

**Kind**: global function  
**Returns**: <code>Array</code> - `args`가 추가된 `array`  

| Param | Type |
| --- | --- |
| args | <code>Array</code> | 

<a name="range"></a>

## range(start, end, step) ⇒ <code>Array</code>
start부터 end까지 step만큼 증가하는 배열을 반환한다.

**Kind**: global function  
**Returns**: <code>Array</code> - start부터 end까지 step만큼 증가하는 배열  

| Param | Type |
| --- | --- |
| start | <code>Number</code> \| <code>undefined</code> | 
| end | <code>Number</code> | 
| step | <code>Number</code> \| <code>undefined</code> | 

<a name="reach"></a>

## reach(viewer) ⇒ <code>undefined</code>
각 요소에 대해 반환값이 없는 `viewer` 함수를 역순으로 실행합니다.

**Kind**: global function  
**Returns**: <code>undefined</code> - `undefined`  

| Param | Type |
| --- | --- |
| viewer | <code>function</code> | 

<a name="repeat"></a>

## repeat(n, fix) ⇒ <code>String</code> \| <code>Array</code>
문자열 또는 배열을 반복합니다.

**Kind**: global function  
**Returns**: <code>String</code> \| <code>Array</code> - 반복된 문자열 또는 배열  

| Param | Type | Description |
| --- | --- | --- |
| n | <code>Number</code> | 반복 횟수 |
| fix | <code>Boolean</code> | 문자열의 길이를 고정할지 여부 |

<a name="replace"></a>

## replace(from, to) ⇒ <code>Any</code>
객체의 값 중 `from`을 `to`로 바꿉니다.

**Kind**: global function  
**Returns**: <code>Any</code> - `from`을 `to`로 바꾼 객체  

| Param | Type |
| --- | --- |
| from | <code>Any</code> | 
| to | <code>Any</code> | 

<a name="rfind"></a>

## rfind(value) ⇒ <code>Number</code>
배열에서 `value`와 일치하는 마지막 요소의 인덱스를 반환합니다.

**Kind**: global function  
**Returns**: <code>Number</code> - `value`의 인덱스, 없으면 `null`  

| Param | Type |
| --- | --- |
| value | <code>Any</code> | 

<a name="slice"></a>

## slice(start, end, step) ⇒ <code>Array</code>
배열의 [start, end) 구간에서 step만큼 건너뛴 배열을 반환합니다. Python의 slice 문법과 일치합니다.

**Kind**: global function  
**Returns**: <code>Array</code> - 배열의 [start, end) 구간에서 step만큼 건너뛴 배열  

| Param | Type | Description |
| --- | --- | --- |
| start | <code>Number</code> \| <code>undefined</code> | 시작 인덱스 (음수일 경우 배열의 끝에서부터 센 인덱스) |
| end | <code>Number</code> \| <code>undefined</code> | 끝 인덱스 (음수일 경우 배열의 끝에서부터 센 인덱스) |
| step | <code>Number</code> \| <code>undefined</code> | 건너뛸 간격 |

<a name="some"></a>

## some(condition) ⇒ <code>Boolean</code>
배열의 요소 중 하나라도 조건을 만족하는지 확인합니다.

**Kind**: global function  
**Returns**: <code>Boolean</code> - 하나라도 조건을 만족하면 `true`, 아니면 `false`  

| Param | Type |
| --- | --- |
| condition | <code>function</code> | 

<a name="startsWith"></a>

## startsWith(item) ⇒ <code>Boolean</code>
객체의 첫번째 요소와 인자로 받은 item이 같은지 비교합니다.

**Kind**: global function  
**Returns**: <code>Boolean</code> - 첫번째 요소와 인자로 받은 item이 같으면 true, 아니면 false  

| Param | Type |
| --- | --- |
| item | <code>Any</code> | 

<a name="sum"></a>

## sum() ⇒ <code>Any</code>
배열의 모든 요소의 합을 반환합니다.

**Kind**: global function  
**Returns**: <code>Any</code> - 배열의 모든 요소의 합  
<a name="sumBy"></a>

## sumBy(transform) ⇒ <code>Any</code>
배열의 모든 요소의 합을 반환합니다.

**Kind**: global function  
**Returns**: <code>Any</code> - 배열의 모든 요소의 합  

| Param | Type | Description |
| --- | --- | --- |
| transform | <code>function</code> | 요소를 변환하는 함수 |

<a name="tail"></a>

## tail() ⇒ <code>Any</code>
배열의 마지막 원소를 반환합니다.

**Kind**: global function  
**Returns**: <code>Any</code> - 배열의 마지막 원소  
<a name="toCaseFormat"></a>

## toCaseFormat(format) ⇒ <code>String</code>
문자열을 대소문자 변환하여 반환합니다.

**Kind**: global function  
**Returns**: <code>String</code> - 대소문자 변환된 문자열  

| Param | Type | Description |
| --- | --- | --- |
| format | <code>String</code> | 'u' or 'U' or 'd' or 'D'로 구성된 문자열 |

<a name="toLower"></a>

## toLower() ⇒ <code>String</code>
소문자로 변환

**Kind**: global function  
**Returns**: <code>String</code> - 소문자로 변환된 문자열  
<a name="toUpper"></a>

## toUpper() ⇒ <code>String</code>
대문자로 변환

**Kind**: global function  
**Returns**: <code>String</code> - 대문자로 변환된 문자열  
<a name="trim"></a>

## trim(chars) ⇒ <code>String</code>
문자열의 앞뒤에 지정된 문자들을 제거합니다.

**Kind**: global function  
**Returns**: <code>String</code> - 문자열 앞뒤로 `chars`로 지정된 문자들을 제거한 문자열을 반환합니다.  

| Param | Type |
| --- | --- |
| chars | <code>String</code> | 

<a name="trimLeft"></a>

## trimLeft(chars) ⇒ <code>String</code>
문자열의 앞에 지정된 문자들을 제거합니다.

**Kind**: global function  
**Returns**: <code>String</code> - 문자열 앞으로 `chars`로 지정된 문자들을 제거한 문자열을 반환합니다.  

| Param | Type |
| --- | --- |
| chars | <code>String</code> | 

<a name="trimRight"></a>

## trimRight(chars) ⇒ <code>String</code>
문자열의 뒤에 지정된 문자들을 제거합니다.

**Kind**: global function  
**Returns**: <code>String</code> - 문자열 뒤로 `chars`로 지정된 문자들을 제거한 문자열을 반환합니다.  

| Param | Type |
| --- | --- |
| chars | <code>String</code> | 

<a name="type"></a>

## type(obj) ⇒ <code>String</code>
객체의 타입 이름을 반환합니다.

**Kind**: global function  
**Returns**: <code>String</code> - `obj`의 타입 이름  

| Param | Type |
| --- | --- |
| obj | <code>Any</code> | 

<a name="unique"></a>

## unique() ⇒ <code>Array</code>
배열의 중복된 요소를 제거합니다.

**Kind**: global function  
**Returns**: <code>Array</code> - 중복된 요소가 제거된 배열  
<a name="uniqueBy"></a>

## uniqueBy(by) ⇒ <code>Array</code>
배열의 `by` 함숫값이 중복된 요소를 제거합니다.

**Kind**: global function  
**Returns**: <code>Array</code> - 중복된 요소가 제거된 배열  

| Param | Type |
| --- | --- |
| by | <code>function</code> | 

<a name="values"></a>

## values() ⇒ <code>Set</code> \| <code>Array</code>
객체의 값들을 반환합니다. Array, String은 Array로, Object, Set, Map은 Set으로 반환합니다.

**Kind**: global function  
**Returns**: <code>Set</code> \| <code>Array</code> - 값들의 컨테이너  
