<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/profile-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/profile-light.svg">
  <img src="./assets/profile-light.svg" alt="Артём Наземцев — Machine Learning & AI. Competitions · Engineering · Research." width="100%">
</picture>

<p align="center">
  <a href="https://www.kaggle.com/anazemcev"><b>Kaggle</b></a> &nbsp; · &nbsp;
  <a href="https://t.me/artemnazemtsev">Telegram</a> &nbsp; · &nbsp;
  <a href="https://github.com/nazemcevartem/nazemcevartem/blob/main/README.en.md">English</a>
</p>

Занимаюсь олимпиадной математикой и машинным обучением. Меня интересует **компьютерное зрение**. В своих проектах я распознаю лица в видеопотоке и оцениваю плотность толпы по фотографиям. На Kaggle проверяю, сохраняется ли прирост качества модели при смене разбиения данных.

Сейчас изучаю **обучение с подкреплением** и **языковые модели**. Хочу разобраться, как трансформеры обучаются на примерах в контексте и когда можно ускорить генерацию без потери качества.

## Олимпиады и хакатоны · 2026

| Результат | Соревнование |
| --- | --- |
| **Победитель** | [Заключительный этап ВсОШ по информатике](https://olimpiada.ru/vos2026/iikt), профиль «Искусственный интеллект» |
| **Призёр II степени** | [Всероссийская олимпиада по искусственному интеллекту](https://ai.edu.gov.ru/2026) |
| **Топ-30** | [Northern Eurasia Olympiad in Artificial Intelligence (NEOAI)](https://cu.ru/olympiad/events/neoai) |
| **2-е место** | [Хакатон «Формула выбора»](https://ai-academy.ru/events/selection-formula/), трек «Продвинутые» |
| **Финалист** | [ВсОШ по математике](https://olimpiada.ru/vos2026/math) |
| **Финалист** | [Национальная технологическая олимпиада](https://ntcontest.ru/tracks/nto-school/proekt-po-iskusstvennomu-intellektu/iskusstvennyy-intellekt/), профиль «Искусственный интеллект», сезон 2025/26 |

<details>
<summary>Математика и информатика · 2025</summary>

- Призёр регионального этапа ВсОШ по информатике.
- Призёр олимпиады имени Леонарда Эйлера и олимпиады «Физтех» по математике.
- Призёр открытых олимпиад школьников по математике и информатике.

</details>

## Kaggle

[@anazemcev](https://www.kaggle.com/anazemcev) · **Competitions Expert** · **Notebooks Expert**

- 🥈 **Серебро** · [Enveda CASMI 2026](https://www.kaggle.com/competitions/enveda-CASMI26-molecule-id-mass-spectra) — идентификация молекул по масс-спектрам.
- 🥈 **Серебро** · [Google Gemma 4 Developer Agent](https://www.kaggle.com/competitions/gemma-4-developer-agent) — разработка агента для решения задач программирования.
- 🥉 **Бронза** · [RSNA Knee Abnormality Detection](https://www.kaggle.com/competitions/rsna-knee-abnormality-detection) — выявление патологий коленного сустава по медицинским изображениям.

## Открытые проекты

**[Распознавание лиц в реальном времени](https://github.com/nazemcevartem/RealTime-FaceRec-Attendance-System)** · основной проект  
Разработал систему учёта посещаемости на Python с OpenCV и InsightFace. Она сравнивает эмбеддинги лиц в кадре с эталонами по косинусному сходству. После семи совпадений система записывает имя и время в Google Sheets и пропускает повторные отметки до конца сеанса.

**[Подсчёт людей по картам плотности](https://github.com/nazemcevartem/crowd-density-counter)**  
Обучил сеть с энкодером VGG16 на ShanghaiTech Part A. Она строит карту плотности толпы, по которой можно оценить число людей на снимке. Функция потерь учитывает ошибки в отдельных пикселях и в итоговом подсчёте.

**[От LunarLander до дообучения Qwen](https://github.com/nazemcevartem/rl-from-lander-to-llm)**  
В учебном ноутбуке собрал эксперименты с PPO и DQN в Gymnasium, а также с DPO и GRPO для Qwen2.5. Для GSM8K написал отдельные функции награды за формат ответа и его правильность.

**[Прогноз оценок книг · НТО](https://github.com/nazemcevartem/Solution-NTO-AI-2026-)**  
В личном туре объединил текстовые эмбеддинги с историей оценок читателей и статистикой по книгам и авторам. Обучил LightGBM и проверил модель на более поздних оценках.

---

`Python` · `C++` · `PyTorch` · `Transformers` · `LightGBM` · `scikit-learn` · `TensorFlow` · `OpenCV`
