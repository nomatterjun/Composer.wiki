## Item

|Name      |Description                     |Parameters   |
|----------|--------------------------------|-------------|
|full      |하나의 Cell로 화면을 꽉 채우는 형태의 Item    |contentInsets|
|listRow   |List의 형태처럼 가로로 꽉 찬 형태의 Item     |contentInsets, height|
|grid      |개별 크기의 사이즈를 가진 형태의 Item         |contentInsets, height, width|


## Group

|Name      |Description                     |Parameters   |
|----------|--------------------------------|-------------|
|full      |하나의 Cell로 화면을 꽉 채우는 형태의 Group   |contentInsets, innerGroup|
|singleFullList|하나의 Cell이 가로를 꽉 채우는 단일 아이템 Group|height, contentInsets, innerGroup|
|grid      |가로를 꽉 채우는 바둑판 형태의 Group         |contentInsets, height, innerGroup, numberOfItems, spacing|
|flow      |화면의 너비를 꽉 채우며 가로로 나열되는 아이템들을 담는 Group|contentInsets, height, innerGroup, numberOfItems, spacing|
|list      |화면의 너비를 꽉 채우며 세로로 나열되는 아이템들을 담는 Group|contentInsets, innerGroup, numberOfItems, spacing, width|
|custom    |모든 레이아웃 값을 직접 설정하여 사용하는 Group   |contentInsets, direction, height, innerGroup, numberOfItems, spacing, width|


## Section

|Name      |Description                     |Parameters   |
|----------|--------------------------------|-------------|
|base      |기본적으로 사용되는 Section              |boundaryItems, contentInsets, decorationItems, orthogonalScrolling, spacing|


## Boundary Items (Header & Footer)

|Name  |Description             |Parameters                                      |
|------|------------------------|------------------------------------------------|
|header|Section의 상단에 위치하는 Header|alignment, contentInsets, height, isPinned, kind|
|footer|Section의 하단에 위치하는 Footer|alignment, contentInsets, height, kind          |


## Decoration Item

|Name      |Description                     |Parameters   |
|----------|--------------------------------|-------------|
|background|Section의 배경을 꾸며주는 BackgroundView|kind         |

