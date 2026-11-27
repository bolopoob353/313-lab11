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
 
 
 

