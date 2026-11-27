# digital-firm-music-dry — лицензии

| Компонент | Источник | Лицензия | Коммерческое использование | Атрибуция |
|---|---|---|---|---|
| Видео (кадры, текст, композиции RU/EN × 16:9/9:16) | проект agent_team, `original` | Project | да | не нужна |
| Музыка `neutral_tech` dry (110 BPM, 30 с) | `synth_music.py` скилла video-studio, оригинальный синтез | Project | да | не нужна |
| Шрифт Manrope Variable | google/fonts, файл локальный | SIL OFL 1.1 | да | Manrope © Mikhail Sharanda |
| GSAP 3.15 | greensock | GSAP Standard «no charge» | да | GSAP © GreenSock |
| Голос речи | не используется | — | — | — |

Подложка синтезирована кодом: сторонних сэмплов, библиотек и голосовых моделей
в ролике нет. Dry-стем — `b6e94d1c53ca…` (полный SHA256 в
`music/music_manifest.json`), совпадает с отдельным прогоном `synth_music.py`
(`--style neutral_tech --bpm 110 --duration 30 --seed 42`, без `--fx`).
Полный реестр ассетов — `assets/LICENSES.yml`; правила — `references/licensing.md`
и `references/music.md` скилла. Голос Piper остаётся в запасе в ветках
`task/video-studio-sound` (`94cd7fb`) и `task/video-studio-music` (`10fbe48`).
