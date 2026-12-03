## Лаборатори №11: Mutation testing — PIT

Оюутны нэр: Ё.Болормаа
Оюутны код: B222270050

## Орчин
bolopoo@Ubuntu:~$ java -version
openjdk version "17.0.21.0.3" 2026-10-24
OpenJDK Runtime Environment (build 17.0.21.0.3+1-1-26.04.1-Ubuntu)
OpenJDK 64-Bit Server VM (build 17.0.21.0.3+1-1-26.04.1-Ubuntu, mixed mode, sharing)

bolopoo@Ubuntu:~$ mvn -version
Apache Maven 3.9.12
Maven home: /usr/share/maven
Java version: 17.0.21.0.3, vendor: Ubuntu, runtime: /usr/lib/jvm/java-17-openjdk-amd64
Default locale: en_US, platform encoding: UTF-8
OS name: "linux", version: "7.0.0-42-generic", arch: "amd64", family: "unix"


## Эхний хэмжилт
JaCoCo: Line 100% (25/25), Branch 38/41
PIT: >> Generated 63 mutations Killed 17 (27%), Test strength 27% — гаралт: results/pit-start.txt

Ажиглалт:
 JaCoCo-ийн Line Coverage 100% боловч PIT-ийн Mutation Coverage ердөө 27% (63 мутантаас 17-г нь алсан) байна. Хамралт нь тест кодыг ажиллуулсан эсэхийг хэлдэг бол mutation score нь кодын зан төлөв өөрчлөгдөхөд тест илрүүлж чадаж байгаа эсэхийг хэлдэг. Одоогийн тестүүд зөвхөн assertNotNull, мужийн шалгалт хийдэг тул кодыг бүрэн хамарч байгаа ч буруу утга буцаахыг ялгаж чадахгүй байна.
 
## A. Амьд мутантуудын ангилал
Эхний хэмжилтээр 46 мутант амьд үлдсэн (results/survivors-start.txt). Бүгд бодит зан төлөвийг өөрчилдөг тул "Тест дутуу" гэж ангилсан, equivalent мутант олдоогүй.

|Мөр|Мутаци (PIT-ийн тайлбар)|Ангилал ба үндэслэл|Арга хэмжээ|
|---|---|---|--|
|20(2)|changed conditional boundary (score < 0 -> <=, score > 100 -> >=)|Тест дутуу: 0 ба 100 хүчинтэй оноо мөртлөө алдаа шиднэ.|letterGrade(0)="F", letterGrade(100)="A"|
|23(4)|changed conditional boundary (>=90→>); replaced comparison check with false / true; replaced return value with ""|Тест дутуу: 90 оноо, дүнгийн үсэг өөрчлөгдөх нь бодит зан төлөвийг өөрчилдөг, харин assertNotNull үүнийг барьж чадахгүй.|letterGrade(90)="A", (89.99)="B", яг утгын assertEquals|
|24(4)|мөр 23-тай ижил төрлүүд (>=80, "B")|Тест дутуу: ижил шалтгаан.|(80)="B", (79.99)="C"|
|25(4)|мөр 23-тай ижил төрлүүд (>=70, "C")|Тест дутуу |(70)="C", (69.99)="D"|
|26(4)|мөр 23-тай ижил төрлүүд (>=60, "D")|Тест дутуу |(60)="D", (59.99)="F"|
|27(1)|replaced return value with "" | Тест дутуу: "F" буцаах эсэхийг шалгаагүй, зөвхөн null биш гэдгийг шалгасан.| assertEquals("F", ...) |
|36(1) | Changed switch default to be first case |Тест дутуу: F дүн "A"-ийн салаанд орвол голч 4 оноо нэмэгдэнэ, gpa(40)-ийг зөвхөн 0-4 мужаар шалгасан тул мэдэгдээгүй.| gpa({30})=0.0|
|38(1)| Replaced double addition with subtraction (B: += 3) | Тест дутуу: {95,85} дээр (4-3)/2=0.5 нь мужид багтаж алдаа үл мэдэгдэв.|gpa({85})=3.0|
|40(1)| Replaced double addition with subtraction (D: += 1)|Тест дутуу: ижил шалтгаан.|gpa({65})=1.0|
|44(1)| replaced double return with 0.0| Тест дутуу: 0.0 нь мужид багтах тул утга шалгаагүй.|assertEquals(3.5, gpa({95,85}), 1e-9) |
|48(3)| changed conditional boundary (×2); removed conditional - replaced comparison check with true|Тест дутуу: gpa=0, credits=0 хүчинтэй утга, мөн сөрөг gpa-г тестлээгүй.| scholarship(0,0,false)=0, (-0.1,...) алдаа|
|51(2)| removed conditional - replaced equality check with false / true|Тест дутуу: зөрчилтэй бол 0 гарах тул бодит зан төлөв өөрчлөгдөнө, тест зөвхөн 0..100 мужийг шалгасан.|(4.0,20,true)=0 ба (4.0,20,false)=100|
|52(7)|changed conditional boundary (×2); replaced comparison check with false (×2) / true (×2); replaced int return with 0| Тест дутуу: 100-ыг 0 болгох ч, заагийн утга өөрчлөх ч мужийн шалгалтад баригдахгүй.|(3.8,15)=100, (3.8,14)=70, (3.79,15)=70|
|53(7)|мөр 52-той ижил төрлүүд (gpa>=3.4, credits>=12, 70)| Тест дутуу: ижил шалтгаан.| (3.4,12)=70, (3.4,11)=50, (3.39,12)=50|
|54(4)| changed conditional boundary; replaced comparison check with false / true; replaced int return with 0| Тест дутуу: ижил шалтгаан. | (3.0,0)=50, (2.99,20)=0|


## B. Тестүүдээ хүчтэй болгох

| Хэмжилт | Generated | Killed | Mutation Coverage | Test strength | Файл |
|---|---|---|---|---|---|
| Эхлэл | 63 | 17 | 27% | 27% | `results/pit-start.txt` |
| B1 (яг утгын assertion) | 63 | 45 | 71% | 71% | `results/pit-B1.txt` |
| B2 (зааг утгууд) | 63 | 63 | 100% | 100% | `results/pit-B2.txt` |

**B1.** `assertNotNull` болон мужийн шалгалтуудыг яг утгын `assertEquals` болгосон (letterGrade-ийн дүн бүр, gpa-гийн голч, scholarship-ийн хувь). Үр дүнд `replaced return value`, `Math`, `Switch` болон `RemoveConditional_EQUAL` төрлийн мутантууд бүгд баригдаж Mutation Coverage 27%-иас 71% болсон. Харин `changed conditional boundary` төрлийн 14 мутантаас 13 нь амьд үлдсэн (`results/pit-B1.txt`). 

**B2.** Зааг утгын тестүүд нэмсэн: letterGrade-д 100, 90/89.99, 80/79.99, 70/69.99, 60/59.99, 0; scholarship-д (3.8, 15), (3.8, 14), (3.79, 15), (3.4, 12), (3.4, 11), (3.39, 12), (3.0, 0), (2.99, 20); оролтын хязгаарт gpa 0 ба 4, credits 0, мөн хүчингүй оролт (-0.01, 100.01, 4.1, -0.1, credits -1). Мөн gpa-гийн switch-ийн бүх үсэгт дүнг (A-F) тус тусад нь шалгасан. Үр дүнд Mutation Coverage 100% (63/63), Test strength 100% болсон. Equivalent мутант үлдээгүй тул хасах тооцоо хийх шаардлагагүй.

Line Coverage бүх хэмжилтэд 25/25 (100%) хэвээр байсан, өөрөөр хэлбэл тестийг сайжруулахад хамралт өөрчлөгдөөгүй, харин mutation score 27% → 71% → 100% өссөн.

Эцсийн PIT тайлан:

![PIT final](images/pit-final.png)
 
## C. Гар мутант
**Гар мутант.** `scholarship()` доторх `gpa >= 3.8`-г `gpa > 3.8` болгосон. Гаралт: `results/mvn-test-manual-mutant.txt`.

- Унасан тест: `ScholarshipCalculatorTest.scholarship_boundaries`
- Алдааны мөр: `expected: <100> but was: <70>`
- `Tests run: 11, Failures: 1`

3.8 голчтой, 15 кредиттэй оюутанд 100% тэтгэлэг олгох ёстой боловч мутацитай код 70 буцаасан. B2-д нэмсэн зааг утгын тест үүнийг барьсан. 

**Өөрийн equivalent мутант.** `gpa()` доторх `scores.length == 0`-г `scores.length < 1` болгосон. Массивын урт хамгийн багадаа 0 байдаг тул `== 0` ба `< 1` нь ямар ч оролтод ижил үр дүн өгдөг. Зан төлөв өөрчлөгдөхгүй тул ямар ч тест үүнийг барьж чадахгүй, 11 тест бүгд ногоон хэвээр байсан (`results/mvn-test-equivalent-mutant.txt`, `Failures: 0`, `BUILD SUCCESS`). 

## Дүгнэлт

Line Coverage нь тестийн үед код ажилласан мөрийг тоолдог бол mutation score нь кодыг зориудаар эвдэхэд тест үүнийг илрүүлж чадаж байгаа эсэхийг хэмждэг. эхний тестийн багц Line 100% (25/25) хамралттай мөртлөө PIT-ээр 63 мутантаас ердөө 17-г нь (27%) алсан нь хамралт өндөр байх нь тест сайн гэсэн үг биш гэдгийг харуулсан. Шалтгаан нь `assertNotNull`, мужийн шалгалт зэрэг сул assertion-ууд кодыг ажиллуулдаг ч буруу утгыг ялгаж чаддаггүйд байсан. Assertion-уудыг яг утгын болгосноор score 71% болж, зааг утгын тест нэмсний дараа 100% хүрсэн. Гар мутантын туршилтаар `gpa >= 3.8`-г `>`-ээр сольход B2-ийн тест унасан нь сайжруулсан тестүүд бодитоор ажиллаж байгааг баталсан. Хиймэл оюун ухаанаар тест бичүүлэхэд хамралт хурдан өндөр болох боловч assertion нь сул, зааг утга орхигдсон байх эрсдэлтэй, AI кодыг ажиллуулах тест бичихэд сайн ч алдааг илрүүлэх эсэхийг өөрөө шалгадаггүй. Тиймээс AI-ийн бичсэн тестийг mutation score-оор шалгаж, амьд үлдсэн мутантуудыг буцааж өгч сайжруулах хэрэгтэй. Equivalent мутант нь ямар ч тестээр баригдахгүй тул 100% хүрэхгүй байх тохиолдол байж болох бөгөөд тэдгээрийг гараар ялгаж үндэслэх шаардлагатай. Иймээс чанарыг хамралтаар биш, mutation score-оор хэмжих нь илүү найдвартай гэж дүгнэв.


