# HD Wallet

The HD wallet functions are provided by the HDWallet class.

If you use the browser bundle you can access it as:
``` javascript
Metaverse.HDWallet
```

For nodejs you can import it as
```
const { HDWallet } = require('./lib')
```

## Generate new backup words
```
console.log(HDWallet.generateMnemonic()) // default english
// fold tail simple strike dress salt away satisfy sorry relief silent beyond route olympic carpet motor liquid together knife hollow original jelly antenna project

console.log(HDWallet.generateMnemonic('chinese_simplified'))
// 碍 掩 涉 礼 思 杂 舞 谷 部 们 鼻 翻 行 杯 江 副 双 机 龙 幼 印 压 桥 浆

console.log(HDWallet.generateMnemonic('chinese_traditional'))
// 酷 飲 無 敏 陪 充 齒 紳 烏 腦 晶 抹 逮 濱 布 乘 概 層 沫 飾 籠 蓄 陶 騙

console.log(HDWallet.generateMnemonic('french'))
// cascade oiseau moelleux flocon vision farouche blanchir abyssal ligoter défensif malaxer fiole corniche miette aquarium torpille cachette opaque chose extensif gratuit méditer respect étoffer

console.log(HDWallet.generateMnemonic('spanish'))
// maldad pulpo lástima pálido típico aprender agitar enorme pintor pesca tapete náusea envío pezuña avance flujo forma agonía sodio botín juzgar orca espuma óptica

console.log(HDWallet.generateMnemonic('japanese'))
// いれもの　たわむれる　ねんちゃく　らくだ　うくれれ　ひほう　しゃうん　きさい　ひれい　まぬけ　みかた　ぐこう　じどう　くしょう　ばいばい　つごう　よろしい　うせつ　ざっそう　ねんきん　すべる　こぐま　えきたい　ずっと

console.log(HDWallet.generateMnemonic('korean'))
// 기침 암시 남산 공통 독일 통로 영웅 정장 그룹 옷차림 전세 출판 강남 수컷 아시아 명의 수건 법적 냉면 집안 정지 꽃잎 병아리 공통
```

## Validate backup words
```
console.log(HDWallet.validateMnemonic('fold tail simple strike dress salt away satisfy sorry relief silent beyond route olympic carpet motor liquid together knife hollow original jelly antenna project'))
// true
```

## Create HD wallet object from backup words
```
const hd = HDWallet.fromMnemonic("fold tail simple strike dress salt away satisfy sorry relief silent beyond route olympic carpet motor liquid together knife hollow original jelly antenna project")
```

## Get addresses from wallet object
The path can be specified as a string or as a number. In case of a number it will get the addresses for the direct children of the hd wallets root node.
```
const hd.getAddress('m/0/1')
```