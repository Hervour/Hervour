# Haowen Luo · 罗浩文

I study Communication Engineering at Shanghai University. I write firmware for STM32 and ESP32 boards, and build AI tools in Python and TypeScript. My recent projects range from a voice robot that shows when it’s listening to an agent that keeps pricing decisions out of the language model.

[Portfolio in Chinese](https://hervour.github.io/) · [Résumé in Chinese (PDF)](https://hervour.github.io/Haowen-Luo.pdf)

## Selected projects

### [STM32F407 touchscreen terminal](https://github.com/Hervour/stm32-learning-projects) · C / STM32 HAL

I mapped touch coordinates to a PWM duty cycle and used the same value to update the display and the timer. Moving the slider to its midpoint should set the duty cycle to 50%, while separate buttons adjust the frequency.

[Touch input](https://github.com/Hervour/stm32-learning-projects/blob/main/led-display-advanced/user/touch/touch.c#L334-L375) · [Coordinate mapping](https://github.com/Hervour/stm32-learning-projects/blob/main/led-display-advanced/user/tftDisp/tftDisp.c#L230-L245) · [Display and timer update](https://github.com/Hervour/stm32-learning-projects/blob/main/led-display-advanced/Core/Src/main.c#L154-L168)

### [Product listing agent](https://github.com/Hervour/cross-border-ecommerce-agent) · Python / Pydantic / FastAPI

The model drafts product copy. Pydantic validates the draft, and Python calculates a price for each SKU. The offline tests check prices for two variants of a camping chair and reject invalid margins.

[Draft conversion](https://github.com/Hervour/cross-border-ecommerce-agent/blob/main/ecommerce_agent/agent.py#L89-L118) · [Pricing](https://github.com/Hervour/cross-border-ecommerce-agent/blob/main/ecommerce_agent/pricing.py#L42-L85) · [Test cases](https://github.com/Hervour/cross-border-ecommerce-agent/blob/main/tests/test_listing_agent.py#L83-L108)

### [cowoker](https://github.com/Hervour/cowoker) · TypeScript / Node.js

I built a chat bridge for local coding sessions. Each conversation has its own queue, so follow-ups wait for the previous response without blocking other conversations. A deduplication check keeps a retried message from starting a second task.

[Architecture](https://github.com/Hervour/cowoker/blob/main/docs/architecture.md) · [Queue scheduling](https://github.com/Hervour/cowoker/blob/main/src/core/service.ts#L487-L504) · [Duplicate delivery test](https://github.com/Hervour/cowoker/blob/main/test/message-deduplicator.test.ts)

## More tools

- [GLM-4-Flash agent](https://github.com/Hervour/glm4-flash-agent) — A chat assistant that calls tools and accepts messages through QQ.
- [Local Qwen plugins](https://github.com/Hervour/qwen-local-codex-plugins) — Image generation and visual analysis with local Qwen models in Codex.
- [Exam paper generator](https://github.com/Hervour/exam-paper-generator) — Tools for generating and checking exam papers in DOCX and PDF formats.
