# Awesome Indian Language AI [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of open-source speech, translation, text and language model tools for building apps in Hindi, Kannada, Tamil, Telugu and other Indian languages.

[![GitHub stars](https://img.shields.io/github/stars/karthikrshet/awesome-indian-language-ai?style=flat)](https://github.com/karthikrshet/awesome-indian-language-ai/stargazers) [![Last commit](https://img.shields.io/github/last-commit/karthikrshet/awesome-indian-language-ai)](https://github.com/karthikrshet/awesome-indian-language-ai/commits) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

Most AI tools are made for English first. This list has the ones that work for Indian languages today: models made in India for Indian languages, and general tools where the support for at least one Indian language is confirmed in the project itself.

**70 hand-picked projects**, checked every week for dead links, archived projects and missing licences. If this list saves you time, star it so other developers can find it too.

## Contents

- [Most Starred](#most-starred)
- [Before You Build](#before-you-build)
- [Speech to Text](#speech-to-text)
- [Text to Speech](#text-to-speech)
- [Translation](#translation)
- [Scripts, Typing and Text](#scripts-typing-and-text)
- [Reading Text in Images](#reading-text-in-images)
- [Language Models](#language-models)
- [Voice Agents and Chatbots](#voice-agents-and-chatbots)
- [Sarvam AI Tools](#sarvam-ai-tools)
- [Benchmarks and Datasets](#benchmarks-and-datasets)
- [Collecting and Labelling Data](#collecting-and-labelling-data)
- [Related Lists](#related-lists)
- [More Awesome Lists](#more-awesome-lists)
- [Contributing](#contributing)

## Most Starred

The ten projects in this list with the most stars on GitHub. This table updates itself every week.

<!-- stars:start -->
| Project | Stars | What it does |
|---|---|---|
| [whisper](https://github.com/openai/whisper) | 117.3k | Speech recognition model that knows Hindi, Tamil, Telugu, Kannada, Malayalam, Bengali and more. |
| [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) | 95.3k | OCR toolkit with models for Devanagari, Tamil and Telugu. |
| [tesseract](https://github.com/tesseract-ocr/tesseract) | 78.2k | OCR engine and command line program for more than 100 languages. |
| [whisper.cpp](https://github.com/ggml-org/whisper.cpp) | 56.7k | Runs Whisper models on laptops and phones, without Python. |
| [Handy](https://github.com/cjpais/Handy) | 44.6k | Desktop app that types what you say, offline, with Whisper among its models. |
| [tesseract.js](https://github.com/naptha/tesseract.js) | 38.9k | Tesseract for the browser and Node.js. |
| [spaCy](https://github.com/explosion/spaCy) | 34.2k | Language processing library with basic support for Hindi, Kannada, Tamil, Telugu and more. |
| [EasyOCR](https://github.com/JaidedAI/EasyOCR) | 30.3k | OCR library in Python with Hindi, Kannada, Tamil and more. |
| [faster-whisper](https://github.com/SYSTRAN/faster-whisper) | 28.0k | Runs Whisper models faster and with less memory. |
| [whisperX](https://github.com/m-bain/whisperX) | 27.3k | Adds word timing and speaker names to Whisper, with timing models for Hindi, Telugu and Malayalam. |
<!-- stars:end -->

## Before You Build

- **Test with your own users.** Accents, dialects and mixed sentences such as Hinglish change the results a lot.
- **Check the licence of the model as well.** It can be different from the licence of the code.
- **Measure what matters in your app.** One wrong word in an amount or a name can be worse than ten small mistakes.

**[Back to top](#contents)**

## Speech to Text

Turn spoken Indian languages into text.

- [IndicConformerASR](https://github.com/AI4Bharat/IndicConformerASR) - Speech recognition models for all 22 official Indian languages.
- [whisper](https://github.com/openai/whisper) - Speech recognition model that knows Hindi, Tamil, Telugu, Kannada, Malayalam, Bengali and more.
- [whisper.cpp](https://github.com/ggml-org/whisper.cpp) - Runs Whisper models on laptops and phones, without Python.
- [faster-whisper](https://github.com/SYSTRAN/faster-whisper) - Runs Whisper models faster and with less memory.
- [whisperX](https://github.com/m-bain/whisperX) - Adds word timing and speaker names to Whisper, with timing models for Hindi, Telugu and Malayalam.
- [WhisperLive](https://github.com/collabora/WhisperLive) - Live transcription with Whisper models.
- [buzz](https://github.com/chidiwilliams/buzz) - Desktop app that transcribes and translates audio offline with Whisper.
- [Handy](https://github.com/cjpais/Handy) - Desktop app that types what you say, offline, with Whisper among its models.
- [vosk-api](https://github.com/alphacep/vosk-api) - Offline speech recognition for phones, servers and small boards, with Hindi and Indian English.
- [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) - Offline speech toolkit for phones, boards and servers, with Hindi among its languages.
- [omnilingual-asr](https://github.com/facebookresearch/omnilingual-asr) - Speech recognition models for more than 1,600 languages, with Hindi among them.
- [Qwen3-ASR](https://github.com/QwenLM/Qwen3-ASR) - Speech recognition models with Hindi among the supported languages.
- [IndicWav2Vec](https://github.com/AI4Bharat/IndicWav2Vec) - Scripts for preparing speech data and training IndicWav2Vec2 models.
- [speech_recognition](https://github.com/Uberi/speech_recognition) - Python library with one interface for several speech recognition engines, Whisper and Vosk included.

**[Back to top](#contents)**

## Text to Speech

Voices for Indian languages.

- [Indic-TTS](https://github.com/AI4Bharat/Indic-TTS) - Text to speech models for Indian languages from AI4Bharat.
- [Fastspeech2_HS](https://github.com/smtiitm/Fastspeech2_HS) - Text to speech models for 16 Indian languages, with a male and a female voice.
- [piper1-gpl](https://github.com/OHF-Voice/piper1-gpl) - Fast local text to speech with voices for Hindi, Malayalam and Telugu.
- [kokoro](https://github.com/hexgrad/kokoro) - Small text to speech model with Hindi voices.
- [pocket-tts](https://github.com/kyutai-labs/pocket-tts) - Text to speech that runs on a normal processor, with a Hindi version from the community.
- [espeak-ng](https://github.com/espeak-ng/espeak-ng) - Compact speech synthesizer for Hindi, Kannada, Tamil, Telugu, Marathi, Bengali and more.
- [gTTS](https://github.com/pndurette/gTTS) - Python library for the voices of Google Translate, with Hindi, Kannada, Tamil and Telugu. It needs internet.

**[Back to top](#contents)**

## Translation

Between Indian languages and English.

- [IndicTrans2](https://github.com/AI4Bharat/IndicTrans2) - Translation models for all 22 scheduled Indian languages.
- [IndicTransToolkit](https://github.com/VarunGumma/IndicTransToolkit) - Python toolkit that prepares and cleans up text for IndicTrans2.
- [argos-translate](https://github.com/argosopentech/argos-translate) - Offline translation library in Python with Hindi among its languages.
- [LibreTranslate](https://github.com/LibreTranslate/LibreTranslate) - Translation API that you host yourself, built on Argos Translate.
- [translations](https://github.com/mozilla/translations) - Training and engine of the offline translation in Firefox, with settings for Tamil among others.
- [CTranslate2](https://github.com/OpenNMT/CTranslate2) - Runs translation models fast, and IndicTrans2 has models in its format.
- [Chitralekha](https://github.com/AI4Bharat/Chitralekha) - Platform for subtitles, translation and voice-over of videos in Indian languages.

**[Back to top](#contents)**

## Scripts, Typing and Text

Work with the text itself.

- [IndicXlit](https://github.com/AI4Bharat/IndicXlit) - Model that converts between Roman and native script for 21 Indian languages.
- [indic_transliteration_py](https://github.com/indic-transliteration/indic_transliteration_py) - Python library that converts text between Indian scripts and Roman schemes.
- [aksharamukha](https://github.com/virtualvinodh/aksharamukha) - Converts text between the scripts of South Asia, old ones included.
- [govarnam](https://github.com/varnamproject/govarnam) - Library for typing Indian languages on an English keyboard.
- [keyman](https://github.com/keymanapp/keyman) - Keyboards for typing in many languages on computers and phones.
- [open-tamil](https://github.com/Ezhil-Language-Foundation/open-tamil) - Python tools for Tamil text.
- [mlmorph](https://github.com/smc/mlmorph) - Finds the parts of Malayalam words and builds words from parts.
- [vidyut](https://github.com/ambuda-org/vidyut) - Tools for Sanskrit: word forms, sandhi, metre and script conversion.
- [ambuda](https://github.com/ambuda-org/ambuda) - Online Sanskrit library with texts and dictionaries.
- [spaCy](https://github.com/explosion/spaCy) - Language processing library with basic support for Hindi, Kannada, Tamil, Telugu and more.
- [stanza](https://github.com/stanfordnlp/stanza) - Language processing library from Stanford with models for Hindi and Tamil, among many others.
- [cltk](https://github.com/cltk/cltk) - Language processing for old languages, with Sanskrit among them.

**[Back to top](#contents)**

## Reading Text in Images

OCR for documents, signs and photos.

- [IndicPhotoOCR](https://github.com/Bhashini-IITJ/IndicPhotoOCR) - Finds and reads text in photos in Indian languages.
- [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) - OCR toolkit with models for Devanagari, Tamil and Telugu.
- [EasyOCR](https://github.com/JaidedAI/EasyOCR) - OCR library in Python with Hindi, Kannada, Tamil and more.
- [tesseract](https://github.com/tesseract-ocr/tesseract) - OCR engine and command line program for more than 100 languages.
- [tessdata_best](https://github.com/tesseract-ocr/tessdata_best) - Tesseract models with the best accuracy, including Devanagari, Kannada and Tamil.
- [tesseract.js](https://github.com/naptha/tesseract.js) - Tesseract for the browser and Node.js.
- [surya](https://github.com/datalab-to/surya) - OCR and page layout model that is tested on Hindi and many other languages.

**[Back to top](#contents)**

## Language Models

Models and training code for Indian languages.

- [IndicBERT](https://github.com/AI4Bharat/IndicBERT) - Text models, training data and a benchmark for Indian languages.
- [IndicInstruct](https://github.com/AI4Bharat/IndicInstruct) - Airavata, a chat model for Hindi, with its training code and data.
- [IndicLLMSuite](https://github.com/AI4Bharat/IndicLLMSuite) - Data and tools for training language models on Indian languages.
- [tamil-llama](https://github.com/abhinand5/tamil-llama) - Language models for Tamil based on Llama 2.
- [Indic-llm](https://github.com/adithya-s-k/Indic-llm) - Steps for teaching an open language model Kannada and other Indian languages.

**[Back to top](#contents)**

## Voice Agents and Chatbots

Build something that talks. Each of these has a connection to the Indian language models of Sarvam AI, or is made for India.

- [pipecat](https://github.com/pipecat-ai/pipecat) - Python framework for live voice agents, with Sarvam for speech and text.
- [agents](https://github.com/livekit/agents) - Framework for live voice agents in Python, with a plugin for Sarvam.
- [agents-js](https://github.com/livekit/agents-js) - The LiveKit agents framework for Node.js, with a plugin for Sarvam.
- [bolna](https://github.com/bolna-ai/bolna) - Platform for voice agents on phone calls, with Sarvam for listening and speaking.
- [dograh](https://github.com/dograh-hq/dograh) - Voice agent platform that you host yourself, with Sarvam as one of the providers.
- [Jugalbandi-Manager](https://github.com/OpenNyAI/Jugalbandi-Manager) - Platform for chatbots on WhatsApp and websites, made in India.

**[Back to top](#contents)**

## Sarvam AI Tools

Official code from Sarvam AI. The API needs an account.

- [sarvam-ai-cookbook](https://github.com/sarvamai/sarvam-ai-cookbook) - Examples and complete projects for the Sarvam API.
- [sarvam-mcp](https://github.com/sarvamai/sarvam-mcp) - MCP server that gives AI agents the speech, translation and chat models of Sarvam.
- [skills](https://github.com/sarvamai/skills) - Skills that teach coding agents to use the Sarvam SDK correctly.

**[Back to top](#contents)**

## Benchmarks and Datasets

Measure your app and train your models.

- [dhaisau](https://github.com/karthikrshet/dhaisau) - Tests how well speech AI hears Indian money amounts in Hindi, Kannada and English.
- [vistaar](https://github.com/AI4Bharat/vistaar) - 59 speech recognition benchmarks for Indian languages, with training data.
- [IndicSUPERB](https://github.com/AI4Bharat/IndicSUPERB) - Benchmark of 6 speech tasks in 12 Indian languages.
- [MILU](https://github.com/AI4Bharat/MILU) - Knowledge test for language models in Indian languages.
- [BharatSceneTextDataset](https://github.com/Bhashini-IITJ/BharatSceneTextDataset) - Photos with text in 11 Indian languages and English, for training OCR.
- [data](https://github.com/alar-dict/data) - Kannada to English dictionary with more than 150,000 entries.

**[Back to top](#contents)**

## Collecting and Labelling Data

Make your own dataset.

- [common-voice](https://github.com/common-voice/common-voice) - Website of Mozilla Common Voice, where people give recordings of their language.
- [Shoonya](https://github.com/AI4Bharat/Shoonya) - Platform for labelling text and speech in Indian languages.
- [Anudesh](https://github.com/AI4Bharat/Anudesh) - Platform for collecting and labelling data for language models.

**[Back to top](#contents)**

## Related Lists

- [indicnlp_catalog](https://github.com/AI4Bharat/indicnlp_catalog) - Catalogue of datasets, models and papers for Indian languages.

**[Back to top](#contents)**

## More Awesome Lists

Other curated lists from the same maintainer:

- [Awesome Tech Jobs India](https://github.com/karthikrshet/awesome-tech-jobs-india) - open AI, data and software jobs in India, updated every day.
- [Awesome Open Source Projects](https://github.com/karthikrshet/awesome-open-source-projects) - open source projects by the curator and by anyone who adds one.
- [Awesome Local Emulators](https://github.com/karthikrshet/awesome-local-emulators) - tools that run clouds, databases, payments and AI APIs on your own machine.
- [Awesome Final Year Projects](https://github.com/karthikrshet/awesome-final-year-projects) - projects that computer science students can run, study and build on.
- [Awesome MCP Security](https://github.com/karthikrshet/awesome-mcp-security) - scanners, gateways and guardrails for MCP servers and AI agents.
- [Awesome AI Agent Reliability](https://github.com/karthikrshet/awesome-ai-agent-reliability) - open-source tools for making AI agents reliable in production.
- [Awesome Claude Skills](https://github.com/karthikrshet/awesome-claude-skills) - Claude skills, Claude Code plugins and agent skills.
- [Awesome Coding Agents](https://github.com/karthikrshet/awesome-coding-agents) - open-source AI coding agents and the tools around them.
- [Awesome Indian Payments](https://github.com/karthikrshet/awesome-indian-payments) - open-source SDKs and tools for building payments in India.

**[Back to top](#contents)**

## Contributing

Do you know a project that belongs here, or did you make one? Add it in five steps:

1. Star this repository, and please follow the author, [karthikrshet](https://github.com/karthikrshet).
2. [Open README.md for editing](https://github.com/karthikrshet/awesome-indian-language-ai/edit/main/README.md). GitHub makes a copy for you.
3. Go to the section that fits, and add one line at the end of it:

   ```
   - [repo-name](https://github.com/owner/repo-name) - One sentence on what it does, ending with a period.
   ```

4. Press **Commit changes**, then **Propose changes**, then **Create pull request**. Use the title `Add repo-name`.
5. Wait for the check. It tells you if something needs a fix.

You do not need to change the number of projects or the star table, because they update themselves. The [contributing guide](CONTRIBUTING.md) has the rules and the steps for the command line.

**The rules in short**

- Open source, maintained, and the install steps work.
- The line is true, and it says if an account, a payment or a hosted service is needed.
- Safe: no malware, no hidden instructions and no secret data collection.
- Say if the project is yours.
- No spam, no fake stars and no paid places. The [GitHub rules](CONTRIBUTING.md#github-rules) apply to everyone.

Found a broken link or an archived project? [Open an issue](https://github.com/karthikrshet/awesome-indian-language-ai/issues/new/choose).

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](LICENSE)

Curated by [Karthik Rajesh Shet](https://github.com/karthikrshet) ([karthikshet.com](https://karthikshet.com)). The list includes some of his own projects. To the extent possible under law, the curator has waived all copyright to this list.
