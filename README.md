<p align="center">
  <img src="logo.png" alt="STORM PAINT" width="128" height="128"/>
</p>

<h1 align="center">STORM PAINT</h1>

<p align="center">
  <img src="https://img.shields.io/badge/%D0%AF%D0%B7%D1%8B%D0%BA-Python-3b82f6?style=for-the-badge&logo=python&logoColor=white" alt="Язык Python"/>
  <img src="https://img.shields.io/badge/%D0%9F%D0%BB%D0%B0%D1%82%D1%84%D0%BE%D1%80%D0%BC%D0%B0-Windows-06b6d4?style=for-the-badge" alt="Платформа Windows"/>
  <img src="https://img.shields.io/badge/%D0%A1%D0%B1%D0%BE%D1%80%D0%BA%D0%B0-EXE_%26_Batch-8b5cf6?style=for-the-badge&logo=gnubash&logoColor=white" alt="Сборка EXE & Batch"/>
  <img src="https://img.shields.io/badge/%D0%9F%D1%80%D0%BE%D1%84%D0%B8%D0%BB%D0%B8-JSON_Config-10b981?style=for-the-badge" alt="Профили JSON Config"/>
  <img src="https://img.shields.io/badge/%D0%98%D0%BD%D1%82%D0%B5%D1%80%D1%84%D0%B5%D0%B9%D1%81-Dark_%2F_Neon-ec4899?style=for-the-badge" alt="Интерфейс Dark / Neon"/>
  <img src="https://img.shields.io/badge/%D0%AD%D0%BA%D0%BE%D1%81%D0%B8%D1%81%D1%82%D0%B5%D0%BC%D0%B0-STORM_SOFT-f59e0b?style=for-the-badge" alt="Экосистема STORM SOFT"/>
</p>

## Описание

**STORM PAINT** - проект экосистемы STORM SOFT на базе Python и сценариев Windows (`.bat`), объединяющий в репозитории `STORM_PAINT` основной модуль `stormcalculator.py`, конфигурационные профили `storm_config.json` и `storm_config_ultimate.json`, каталоги `Sources` и `Files`, а также автономную сборку в исполняемый файл для Windows. Согласно документации и составу проекта, функциональное ядро ориентировано на инженерные, программистские и научные вычисления с произвольной точностью, перевод систем счисления (HEX, DEC, OCT, BIN) с побитовыми операциями, построение графиков функций, ведение истории с именованными переменными и быструю конвертацию физических величин в адаптивном интерфейсе Dark/Neon.

## Происхождение и форки

Оригинальная разработка в рамках экосистемы утилит STORM SOFT. В репозитории `STORM_PAINT` находятся модуль `stormcalculator.py`, каталоги `Sources` и `Files`, а также конфигурации и пакетные сценарии запуска и сборки для Windows.

## Описание технологического стека

- **Языки и сценарии**: Python (основной модуль `stormcalculator.py` и язык репозитория) и пакетные файлы Windows Batch (`run.bat`, `build.bat`); в исходном описании также указан стек C# (.NET) для настольной архитектуры.
- **Графический интерфейс и ресурсы**: адаптивная тема Dark/Neon, графика и значки приложения (`app.ico`, `logo.png`, `stormcalculator.ico`, `stormcalculator.jpg`), а также упоминаемые в документации компоненты WPF, XAML, OxyPlot и SkiaSharp.
- **Математический движок**: вычисления произвольной точности (BigInteger, QuadPrecision Float) и парсер выражений на базе алгоритма сортировочной станции Дейкстры (Shunting-Yard / AST).
- **Конфигурация и упаковка**: JSON-профили (`storm_config.json`, `storm_config_ultimate.json`), исходные каталоги (`Sources`, `Files`) и сборка в исполняемый файл `.exe` для Windows.

## Ключевые возможности

- **Режим программиста**: мгновенный перевод значений между системами счисления Hexadecimal, Decimal, Octal и Binary с визуализацией битовой сетки (8, 16, 32, 64-bit) и полным набором побитовых операций (AND, OR, XOR, NOT, SHL, SHR, ROL, ROR).
- **Инженерные и тригонометрические расчеты**: поддержка вычислений произвольной точности, логарифмических, тригонометрических, гиперболических и комбинированных функций.
- **Построение графиков функций**: визуализация математических зависимостей на графическом полотне с наглядным отображением кривых.
- **История вычислений и переменные**: сохранение истории сессий, экспорт расчетов и поддержка именованных переменных и констант.
- **Конвертер физических величин**: быстрое преобразование единиц длины, массы, температуры, объемов данных, скорости и давления.
- **Гибкая настройка через JSON-профили**: внешние конфигурации `storm_config.json` и `storm_config_ultimate.json` для переключения рабочих пресетов и параметров среды.

## Поддерживаемые платформы и форматы

- **Операционные системы**: Windows 10 и Windows 11 (архитектуры x64, ARM64).
- **Запуск из исходного кода**: среда Python с запуском через `run.bat` или `stormcalculator.py`.
- **Автономный запуск**: портативный исполняемый файл `.exe` для Windows без ручной настройки окружения.

## Установка и запуск

- **Загрузка релиза**: скачайте исполняемый файл `STORM_PAINT_<версия>.exe` (или актуальный релизный бинарник `.exe`) из раздела **Releases** на GitHub.
- **Портативный запуск**: запустите загруженный исполняемый файл на Windows 10 или Windows 11 без дополнительной установки.
- **Запуск из исходного кода**: клонируйте репозиторий `STORM_PAINT`, при необходимости настройте `storm_config.json` или `storm_config_ultimate.json` и запустите `run.bat` (или `python stormcalculator.py`).
- **Локальная сборка**: используйте сценарий `build.bat` в корне репозитория для формирования автономного исполняемого пакета из каталогов `Sources` и `Files`.

## Благодарности

- **Программы и утилиты**: экосистема утилит STORM SOFT и инструменты автономной сборки под Windows.
- **Технологии и библиотеки**: Python, команда .NET Runtime (оптимизированные математические примитивы) и команда OxyPlot (библиотека построения графиков).
- **Алгоритмы и форматы**: сообщество открытого ПО за алгоритмы парсинга выражений методом сортировочной станции Дейкстры (Shunting-Yard / AST) и открытый формат JSON-конфигураций.
- **Дизайн-система и экосистема**: стандарты оформления STORM SOFT с адаптивной темой Dark/Neon.

## Локализация и описание на 16 языках

<details>
<summary><strong>Deutsch</strong></summary>

<div>

****STORM PAINT** - Ein Python-basiertes Windows-Werkzeug aus dem STORM SOFT-Okosystem fur Ingenieur-, Programmierer- und wissenschaftliche Berechnungen, Funktionsgraphen und Einheitenumrechnung.**

- Programmierer-Modus: Sofortige Umrechnung zwischen HEX, DEC, OCT und BIN inklusive Bit-Raster (8, 16, 32, 64 Bit) und bitweisen Operationen.
- Ingenieur- und wissenschaftliche Berechnungen mit beliebiger Genauigkeit sowie trigonometrischen, logarithmischen und hyperbolischen Funktionen.
- Funktionsplotter, Sitzungsverlauf mit Export sowie Unterstutzung fur benannte Variablen und Konstanten.
- Einheitenumrechner fur Lange, Masse, Temperatur, Datenvolumen, Geschwindigkeit und Druck.
- Flexible JSON-Konfigurationsprofile (`storm_config.json`, `storm_config_ultimate.json`) mit adaptivem Dark/Neon-Design unter Windows.

Laden Sie die eigenstandige `.exe`-Datei aus den GitHub-Releases fur Windows herunter oder starten Sie den Quellcode uber `run.bat` bzw. `python stormcalculator.py`.

</div>

</details>

<details>
<summary><strong>English</strong></summary>

<div>

****STORM PAINT** - A Python-powered Windows utility from the STORM SOFT ecosystem combining arbitrary-precision engineering and programmer calculations, function graphing, unit conversion, and JSON configuration profiles.**

- Programmer mode: instant conversion across HEX, DEC, OCT, and BIN with bit-grid visualization (8, 16, 32, 64-bit) and full bitwise operations (AND, OR, XOR, NOT, SHL, SHR, ROL, ROR).
- Engineering and scientific math with arbitrary precision alongside trigonometric, logarithmic, hyperbolic, and combined functions.
- Function plotting, session history with calculation export, and support for named variables and constants.
- Physical unit converter covering length, mass, temperature, data volume, speed, and pressure.
- External JSON profiles (`storm_config.json`, `storm_config_ultimate.json`) and Windows batch automation (`run.bat`, `build.bat`) in an adaptive Dark/Neon UI.

Download the standalone `.exe` binary from GitHub Releases for Windows 10/11, or run from source via `run.bat` or `python stormcalculator.py`.

</div>

</details>

<details>
<summary><strong>Español</strong></summary>

<div>

****STORM PAINT** - Utilidad para Windows basada en Python del ecosistema STORM SOFT para calculos de ingenieria y programacion, graficos de funciones, conversion de unidades y perfiles JSON.**

- Modo programador: conversion instantanea entre HEX, DEC, OCT y BIN con cuadricula de bits (8, 16, 32, 64 bits) y operaciones bit a bit.
- Calculos de ingenieria y cientificos con precision arbitraria, ademas de funciones trigonometricas, logaritmicas e hiperbolicas.
- Trazado de graficos de funciones, historial de sesiones con exportacion y soporte para variables y constantes con nombre.
- Conversor de unidades fisicas para longitud, masa, temperatura, volumen de datos, velocidad y presion.
- Perfiles JSON externos (`storm_config.json`, `storm_config_ultimate.json`) y scripts de Windows (`run.bat`, `build.bat`) con interfaz Dark/Neon.

Descarga el ejecutable `.exe` desde GitHub Releases para Windows 10/11 o ejecuta el codigo fuente mediante `run.bat` o `python stormcalculator.py`.

</div>

</details>

<details>
<summary><strong>Français</strong></summary>

<div>

****STORM PAINT** - Utilitaire Windows base sur Python de l'ecosysteme STORM SOFT reunissant calculs d'ingenierie et de programmation, trace de fonctions, conversion d'unites et profils JSON.**

- Mode programmeur : conversion instantanee entre HEX, DEC, OCT et BIN avec grille binaire (8, 16, 32, 64 bits) et operations bit a bit.
- Calculs d'ingenierie et scientifiques a precision arbitraire avec fonctions trigonometriques, logarithmiques et hyperboliques.
- Traceur de courbes de fonctions, historique des sessions avec exportation et prise en charge des variables et constantes nommees.
- Convertisseur d'unites physiques pour la longueur, la masse, la temperature, les volumes de donnees, la vitesse et la pression.
- Profils JSON externes (`storm_config.json`, `storm_config_ultimate.json`) et scripts Windows (`run.bat`, `build.bat`) sous interface Dark/Neon.

Telechargez le fichier `.exe` autonome depuis GitHub Releases pour Windows 10/11 ou lancez les sources via `run.bat` ou `python stormcalculator.py`.

</div>

</details>

<details>
<summary><strong>Italiano</strong></summary>

<div>

****STORM PAINT** - Utility Windows basata su Python dell'ecosistema STORM SOFT per calcoli ingegneristici e di programmazione, grafici di funzioni, conversione di unita e profili JSON.**

- Modalita programmatore: conversione immediata tra HEX, DEC, OCT e BIN con griglia dei bit (8, 16, 32, 64 bit) e operazioni bit a bit.
- Calcoli ingegneristici e scientifici a precisione arbitraria con funzioni trigonometriche, logaritmiche e iperboliche.
- Grafici di funzioni, cronologia delle sessioni con esportazione e supporto per variabili e costanti nominate.
- Convertitore di unita fisiche per lunghezza, massa, temperatura, volumi di dati, velocita e pressione.
- Profili JSON esterni (`storm_config.json`, `storm_config_ultimate.json`) e script Windows (`run.bat`, `build.bat`) in interfaccia Dark/Neon.

Scarica l'eseguibile `.exe` da GitHub Releases per Windows 10/11 oppure avvia il codice sorgente tramite `run.bat` o `python stormcalculator.py`.

</div>

</details>

<details>
<summary><strong>Português (Brasil)</strong></summary>

<div>

****STORM PAINT** - Utilitario Windows em Python do ecossistema STORM SOFT com calculos de engenharia e programacao, graficos de funcoes, conversor de unidades e perfis JSON.**

- Modo programador: conversao instantanea entre HEX, DEC, OCT e BIN com grade de bits (8, 16, 32, 64 bits) e operacoes bit a bit.
- Calculos cientificos e de engenharia com precisao arbitraria e funcoes trigonometricas, logaritmicas e hiperbolicas.
- Plotagem de graficos de funcoes, historico de sessoes com exportacao e suporte a variaveis e constantes nomeadas.
- Conversor de unidades fisicas para comprimento, massa, temperatura, volume de dados, velocidade e pressao.
- Perfis JSON externos (`storm_config.json`, `storm_config_ultimate.json`) e automacao em lote para Windows (`run.bat`, `build.bat`) com tema Dark/Neon.

Baixe o executavel `.exe` em GitHub Releases para Windows 10/11 ou execute pelo codigo-fonte com `run.bat` ou `python stormcalculator.py`.

</div>

</details>

<details>
<summary><strong>Tiếng Việt</strong></summary>

<div>

****STORM PAINT** - Tien ich Windows nen tang Python thuoc he sinh thai STORM SOFT, tich hop tinh toan ky thuat, che do lap trinh vien, do thi ham so, chuyen doi don vi va cau hinh JSON.**

- Che do lap trinh vien: chuyen doi tuc thi giua HEX, DEC, OCT, BIN kem luoi bit (8, 16, 32, 64-bit) va cac phep toan tren bit.
- Tinh toan ky thuat va khoa hoc do chinh xac tuy y voi ham luong giac, logarit va hyperbol.
- Ve do thi ham so, luu lich su phien lam viec, xuat ket qua va ho tro bien cung hang so dat ten.
- Bo chuyen doi don vi vat ly cho chieu dai, khoi luong, nhiet do, dung luong du lieu, van toc va ap suat.
- Ho so cau hinh JSON (`storm_config.json`, `storm_config_ultimate.json`) va script Windows (`run.bat`, `build.bat`) theo giao dien Dark/Neon.

Tai tep `.exe` tu muc Releases cho Windows 10/11 hoac chay ma nguon qua `run.bat` hay `python stormcalculator.py`.

</div>

</details>

<details>
<summary><strong>Беларуская</strong></summary>

<div>

****STORM PAINT** - праект экасістэмы STORM SOFT на Python для Windows з інжынернымі і праграмісцкімі вылічэннямі, графікамі функцый і JSON-профілямі.**

- Рэжым праграміста: імгненны перавод паміж HEX, DEC, OCT і BIN з візуалізацыяй бітавай сеткі (8, 16, 32, 64-bit) і пабітавымі аперацыямі.
- Інжынерныя і навуковыя разлікі адвольнай дакладнасці з трыганаметрычнымі, лагарыфмічнымі і гіпербалічнымі функцыямі.
- Пабудова графікаў функцый, захаванне гісторыі сесій, экспарт разлікаў і падтрымка іменаваных зменных і канстант.
- Канвертар фізічных велічынь для адзінак даўжыні, масы, тэмпературы, аб'ёму даных, хуткасці і ціску.
- Знешнія JSON-профілі (`storm_config.json`, `storm_config_ultimate.json`) і сцэнарыі `run.bat` / `build.bat` для Windows.

Спампуйце `.exe` файл з раздзела Releases для Windows 10/11 або запусціце зыходны код праз `run.bat` ці `python stormcalculator.py`.

</div>

</details>

<details>
<summary><strong>Русский</strong></summary>

<div>

****STORM PAINT** - проект экосистемы STORM SOFT на Python для Windows, объединяющий инженерные и программистские расчеты, графики функций, конвертер величин и гибкие JSON-профили.**

- Режим программиста: мгновенный перевод между HEX, DEC, OCT и BIN с битовой сеткой (8, 16, 32, 64-bit) и побитовыми операциями.
- Инженерные и научные расчеты произвольной точности с тригонометрическими, логарифмическими и гиперболическими функциями.
- Построение графиков функций, история вычислений с экспортом, а также именованные переменные и константы.
- Конвертер физических величин для длины, массы, температуры, объема данных, скорости и давления.
- Внешние JSON-профили (`storm_config.json`, `storm_config_ultimate.json`) и пакетные сценарии Windows (`run.bat`, `build.bat`) в оформлении Dark/Neon.

Скачайте автономный файл `.exe` из раздела Releases для Windows 10/11 или запустите исходный код через `run.bat` либо `python stormcalculator.py`.

</div>

</details>

<details>
<summary><strong>Українська</strong></summary>

<div>

****STORM PAINT** - утиліта екосистеми STORM SOFT на Python для Windows, що поєднує інженерні та програмістські обчислення, графіки функцій, конвертер величин і JSON-профілі.**

- Режим програміста: миттєве переведення між HEX, DEC, OCT та BIN із бітовою сіткою (8, 16, 32, 64-bit) і побітовими операціями.
- Інженерні та наукові обчислення довільної точності з тригонометричними, логарифмічними та гіперболічними функціями.
- Побудова графіків функцій, збереження історії сесій, експорт обчислень і підтримка іменованих змінних та констант.
- Конвертер фізичних величин для одиниць довжини, маси, температури, обсягу даних, швидкості й тиску.
- Зовнішні JSON-профілі (`storm_config.json`, `storm_config_ultimate.json`) і сценарії Windows (`run.bat`, `build.bat`) в оформленні Dark/Neon.

Завантажте виконуваний файл `.exe` із розділу Releases для Windows 10/11 або запустіть вихідний код через `run.bat` чи `python stormcalculator.py`.

</div>

</details>

<details>
<summary><strong>اردو</strong></summary>

<div dir="rtl">

****STORM PAINT** - STORM SOFT ایکو سسٹم کا Python پر مبنی Windows ٹول ہے جو انجینئرنگ و پروگرامنگ حسابات، فنکشن گرافنگ، یونٹ کنورژن اور JSON پروفائلز فراہم کرتا ہے۔**

- پروگرامر موڈ: 8، 16، 32 اور 64 بٹ گرڈ اور بٹ وائز آپریشنز کے ساتھ HEX، DEC، OCT اور BIN میں فوری تبدیلی۔
- مثلثیاتی، لوگاریتھمک اور ہائپربولک فنکشنز کے ساتھ لامحدود درستگی پر مبنی انجینئرنگ اور سائنسی حسابات۔
- فنکشن گرافنگ، سیشن ہسٹری کی محفوظگی، ایکسپورٹ اور نامزد ویری ایبلز و کانسٹنٹس کی معاونت۔
- لمبائی، کمیت، درجہ حرارت، ڈیٹا والیوم، رفتار اور دباؤ کے لیے تیز طبعی اکائی کنورٹر۔
- Windows کے لیے Dark/Neon انٹرفیس میں بیرونی JSON پروفائلز (`storm_config.json`، `storm_config_ultimate.json`) اور بیچ اسکرپٹس (`run.bat`، `build.bat`)۔

Windows 10/11 کے لیے GitHub Releases سے `.exe` فائل ڈاؤن لوڈ کریں یا سورس سے `run.bat` یا `python stormcalculator.py` چلائیں۔

</div>

</details>

<details>
<summary><strong>العربية</strong></summary>

<div dir="rtl">

****STORM PAINT** - أداة حوسبة هندسية وبرمجية وعلمية على لغة Python لنظام Windows ضمن منظومة STORM SOFT مع دعم رسم الدوال وتحويل الوحدات وملفات JSON.**

- وضع المبرمج: التحويل الفوري بين HEX و DEC و OCT و BIN مع عرض الشبكة الثنائية (8 و 16 و 32 و 64 بت) والعمليات المنطقية للبتات.
- حسابات هندسية وعلمية بدقة غير محدودة مع الدوال المثلثية واللوغاريتمية والزائدية.
- رسم الدوال الرياضية وحفظ سجل العمليات مع دعم المتغيرات والثوابت المسماة.
- محول سريع للوحدات الفيزيائية (الطول والكتلة والحرارة وحجم البيانات والسرعة والضغط).
- ملفات إعداد JSON مرنة (`storm_config.json` و `storm_config_ultimate.json`) مع واجهة Dark/Neon لنظام Windows.

نزّل ملف `.exe` من قسم Releases لنظام Windows أو شغّل المشروع من المصدر عبر `run.bat` أو `python stormcalculator.py`.

</div>

</details>

<details>
<summary><strong>हिन्दी</strong></summary>

<div>

****STORM PAINT** - STORM SOFT इकोसिस्टम का Python आधारित Windows टूल, जो इंजीनियरिंग और प्रोग्रामर गणना, फ़ंक्शन ग्राफ़िंग, इकाई रूपांतरण और JSON प्रोफ़ाइल प्रदान करता है।**

- प्रोग्रामर मोड: 8, 16, 32 और 64-बिट ग्रिड विजुअलाइजेशन तथा बिटवाइज ऑपरेशंस के साथ HEX, DEC, OCT और BIN रूपांतरण।
- त्रिकोणमितीय, लघुगणक और हाइपरबॉलिक फ़ंक्शंस के साथ मनमानी सटीकता वाली इंजीनियरिंग और वैज्ञानिक गणना।
- फ़ंक्शन ग्राफ़ प्लॉटिंग, सत्र इतिहास, गणना निर्यात और नामित वेरिएबल व स्थिरांक का समर्थन।
- लंबाई, द्रव्यमान, तापमान, डेटा वॉल्यूम, गति और दबाव के लिए भौतिक इकाई परिवर्तक।
- Windows के लिए Dark/Neon इंटरफ़ेस में बाहरी JSON प्रोफ़ाइल (`storm_config.json`, `storm_config_ultimate.json`) और बैच स्क्रिप्ट (`run.bat`, `build.bat`)।

Windows 10/11 के लिए GitHub Releases से `.exe` फ़ाइल डाउनलोड करें या स्रोत से `run.bat` अथवा `python stormcalculator.py` चलाएँ।

</div>

</details>

<details>
<summary><strong>বাংলা</strong></summary>

<div>

****STORM PAINT** - STORM SOFT ইকোসিস্টেমের একটি Python-ভিত্তিক Windows ইউটিলিটি, যা ইঞ্জিনিয়ারিং গণনা, প্রোগ্রামার মোড, ফাংশন গ্রাফিং ও JSON প্রোফাইল সমর্থন করে।**

- প্রোগ্রামার মোড: বিট গ্রিড ভিজ্যুয়ালাইজেশন (8, 16, 32, 64-bit) এবং বিটওয়াইজ অপারেশনসহ HEX, DEC, OCT ও BIN রূপান্তর।
- ত্রিকোণমিতিক, লগারিদমিক ও হাইপারবোলিক ফাংশনসহ আর্বিট্রারি-প্রিসিশন ইঞ্জিনিয়ারিং ও বৈজ্ঞানিক গণনা।
- ফাংশন গ্রাফিং, সেশন হিস্ট্রি সংরক্ষণ, হিসাব রপ্তানি এবং নামযুক্ত ভ্যারিয়েবল ও ধ্রুবকের সমর্থন।
- দৈর্ঘ্য, ভর, তাপমাত্রা, ডেটা ভলিউম, গতি ও চাপের জন্য দ্রুত ভৌত একক রূপান্তরকারী।
- Windows-এর জন্য Dark/Neon থিমে নমনীয় JSON কনফিগারেশন প্রোফাইল (`storm_config.json`, `storm_config_ultimate.json`)।

Releases থেকে Windows `.exe` ডাউনলোড করে সরাসরি চালান অথবা সোর্স থেকে `run.bat` বা `python stormcalculator.py` ব্যবহার করুন।

</div>

</details>

<details>
<summary><strong>日本語</strong></summary>

<div>

****STORM PAINT** - STORM SOFT エコシステムの Python ベース Windows ユーティリティで、工学・プログラマー計算、関数グラフ描画、単位変換、JSON 設定プロファイルを統合しています。**

- プログラマーモード: HEX・DEC・OCT・BINの即時変換、ビットグリッド表示 (8/16/32/64-bit)、ビット演算に対応。
- 任意精度演算に加え、三角関数・対数関数・双曲線関数を備える工学・科学計算機能。
- 関数グラフの描画、セッション履歴の保存とエクスポート、名前付き変数・定数の利用が可能。
- 長さ・質量・温度・データ量・速度・圧力を素早く変換する物理単位コンバーター。
- Windows 向け Dark/Neon UI と外部 JSON プロファイル (`storm_config.json` / `storm_config_ultimate.json`) およびバッチスクリプト (`run.bat` / `build.bat`)。

GitHub Releases から Windows 10/11 向け `.exe` 実行ファイルを入手するか、ソースから `run.bat` または `python stormcalculator.py` を実行してください。

</div>

</details>

<details>
<summary><strong>简体中文</strong></summary>

<div>

****STORM PAINT** - STORM SOFT 生态中基于 Python 的 Windows 实用工具，集成工程与程序员计算、函数绘图、单位换算及 JSON 配置方案。**

- 程序员模式: 支持 HEX、DEC、OCT、BIN 即时转换、8/16/32/64 位比特网格显示及完整按位运算。
- 具备任意精度计算能力的工程与科学运算，涵盖三角函数、对数函数及双曲函数。
- 支持函数图像绘制、会话历史记录与导出，以及命名变量和常量管理。
- 内置物理单位换算器，覆盖长度、质量、温度、数据容量、速度与压强。
- 面向 Windows 的 Dark/Neon 界面，提供外部 JSON 配置文件 (`storm_config.json`、`storm_config_ultimate.json`) 及批处理脚本 (`run.bat`、`build.bat`)。

从 GitHub Releases 下载适用于 Windows 10/11 的独立 `.exe` 可执行文件，或通过 `run.bat` / `python stormcalculator.py` 从源码启动。

</div>

</details>
