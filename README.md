# Лаборатори №15 — Git workflow, PR review, CI

**Оюутны нэр:** Ж.Буянхишиг
**Оюутны код:** B232270114
**Хичээл:** F.CSA313 — Программ хангамжийн чанарын баталгаа ба тест
**Гүйцэтгэсэн хэлбэр:** Solo (ганцаарчилсан)
**Огноо:** 2026.12.18

## 1. Лабораторийн зорилго

Git workflow, Pull Request, Code Review болон Continuous
Integration ашиглан программ хангамжийн чанарыг
баталгаажуулах, хамгаалалттай main branch дээр ажиллах,
автомат шалгалтаар алдааг илрүүлэх дадлага эзэмших.

## 2. Ажилласан орчин

- Үйлдлийн систем: Windows 11, Ubuntu WSL2
- Java: OpenJDK 17.0.20.1
- Maven: Apache Maven 3.9.12
- Encoding: UTF-8
- Unit testing: JUnit 5
- Static analysis: Checkstyle 3.3.1
- Coverage: JaCoCo 0.8.12
- CI: GitHub Actions
- AI review: ChatGPT, Sourcery AI

Java болон Maven-ийн дэлгэрэнгүй мэдээллийг
[versions.txt](results/versions.txt) файлд хадгалсан.

## 3. Эхлэлийн төслийн шалгалт

Starter төслийг Ubuntu WSL2 орчинд задалж,
mvn -B verify командаар шалгасан.

| Үзүүлэлт | Үр дүн |
|---|---|
| Нийт тест | 4 |
| Passed | 4 |
| Failed | 0 |
| Errors | 0 |
| Checkstyle | PASSED |
| JaCoCo | PASSED |
| Build | SUCCESS |

Үр дүн: [mvn-verify-start.txt](results/mvn-verify-start.txt)

## 4. Part 1 — Main branch хамгаалалт

GitHub дээр lab15-sqat нэртэй repository үүсгэж,
Protect main нэртэй ruleset тохируулсан.

### Ruleset тохиргоо

| Тохиргоо | Утга |
|---|---|
| Enforcement status | Active |
| Target branch | Default (main) |
| Bypass list | Empty |
| Restrict deletions | Enabled |
| Block force pushes | Enabled |
| Require a pull request before merging | Enabled |
| Required approvals | 0 (Solo) |
| Require status checks to pass | Enabled |
| Required status check | build |
| Require branches to be up to date | Enabled |

Ганцаарчилсан хувилбараар ажилласан тул required approvals
утгыг 0 болгосон. Өөрийн PR-д approve өгөхийн оронд
self-review хийж inline comment ашигласан.

### Direct push туршилт

Main branch дээр шууд commit хийж push хийхэд
GitHub дараах алдааг буцаасан.

    remote: error: GH013: Repository rule violations found for refs/heads/main.
    remote: - Changes must be made through a pull request.
    remote: - Required status check "build" is expected.

Шууд push амжилтгүй болсон нь branch хамгаалалт
зөв ажиллаж байгааг баталсан.

Үүний дараа git reset --hard origin/main командаар
локал main branch-ийг анхны төлөвт буцаасан.

Нотолгоо:
[direct-push-rejected.txt](results/direct-push-rejected.txt)

## 5. Part 2 — PR #1: Multiply and Divide

- Branch: feature/multiply-divide
- PR: https://github.com/Buyka1108/lab15-sqat/pull/1
- Төлөв: Merged

Calculator класст multiply(int a, int b) болон
divide(int a, int b) функцүүдийг нэмсэн.

Multiply функц хоёр бүхэл тоог үржүүлнэ.
Divide функц бүхэл хуваалт гүйцэтгэнэ.
Хуваарь 0 үед IllegalArgumentException шиднэ.

### Нэмсэн тестүүд

| Тест | Хүлээгдэх үр дүн |
|---|---|
| multiply(3, 4) | 12 |
| multiply(5, 0) | 0 |
| multiply(-3, 4) | -12 |
| divide(10, 2) | 5 |
| divide(-7, 2) | -3 |
| divide(10, 0) | IllegalArgumentException |
| divide(0, 5) | 0 |

Эхний commit дээр нийт 10 тест амжилттай болсон.
Review-ийн дараа нэмэлт boundary test оруулж,
нийт 11 тест амжилттай болсон.

### PR1 commit

| Commit | Тайлбар |
|---|---|
| fcfbcfe | Multiply, divide болон тест нэмсэн |
| 649c9ed | Zero numerator boundary test нэмсэн |

Үр дүн:

- [mvn-verify-pr1.txt](results/mvn-verify-pr1.txt)
- [mvn-verify-pr1-review.txt](results/mvn-verify-pr1-review.txt)

## 6. Part 3 — Code review

Review checklist-ийн дараах зургаан чиглэлийг ашигласан.

1. Correctness
2. Tests
3. Readability
4. Security
5. Design
6. Process

PR1 дээр нэг цагийн дараа self-review хийж,
хоёр inline comment бичсэн.

### PR1 review үр дүн

| Олдвор | Checklist чиглэл | Author response |
|---|---|---|
| Integer overflow үүсэх боломжтой | Correctness | Java int төрлийн стандарт үйлдлийг хэвээр хадгалсан. Overflow боловсруулах нэмэлт шаардлага тодорхойлогдоогүй. |
| Хүртвэр 0 байх тест дутуу | Tests | Accept. divide(0, 5) тест нэмсэн. |

Integer overflow нь бодит эрсдэл боловч энэ лабораторийн
үндсэн шаардлагад overflow боловсруулах тусгай нөхцөл
тодорхойлоогүй тул одоогийн int үйлдлийг хэвээр хадгалсан.

Review-ийн дараах тестийн үр дүн:

- Tests run: 11
- Failures: 0
- Errors: 0
- BUILD SUCCESS

CI ногоон болсны дараа PR1-ийг merge хийсэн.

### AI review

ChatGPT болон Sourcery AI ашиглан кодын өөрчлөлтийг
нэмэлтээр шинжилсэн.

Sourcery AI нь үржүүлэх үйлдлийн integer overflow
болон Integer.MIN_VALUE / -1 хуваалтын overflow
үүсэх боломжийг тэмдэглэсэн.

Self-review болон AI review-ийн үр дүнг харьцуулахад
overflow эрсдэл давхцаж байсан.

AI review-ийн дэлгэрэнгүй:
[review-ai.md](review-ai.md)

## 7. Part 4 — PR #2: CI gate туршилт

- Branch: feature/percent
- PR: https://github.com/Buyka1108/lab15-sqat/pull/2
- Төлөв: Merged

Percent функц нэмэхдээ CI-ийн хамгаалалтын
ажиллагааг RED -> RED -> GREEN дарааллаар туршсан.

### 7.1. Commit 1 — Checkstyle RED

Commit: cf54bcf

Зориудаар Checkstyle зөрчилтэй код оруулсан.

    public double Percent_Of(int a, int b) {
        if (b == 0) return 0;
        return a*100.0/b;
    }

Үр дүнд нь 6 Checkstyle зөрчил илэрсэн.

    You have 6 Checkstyle violations.
    BUILD FAILURE

GitHub Actions дээр build амжилтгүй болж,
PR merge хийх боломжгүй болсон.

Нотолгоо:
[pr2-1-checkstyle.txt](results/pr2-1-checkstyle.txt)

### 7.2. Commit 2 — Coverage RED

Commit: 4acc251

Функцийн нэршил, хаалт болон зайны алдааг зассан.
Энэ commit дээр шинэ тест нэмээгүй.

Checkstyle амжилттай болж, өмнөх 11 тест бүгд тэнцсэн.
Гэвч шинэ percentOf функц тестлэгдээгүй тул
JaCoCo coverage gate амжилтгүй болсон.

    Rule violated for bundle lab15-review-ci:
    lines covered ratio is 0.70, but expected minimum is 0.80

    Coverage checks have not been met.
    BUILD FAILURE

Шугамын хамралт 70% байсан бөгөөд шаардлагатай
80%-ийн босгыг хангаагүй.

Нотолгоо:
[pr2-2-coverage.txt](results/pr2-2-coverage.txt)

### 7.3. Commit 3 — GREEN

Commit: d4a08cd

Percent функцэд гурван JUnit тест нэмсэн.

| Тест | Хүлээгдэх үр дүн |
|---|---|
| percentOf(1, 4) | 25.0 |
| percentOf(10, 0) | 0.0 |
| percentOf(0, 5) | 0.0 |

    Tests run: 14, Failures: 0, Errors: 0, Skipped: 0
    All coverage checks have been met.
    BUILD SUCCESS

Checkstyle, JUnit болон JaCoCo шалгалтууд
бүгд амжилттай болсон.

Нотолгоо:
[pr2-3-green.txt](results/pr2-3-green.txt)

### 7.4. Commit 4 — Self-review сайжруулалт

Commit: 89d984b

| Олдвор | Checklist чиглэл | Author response |
|---|---|---|
| Хуваарь 0 үед 0 буцаах нөхцөлийн тайлбар дутуу | Readability | Accept. Javadoc тайлбар нэмсэн. |
| Бутархай хувийн үр дүнгийн тест дутуу | Tests | Accept. percentOf(1, 8) == 12.5 тест нэмсэн. |

Хоёр inline comment-д хариулж,
хоёр саналыг кодод тусгасан.

    Tests run: 15, Failures: 0, Errors: 0, Skipped: 0
    All coverage checks have been met.
    BUILD SUCCESS

Нотолгоо:
[mvn-verify-pr2-review.txt](results/mvn-verify-pr2-review.txt)

### 7.5. CI үр дүнгийн нэгтгэл

| Commit | Checkstyle | JUnit | JaCoCo | CI |
|---|---|---|---|---|
| cf54bcf | FAIL | Not run | Not run | RED |
| 4acc251 | PASS | 11 PASS | FAIL (70%) | RED |
| d4a08cd | PASS | 14 PASS | PASS | GREEN |
| 89d984b | PASS | 15 PASS | PASS | GREEN |

## 8. Maven lifecycle ба CI gate

Maven verify ажиллах үед validate, compile,
test, package, verify үе шатууд дарааллаар ажиллана.

Checkstyle нь validate шатанд кодын хэв маягийг шалгана.
Checkstyle алдаа гарвал дараагийн тест болон coverage
шалгалтууд ажиллахгүй.

Surefire нь test шатанд JUnit тестүүдийг ажиллуулна.
Тест амжилтгүй бол build зогсоно.

JaCoCo нь verify шатанд шугамын хамралтыг шалгана.
Тестүүд бүгд амжилттай байсан ч хамралт 80%-иас
бага бол build амжилтгүй болно.

GitHub Actions дээр build status check амжилтгүй
бол хамгаалалттай main branch руу merge хийхгүй.

## 9. Эцсийн үр дүн

| Үзүүлэлт | Үр дүн |
|---|---|
| Нийт тест | 15 |
| Passed | 15 |
| Failed | 0 |
| Errors | 0 |
| Skipped | 0 |
| Checkstyle | PASSED |
| JaCoCo coverage gate | PASSED |
| Required coverage | 80% |
| Build | SUCCESS |
| PR1 | Merged |
| PR2 | Merged |
| Main branch protection | Active |

## 10. Дүгнэлт

Энэхүү лабораторийн ажлаар Git workflow болон хамгаалалттай
main branch ашиглан кодын өөрчлөлтийг удирдах дадлага эзэмшсэн.
Pull Request болон code review нь автомат тестээр шууд
илрэхгүй хязгаарын утга, тайлбар болон тестийн дутуу
тохиолдлуудыг илрүүлэхэд ач холбогдолтой байлаа.
Checkstyle нь кодын нэршил, хаалт, зайны алдааг
автоматаар илрүүлсэн.
JaCoCo нь бүх тест амжилттай байсан ч шинэ функцийн
тестийн хамралт хангалтгүй байгааг илрүүлсэн.
Жижиг хэмжээтэй PR ашигласнаар өөрчлөлтийг ойлгох,
алдааг засах болон CI үр дүнг хянахад хялбар болсон.
AI review нь нэмэлт эрсдэлийг илрүүлэхэд тусалсан боловч
олдворыг шаардлагатай харьцуулан үнэлэх хэрэгтэйг ойлгосон.
Цаашид хичээлийн төслүүддээ branch protection,
code review болон автомат CI шалгалтыг ашиглана.

## 11. Локал ажиллуулах

    mvn -B verify

## 12. Repository

https://github.com/Buyka1108/lab15-sqat

