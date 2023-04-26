<a name="add"></a>

## add
```js
_(this).add(item)
```
`wrap`에 `item`을 추가합니다.

**this**: <code>Array\|String</code>  
**Params**

- item <code>Any</code>

**Returns**: <code>Array</code> \| <code>String</code> - `item`을 `wrap`에 추가한 값  
**Example**  
```js
_(range(3)).add(3) // [0, 1, 2, 3]
_('abc').add('d') // 'abcd'
```
<a name="at"></a>

## at
```js
_(this).at(index)
```
`at`은 배열의 특정 인덱스에 있는 요소를 반환합니다. 음수 인덱스는 배열의 끝에서부터 요소를 반환합니다.

**Params**

- index <code>Number</code>

**Returns**: <code>Any</code> - `array`의 `index`번째 요소  
<a name="chuck"></a>

## chuck
```js
_(this).chuck(size)
```
배열을 지정한 크기로 나누어 반환합니다.

**Params**

- size <code>Number</code>

**Returns**: <code>Array</code> - 배열을 `size`개씩 나눈 배열  
<a name="compact"></a>

## compact
```js
_(this).compact(array)
```
falsy한 값을 제거한 배열를 반환합니다.

**Params**

- array <code>Array</code>

**Returns**: <code>Array</code> - 배열에서 falsy한 값이 제거된 배열  
<a name="count"></a>

## count
```js
_(this).count(item)
```
배열에 `item`이 몇개 있는지 반환합니다.

**Params**

- item <code>Any</code>

**Returns**: <code>Number</code> - `item`의 개수  
<a name="countBy"></a>

## countBy
```js
_(this).countBy(itemby)
```
배열에 `item`이 몇개 있는지 반환합니다.

**Params**

- item <code>Any</code>
- by <code>function</code> - `item`과 비교할 함수

**Returns**: <code>Number</code> - `item`의 개수  
<a name="each"></a>

## each
```js
_(this).each(viewer)
```
각 요소에 대해 반환값이 없는 `viewer` 함수를 실행합니다.

**Params**

- viewer <code>function</code>

**Returns**: <code>undefined</code> - `undefined`  
<a name="endsWith"></a>

## endsWith
```js
_(this).endsWith(item)
```
객체의 마지막 요소와 인자로 받은 item이 같은지 비교합니다.

**Params**

- item <code>Any</code>

**Returns**: <code>Boolean</code> - 마지막 요소와 인자로 받은 item이 같으면 true, 아니면 false  
<a name="equal"></a>

## equal
```js
_(this).equal(item1item2)
```
**Params**

- item1 <code>Any</code>
- item2 <code>Any</code>

**Returns**: <code>Boolean</code> - 두 값이 같으면 true, 다르면 false  
<a name="every"></a>

## every
```js
_(this).every(condition)
```
배열의 모든 요소가 조건을 만족하는지 확인합니다.

**Params**

- condition <code>function</code>

**Returns**: <code>Boolean</code> - 모든 요소가 조건을 만족하면 `true`, 아니면 `false`  
<a name="filter"></a>

## filter
```js
_(this).filter(condition)
```
객체의 요소를 조건에 맞게 필터링합니다.

**Params**

- condition <code>function</code>

**Returns**: <code>Set</code> \| <code>String</code> \| <code>Array</code> \| <code>Map</code> \| <code>Object</code> - 조건에 맞는 요소들로 이루어진 객체  
<a name="filterNot"></a>

## filterNot
```js
_(this).filterNot(condition)
```
객체에서 조건에 맞지 않는 요소들을 반환합니다.

**Params**

- condition <code>function</code>

**Returns**: <code>Set</code> \| <code>String</code> \| <code>Array</code> \| <code>Map</code> \| <code>Object</code> - 조건에 맞지 않는 요소들로 이루어진 객체  
<a name="find"></a>

## find
```js
_(this).find(value)
```
객체에서 `value`와 일치하는 첫번째 요소의 인덱스를 반환합니다.

**Params**

- value <code>Any</code>

**Returns**: <code>Number</code> - `value`의 인덱스, 없으면 `null`  
<a name="flatten"></a>

## flatten
```js
_(this).flatten()
```
배열을 한 번 평탄화 시킨다.

**Returns**: <code>Array</code> - 한 번 평탄화된 배열  
<a name="flattenAll"></a>

## flattenAll
```js
_(this).flattenAll()
```
배열을 모두 평탄화 시킨다.

**Returns**: <code>Array</code> - 모두 평탄화된 배열  
<a name="flattenDepth"></a>

## flattenDepth
```js
_(this).flattenDepth(depth)
```
배열을 지정된 깊이만큼 평탄화합니다.

**Params**

- depth <code>Number</code>

**Returns**: <code>Array</code> - `depth`번 평탄화된 배열  
<a name="format"></a>

## format
```js
_(this).format(options)
```
문자열을 포매팅합니다.

**Params**

- options <code>Object</code> | <code>Any</code> - 포맷 문자열에 대입할 값입니다.

**Returns**: <code>String</code> - 포맷 문자열을 반환합니다.  
<a name="getDepth"></a>

## getDepth
```js
_(this).getDepth()
```
배열의 깊이를 구한다.

**Returns**: <code>Number</code> - 배열의 깊이  
<a name="has"></a>

## has
```js
_(this).has(item)
```
객체에 `item`이 있는지 확인합니다.

**Params**

- item <code>Any</code>

**Returns**: <code>Boolean</code> - `item`이 있으면 `true`, 없으면 `false`  
<a name="head"></a>

## head
```js
_(this).head()
```
배열의 첫번째 요소를 반환한다.

**Returns**: <code>Any</code> - 배열의 첫번째 요소  
<a name="items"></a>

## items
```js
_(this).items()
```
객체의 요소들을 Item 객체로 변환하여 반환합니다.

**Returns**: <code>Array.&lt;Item&gt;</code> \| <code>Set.&lt;Item&gt;</code> - 객체의 요소들을 Item 객체로 변환하여 반환합니다.  
<a name="keys"></a>

## keys
```js
_(this).keys()
```
객체의 키값들을 반환합니다. Array, String은 Object, Map은 Set으로 반환합니다.

**Returns**: <code>Set</code> \| <code>Array</code> - 키값들의 컨테이너  
<a name="len"></a>

## len
```js
_(this).len(item)
```
`item`의 길이를 반환합니다.

**Params**

- item <code>Any</code>

**Returns**: <code>Number</code> - `item`의 길이  
<a name="map"></a>

## map
```js
_(this).map(transformer)
```
객체의 각 요소에 대해 주어진 함수를 호출한 결과를 모아 새로운 객체를 반환합니다.

**Params**

- transformer <code>function</code>

**Returns**: <code>Array</code> \| <code>Set</code> \| <code>String</code> \| <code>Map</code> \| <code>Object</code> - 각 요소에 대해 `transformer`를 호출한 결과를 모은 배열  
<a name="max"></a>

## max
```js
_(this).max()
```
배열의 최대값을 반환합니다.

**Returns**: <code>Any</code> - 배열의 최대값  
<a name="maxBy"></a>

## maxBy
```js
_(this).maxBy(by)
```
배열의 요소 중 `by` 함수의 반환값이 가장 큰 요소를 반환합니다.

**Params**

- by <code>function</code>

**Returns**: <code>Any</code> - `by` 함수의 반환값이 가장 큰 요소  
<a name="min"></a>

## min
```js
_(this).min()
```
배열의 최솟값을 반환합니다.

**Returns**: <code>Any</code> - 배열의 최솟값  
<a name="minBy"></a>

## minBy
```js
_(this).minBy(by)
```
배열의 요소 중 `by` 함수의 반환값이 가장 작은 요소를 반환합니다.

**Params**

- by <code>function</code>

**Returns**: <code>Any</code> - `by` 함수의 반환값이 가장 작은 요소  
<a name="pad"></a>

## pad
```js
_(this).pad(lengthpad)
```
**Params**

- length <code>Number</code>
- pad <code>String</code> | <code>Array</code>

**Returns**: <code>String</code> \| <code>Array</code> - `this.wrap`을 `length`만큼 `pad`로 채운 값  
<a name="padEnd"></a>

## padEnd
```js
_(this).padEnd(lengthpad)
```
**Params**

- length <code>Number</code>
- pad <code>String</code> | <code>Array</code>

**Returns**: <code>String</code> \| <code>Array</code> - `this.wrap`을 `length`만큼 `pad`로 채운 값  
<a name="padStart"></a>

## padStart
```js
_(this).padStart(lengthpad)
```
**Params**

- length <code>Number</code>
- pad <code>String</code> | <code>Array</code>

**Returns**: <code>String</code> \| <code>Array</code> - `this.wrap`을 `length`만큼 `pad`로 채운 값  
<a name="pop"></a>

## pop
```js
_(this).pop(idx)
```
배열의 `idx`번째 요소를 제거한 배열을 반환합니다. 음수 인덱스는 배열의 끝에서부터의 거리로 계산됩니다.

**Params**

- idx <code>Number</code>

**Returns**: <code>Array</code> - `idx`번째 요소를 제거한 배열  
<a name="product"></a>

## product
```js
_(this).product()
```
배열의 모든 요소의 곱을 반환합니다.

**Returns**: <code>Any</code> - 배열의 모든 요소의 곱  
<a name="productBy"></a>

## productBy
```js
_(this).productBy(transform)
```
배열의 모든 요소의 곱을 반환합니다.

**Params**

- transform <code>function</code> - 요소를 변환하는 함수

**Returns**: <code>Any</code> - 배열의 모든 요소의 곱  
<a name="pull"></a>

## pull
```js
_(this).pull()
```
배열에서 주어진 요소를 제거한 배열을 반환합니다.

**Returns**: <code>Array</code> - 배열에서 주어진 요소를 제거한 배열  
<a name="pullAll"></a>

## pullAll
```js
_(this).pullAll(elements)
```
배열에서 주어진 요소를 제거한 배열을 반환합니다.

**Params**

- elements <code>Array</code>

**Returns**: <code>Array</code> - 배열에서 주어진 요소를 제거한 배열  
<a name="push"></a>

## push
```js
_(this).push(...arguments)
```
`array`에 `arguments`를 추가합니다.

**Params**

- ...arguments <code>Any</code>

**Returns**: <code>Array</code> - `arguments`가 추가된 `array`  
<a name="pushAll"></a>

## pushAll
```js
_(this).pushAll(args)
```
`array`에 `args`를 추가합니다.

**Params**

- args <code>Array</code>

**Returns**: <code>Array</code> - `args`가 추가된 `array`  
<a name="range"></a>

## range
```js
_(this).range(startendstep)
```
start부터 end까지 step만큼 증가하는 배열을 반환한다.

**Params**

- start <code>Number</code> | <code>undefined</code>
- end <code>Number</code>
- step <code>Number</code> | <code>undefined</code>

**Returns**: <code>Array</code> - start부터 end까지 step만큼 증가하는 배열  
<a name="reach"></a>

## reach
```js
_(this).reach(viewer)
```
각 요소에 대해 반환값이 없는 `viewer` 함수를 역순으로 실행합니다.

**Params**

- viewer <code>function</code>

**Returns**: <code>undefined</code> - `undefined`  
<a name="repeat"></a>

## repeat
```js
_(this).repeat(nfix)
```
문자열 또는 배열을 반복합니다.

**Params**

- n <code>Number</code> - 반복 횟수
- fix <code>Boolean</code> - 문자열의 길이를 고정할지 여부

**Returns**: <code>String</code> \| <code>Array</code> - 반복된 문자열 또는 배열  
<a name="replace"></a>

## replace
```js
_(this).replace(fromto)
```
객체의 값 중 `from`을 `to`로 바꿉니다.

**Params**

- from <code>Any</code>
- to <code>Any</code>

**Returns**: <code>Any</code> - `from`을 `to`로 바꾼 객체  
<a name="rfind"></a>

## rfind
```js
_(this).rfind(value)
```
배열에서 `value`와 일치하는 마지막 요소의 인덱스를 반환합니다.

**Params**

- value <code>Any</code>

**Returns**: <code>Number</code> - `value`의 인덱스, 없으면 `null`  
<a name="slice"></a>

## slice
```js
_(this).slice(startendstep)
```
배열의 [start, end) 구간에서 step만큼 건너뛴 배열을 반환합니다. Python의 slice 문법과 일치합니다.

**Params**

- start <code>Number</code> | <code>undefined</code> - 시작 인덱스 (음수일 경우 배열의 끝에서부터 센 인덱스)
- end <code>Number</code> | <code>undefined</code> - 끝 인덱스 (음수일 경우 배열의 끝에서부터 센 인덱스)
- step <code>Number</code> | <code>undefined</code> - 건너뛸 간격

**Returns**: <code>Array</code> - 배열의 [start, end) 구간에서 step만큼 건너뛴 배열  
<a name="some"></a>

## some
```js
_(this).some(condition)
```
배열의 요소 중 하나라도 조건을 만족하는지 확인합니다.

**Params**

- condition <code>function</code>

**Returns**: <code>Boolean</code> - 하나라도 조건을 만족하면 `true`, 아니면 `false`  
<a name="startsWith"></a>

## startsWith
```js
_(this).startsWith(item)
```
객체의 첫번째 요소와 인자로 받은 item이 같은지 비교합니다.

**Params**

- item <code>Any</code>

**Returns**: <code>Boolean</code> - 첫번째 요소와 인자로 받은 item이 같으면 true, 아니면 false  
<a name="sum"></a>

## sum
```js
_(this).sum()
```
배열의 모든 요소의 합을 반환합니다.

**Returns**: <code>Any</code> - 배열의 모든 요소의 합  
<a name="sumBy"></a>

## sumBy
```js
_(this).sumBy(transform)
```
배열의 모든 요소의 합을 반환합니다.

**Params**

- transform <code>function</code> - 요소를 변환하는 함수

**Returns**: <code>Any</code> - 배열의 모든 요소의 합  
<a name="tail"></a>

## tail
```js
_(this).tail()
```
배열의 마지막 원소를 반환합니다.

**Returns**: <code>Any</code> - 배열의 마지막 원소  
<a name="toCaseFormat"></a>

## toCaseFormat
```js
_(this).toCaseFormat(format)
```
문자열을 대소문자 변환하여 반환합니다.

**Params**

- format <code>String</code> - 'u' or 'U' or 'd' or 'D'로 구성된 문자열

**Returns**: <code>String</code> - 대소문자 변환된 문자열  
<a name="toLower"></a>

## toLower
```js
_(this).toLower()
```
소문자로 변환

**Returns**: <code>String</code> - 소문자로 변환된 문자열  
<a name="toUpper"></a>

## toUpper
```js
_(this).toUpper()
```
대문자로 변환

**Returns**: <code>String</code> - 대문자로 변환된 문자열  
<a name="trim"></a>

## trim
```js
_(this).trim(chars)
```
문자열의 앞뒤에 지정된 문자들을 제거합니다.

**Params**

- chars <code>String</code>

**Returns**: <code>String</code> - 문자열 앞뒤로 `chars`로 지정된 문자들을 제거한 문자열을 반환합니다.  
<a name="trimLeft"></a>

## trimLeft
```js
_(this).trimLeft(chars)
```
문자열의 앞에 지정된 문자들을 제거합니다.

**Params**

- chars <code>String</code>

**Returns**: <code>String</code> - 문자열 앞으로 `chars`로 지정된 문자들을 제거한 문자열을 반환합니다.  
<a name="trimRight"></a>

## trimRight
```js
_(this).trimRight(chars)
```
문자열의 뒤에 지정된 문자들을 제거합니다.

**Params**

- chars <code>String</code>

**Returns**: <code>String</code> - 문자열 뒤로 `chars`로 지정된 문자들을 제거한 문자열을 반환합니다.  
<a name="type"></a>

## type
```js
_(this).type(obj)
```
객체의 타입 이름을 반환합니다.

**Params**

- obj <code>Any</code>

**Returns**: <code>String</code> - `obj`의 타입 이름  
<a name="unique"></a>

## unique
```js
_(this).unique()
```
배열의 중복된 요소를 제거합니다.

**Returns**: <code>Array</code> - 중복된 요소가 제거된 배열  
<a name="uniqueBy"></a>

## uniqueBy
```js
_(this).uniqueBy(by)
```
배열의 `by` 함숫값이 중복된 요소를 제거합니다.

**Params**

- by <code>function</code>

**Returns**: <code>Array</code> - 중복된 요소가 제거된 배열  
<a name="values"></a>

## values
```js
_(this).values()
```
객체의 값들을 반환합니다. Array, String은 Array로, Object, Set, Map은 Set으로 반환합니다.

**Returns**: <code>Set</code> \| <code>Array</code> - 값들의 컨테이너  
