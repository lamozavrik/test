This file is a merged representation of a subset of the codebase, containing specifically included files, combined into a single document by Repomix.

# File Summary

## Purpose
This file contains a packed representation of a subset of the repository's contents that is considered the most important context.
It is designed to be easily consumable by AI systems for analysis, code review,
or other automated processes.

## File Format
The content is organized as follows:
1. This summary section
2. Repository information
3. Directory structure
4. Repository files (if enabled)
5. Multiple file entries, each consisting of:
  a. A header with the file path (## File: path/to/file)
  b. The full contents of the file in a code block

## Usage Guidelines
- This file should be treated as read-only. Any changes should be made to the
  original repository files, not this packed version.
- When processing this file, use the file path to distinguish
  between different files in the repository.
- Be aware that this file may contain sensitive information. Handle it with
  the same level of security as you would the original repository.

## Notes
- Some files may have been excluded based on .gitignore rules and Repomix's configuration
- Binary files are not included in this packed representation. Please refer to the Repository Structure section for a complete list of file paths, including binary files
- Only files matching these patterns are included: css/**, js/**, build-protected.js, DOCUMENTATION.md, index.html, main.js, package.json
- Files matching patterns in .gitignore are excluded
- Files matching default ignore patterns are excluded
- Files are sorted by Git change count (files with more changes are at the bottom)

# Directory Structure
````
css/
  style.css
js/
  modules/
    esc-am32.js
    fc-flasher.js
    four-way.js
    hex-parser.js
    msp-client.js
    stm32-dfu.js
  app.js
build-protected.js
DOCUMENTATION.md
index.html
main.js
package.json
````

# Files

## File: css/style.css
````css
:root {
    --bg-dark: #12151c;
    --bg-card: #1b202b;
    --bg-input: #252c3a;
    --border-color: #2f384a;
    --text-main: #e6edf3;
    --text-muted: #8b949e;
    --accent-blue: #2f81f7;
    --accent-blue-hover: #388bfd;
    --accent-green: #238636;
    --accent-green-hover: #2ea043;
    --accent-yellow: #d29922;
    --accent-yellow-hover: #e3b341;
    --accent-red: #da3633;
    --accent-purple: #8957e5;
}

* {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
}

body {
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
    background-color: var(--bg-dark);
    color: var(--text-main);
    line-height: 1.35;
    padding: 10px 16px;
}

.container {
    max-width: 1240px;
    margin: 0 auto;
    height: calc(100vh - 20px);
    display: flex;
    flex-direction: column;
}

/* Шапка */
.header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 10px;
    padding-bottom: 8px;
    border-bottom: 1px solid var(--border-color);
    flex-shrink: 0;
}

.header > div {
    gap: 6px !important;
}

.header h1 {
    font-size: 20px;
    font-weight: 700;
    display: flex;
    align-items: center;
    gap: 10px;
}

.badge {
    background: var(--accent-blue);
    color: #fff;
    font-size: 11px;
    padding: 2px 7px;
    border-radius: 4px;
    letter-spacing: 0.5px;
}

.subtitle {
    color: var(--text-muted);
    font-size: 12px;
    margin-top: 2px;
}

.stats-box {
    display: flex;
    align-items: center;
    gap: 12px;
    background: var(--bg-card);
    padding: 7px 14px;
    border-radius: 8px;
    border: 1px solid var(--border-color);
}

.stat-label {
    color: var(--text-muted);
    font-size: 12px;
}

.stat-value {
    font-size: 19px;
    font-weight: 700;
    margin-left: 5px;
}

.stat-success { color: var(--accent-green-hover); }
.stat-repeat { color: var(--accent-yellow); }
.stat-error { color: var(--accent-red); }

/* Статусний банер */
.status-banner {
    display: flex;
    align-items: center;
    gap: 14px;
    padding: 11px 18px;
    border-radius: 8px;
    margin-bottom: 10px;
    border: 2px solid var(--border-color);
    background: var(--bg-card);
    transition: all 0.3s ease;
    flex-shrink: 0;
}

.status-indicator {
    width: 14px;
    height: 14px;
    border-radius: 50%;
    flex-shrink: 0;
}

.status-idle { border-color: var(--border-color); }
.status-idle .status-indicator { background: var(--text-muted); }

.status-waiting { border-color: var(--accent-blue); background: rgba(47, 129, 247, 0.08); }
.status-waiting .status-indicator { background: var(--accent-blue); box-shadow: 0 0 12px var(--accent-blue); animation: pulse 1.5s infinite; }

.status-working { border-color: var(--accent-yellow); background: rgba(210, 153, 34, 0.08); }
.status-working .status-indicator { background: var(--accent-yellow); box-shadow: 0 0 12px var(--accent-yellow); animation: pulse 0.8s infinite; }

.status-done { border-color: var(--accent-green-hover); background: rgba(46, 160, 67, 0.12); }
.status-done .status-indicator { background: var(--accent-green-hover); box-shadow: 0 0 12px var(--accent-green-hover); }

.status-error { border-color: var(--accent-red); background: rgba(218, 54, 51, 0.12); }
.status-error .status-indicator { background: var(--accent-red); }

@keyframes pulse {
    0% { opacity: 1; }
    50% { opacity: 0.3; }
    100% { opacity: 1; }
}

.status-text-block {
    flex-grow: 1;
}

.status-text-block h2 {
    font-size: 16px;
    letter-spacing: 0.4px;
}

.status-text-block p {
    font-size: 13px;
    color: var(--text-muted);
}

/* Подвійний прогрес-бар */
.progress-wrapper {
    display: flex;
    flex-direction: column;
    gap: 5px;
    min-width: 260px;
}

.progress-row {
    display: flex;
    align-items: center;
    gap: 8px;
}

.progress-label {
    font-size: 11px;
    color: var(--text-muted);
    min-width: 62px;
    text-align: right;
}

.progress-bar {
    flex-grow: 1;
    height: 7px;
    background: var(--bg-input);
    border-radius: 4px;
    overflow: hidden;
}

.progress-fill {
    height: 100%;
    background: var(--accent-yellow);
    transition: width 0.15s ease-out;
}

.progress-fill-step {
    background: var(--accent-blue-hover);
}

.progress-percent {
    font-weight: 700;
    font-size: 12px;
    min-width: 34px;
    text-align: right;
}

/* Сітка карток */
.grid-layout {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 14px;
    margin-bottom: 10px;
    flex-shrink: 0;
}

@media (max-width: 850px) {
    .container {
        height: auto;
    }
    .grid-layout {
        grid-template-columns: 1fr;
    }
}

.card {
    background: var(--bg-card);
    border: 1px solid var(--border-color);
    border-radius: 8px;
    overflow: hidden;
}

.card-header {
    padding: 9px 14px;
    background: rgba(255, 255, 255, 0.02);
    border-bottom: 1px solid var(--border-color);
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.card-header h3 {
    font-size: 14px;
}

.tag {
    font-size: 10px;
    padding: 2px 7px;
    border-radius: 4px;
    font-weight: 600;
}

.tag-usb { background: rgba(47, 129, 247, 0.15); color: #58a6ff; }
.tag-serial { background: rgba(137, 87, 229, 0.15); color: #bc8cff; }

.card-body {
    padding: 12px 14px;
}

.divider {
    border: 0;
    border-top: 1px solid var(--border-color);
    margin: 9px 0;
}

/* Чекбокси задач */
.checkbox-label {
    display: flex;
    align-items: center;
    gap: 8px;
    cursor: pointer;
    user-select: none;
    margin-bottom: 6px;
}

.checkbox-label input {
    display: none;
}

.custom-checkbox {
    width: 18px;
    height: 18px;
    border: 2px solid var(--border-color);
    border-radius: 4px;
    background: var(--bg-input);
    display: inline-flex;
    align-items: center;
    justify-content: center;
    transition: all 0.2s;
    flex-shrink: 0;
}

.checkbox-label input:checked + .custom-checkbox {
    background: var(--accent-blue);
    border-color: var(--accent-blue);
}

.checkbox-label input:checked + .custom-checkbox::after {
    content: "✔";
    color: #fff;
    font-size: 11px;
}

.task-title {
    font-weight: 600;
    font-size: 13px;
}

.task-controls {
    padding-left: 26px;
    transition: opacity 0.2s;
}

.task-controls .checkbox-label {
    margin-top: 6px !important;
}

.task-controls.disabled {
    opacity: 0.4;
    pointer-events: none;
}

.hint-text {
    padding-left: 26px;
    font-size: 11px;
    color: var(--text-muted);
}

/* Завантаження файлів */
.file-input {
    display: none;
}

.file-label {
    display: block;
    background: var(--bg-input);
    border: 1px dashed var(--border-color);
    padding: 6px 10px;
    border-radius: 5px;
    font-size: 12px;
    color: var(--text-muted);
    cursor: pointer;
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
    transition: border-color 0.2s;
}

.file-label:hover {
    border-color: var(--accent-blue);
    color: var(--text-main);
}

.file-label.has-file {
    border-style: solid;
    border-color: var(--accent-green-hover);
    color: var(--text-main);
}

/* Вибір реверсу моторів */
.motors-grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 8px;
}

.motor-toggle {
    cursor: pointer;
    user-select: none;
}

.motor-toggle input {
    display: none;
}

.motor-box {
    display: flex;
    flex-direction: column;
    align-items: center;
    padding: 5px 4px;
    background: var(--bg-input);
    border: 1px solid var(--border-color);
    border-radius: 5px;
    font-weight: 700;
    font-size: 13px;
    transition: all 0.2s;
}

.motor-box small {
    font-size: 10px;
    font-weight: 400;
    color: var(--text-muted);
    margin-top: 1px;
}

.motor-toggle input:checked + .motor-box {
    background: rgba(210, 153, 34, 0.15);
    border-color: var(--accent-yellow);
    color: var(--accent-yellow);
}

.motor-toggle input:checked + .motor-box small {
    color: var(--accent-yellow);
}

/* Кнопки */
.btn {
    border: none;
    border-radius: 6px;
    font-weight: 600;
    cursor: pointer;
    transition: background 0.2s, opacity 0.2s;
}

.btn:disabled {
    opacity: 0.4;
    cursor: not-allowed;
}

.btn-lg { padding: 8px 16px; font-size: 13px; }
.btn-sm { padding: 4px 9px; font-size: 12px; }

.btn-primary { background: var(--accent-green); color: #fff; }
.btn-primary:hover:not(:disabled) { background: var(--accent-green-hover); }

.btn-warning { background: var(--accent-yellow); color: #12151c; }
.btn-warning:hover:not(:disabled) { background: var(--accent-yellow-hover); }

.btn-danger { background: var(--accent-red); color: #fff; }
.btn-danger:hover:not(:disabled) { background: #f85149; }

.btn-secondary { background: var(--bg-input); color: var(--text-main); border: 1px solid var(--border-color); }
.btn-secondary:hover:not(:disabled) { background: #303846; }

.btn-outline { background: transparent; color: var(--accent-blue); border: 1px solid var(--accent-blue); padding: 8px 14px; }
.btn-outline:hover:not(:disabled) { background: rgba(47, 129, 247, 0.1); }

.warning-note {
    font-size: 12px;
    color: var(--accent-yellow);
}

/* Консоль логів */
.console-section {
    background: #0d1016;
    border: 1px solid var(--border-color);
    border-radius: 8px;
    overflow: hidden;
    display: flex;
    flex-direction: column;
    flex-grow: 1;
    min-height: 150px;
}

.console-header {
    background: var(--bg-card);
    padding: 6px 14px;
    border-bottom: 1px solid var(--border-color);
    display: flex;
    justify-content: space-between;
    align-items: center;
    font-size: 12px;
    font-weight: 600;
    flex-shrink: 0;
}

.console-output {
    flex-grow: 1;
    overflow-y: auto;
    padding: 8px 14px;
    font-family: "Consolas", "Courier New", monospace;
    font-size: 12px;
    line-height: 1.45;
}

.log-line { margin-bottom: 2px; }
.log-time { color: var(--text-muted); margin-right: 8px; }
.log-info { color: var(--text-main); }
.log-success { color: #3fb950; }
.log-warn { color: #d29922; }
.log-error { color: #f85149; }

/* Кнопки підтвердження в банері */
.confirm-actions {
    display: flex;
    gap: 8px;
    flex-shrink: 0;
}

.confirm-actions .btn {
    padding: 7px 14px;
    font-size: 12px;
}

/* Панель інформації про підключений борт */
.board-info-wrapper {
    background: var(--bg-card);
    border: 1px solid var(--border-color);
    border-radius: 8px;
    padding: 9px 14px;
    margin-bottom: 10px;
    display: flex;
    flex-direction: column;
    gap: 8px;
    flex-shrink: 0;
}

.board-info-bar,
.board-sensors-bar {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 10px;
}

.board-sensors-bar {
    padding-top: 8px;
    border-top: 1px solid var(--border-color);
}

@media (max-width: 900px) {
    .board-info-bar,
    .board-sensors-bar {
        grid-template-columns: repeat(2, 1fr);
    }
}

.info-cell {
    display: flex;
    flex-direction: column;
    gap: 1px;
    border-right: 1px solid var(--border-color);
    padding-right: 10px;
}

.info-cell:last-child {
    border-right: none;
    padding-right: 0;
}

.info-label {
    font-size: 10px;
    color: var(--text-muted);
    text-transform: uppercase;
    letter-spacing: 0.4px;
}

.info-value {
    font-size: 13px;
    font-weight: 700;
    color: var(--text-main);
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
}

.info-value.mono {
    font-family: "Consolas", "Courier New", monospace;
    font-size: 12px;
}

.vbat-ok, .sensor-ok { color: #3fb950 !important; }
.vbat-low, .sensor-bad { color: #f85149 !important; }
````

## File: js/modules/esc-am32.js
````javascript
import { FourWayInterface } from './four-way.js';
import { HexParser } from './hex-parser.js';

export class EscAm32 {
    constructor(logger) {
        this.log = logger;
        this.fourWay = new FourWayInterface(logger);
        this.eepromOffset32K = 0x7C00; // Сторінка 31 (для 32 КБ чипів)
        this.eepromOffset64K = 0xF800; // Сторінка 62 (для 64 КБ чипів)
        this.pageSize = 1024;
        this.eepromSize = 184;
        this.cachedEepromAddr = null;
    }

    resetBoardCache() {
        this.cachedEepromAddr = null;
    }

    // Попередня підготовка образу прошивки ESC із фільтрацією порожніх (0xFF) блоків
    static prepareFirmwareImage(hexText, fileName = 'esc.hex') {
        const segments = HexParser.parse(hexText);
        if (segments.length === 0) {
            throw new Error('Файл прошивки ESC .hex порожній або пошкоджений');
        }

        const baseAddr = 0x08000000;
        const appStartOffset = 0x1000;
        const eepromLimit = 0xF800;
        const pageSize = 1024;
        const writeChunkSize = 256;
        let maxAddr = baseAddr + appStartOffset;

        for (const seg of segments) {
            const end = seg.address + seg.data.length;
            if (seg.address < baseAddr + eepromLimit && end > maxAddr) {
                maxAddr = Math.min(end, baseAddr + eepromLimit);
            }
        }

        const totalImageSize = maxAddr - baseAddr;
        const flashImage = new Uint8Array(totalImageSize).fill(0xFF);

        for (const seg of segments) {
            for (let i = 0; i < seg.data.length; i++) {
                const addr = seg.address + i;
                if (addr >= baseAddr + appStartOffset && addr < maxAddr) {
                    flashImage[addr - baseAddr] = seg.data[i];
                }
            }
        }

        const nonEmptyChunks = [];
        for (let offset = appStartOffset; offset < totalImageSize; offset += writeChunkSize) {
            const chunkLen = Math.min(writeChunkSize, totalImageSize - offset);
            const chunk = flashImage.subarray(offset, offset + chunkLen);
            let hasData = false;
            for (let j = 0; j < chunk.length; j++) {
                if (chunk[j] !== 0xFF) {
                    hasData = true;
                    break;
                }
            }
            if (hasData) {
                nonEmptyChunks.push({ offset, data: chunk });
            }
        }

        return {
            name: fileName,
            flashImage,
            nonEmptyChunks,
            totalImageSize,
            appStartOffset,
            startPage: Math.floor(appStartOffset / pageSize),
            endPage: Math.ceil(totalImageSize / pageSize) - 1
        };
    }

    async detectEepromAddress(ch) {
        if (this.cachedEepromAddr !== null) {
            return this.cachedEepromAddr;
        }

        try {
            const data32 = await this.fourWay.readFlash(this.eepromOffset32K, 8);
            if (data32[0] > 0 && data32[0] < 0x10 && data32[1] !== 0xFF) {
                this.cachedEepromAddr = this.eepromOffset32K;
                return this.cachedEepromAddr;
            }
        } catch (e) {}

        try {
            const data64 = await this.fourWay.readFlash(this.eepromOffset64K, 8);
            if (data64[0] > 0 && data64[0] < 0x10 && data64[1] !== 0xFF) {
                this.cachedEepromAddr = this.eepromOffset64K;
                return this.cachedEepromAddr;
            }
        } catch (e) {}

        this.cachedEepromAddr = this.eepromOffset32K;
        return this.cachedEepromAddr;
    }

    // 1. Перевірка зв'язку з усіма 4 регуляторами (із миттєвим виходом, якщо будь-який двигун не відповів)
    async checkAllMotors(onProgress, abortOnAnyFail = false) {
        const missing = [];
        if (onProgress) onProgress(10, 'Вхід у 4-Way Passthrough...');
        try {
            await this.fourWay.enterPassthrough();
            for (let ch = 0; ch < 4; ch++) {
                if (onProgress) onProgress(20 + ch * 20, `Опитування регулятора ESC M${ch + 1}...`);
                try {
                    const info = await this.fourWay.initDevice(ch);
                    this.log(`[ESC] M${ch + 1} OK (Sig: 0x${info.signature.toString(16).toUpperCase()}, Boot: v${info.bootVersion})`, 'info');
                } catch (e) {
                    missing.push(ch + 1);
                    this.log(`[ESC] M${ch + 1} не відповідає: ${e.message}`, 'warn');
                    if (abortOnAnyFail) {
                        return missing;
                    }
                }
            }
            if (onProgress) onProgress(100, 'Опитування ESC завершено');
        } finally {
            await this.fourWay.exitPassthrough();
        }
        return missing;
    }

    // 2. Прошивка ESC із попередньо підготовленого образу (запис лише непустих блоків)
    async flashAm32(preparedOrFile, onProgress) {
        let prepared;
        if (preparedOrFile && Array.isArray(preparedOrFile.nonEmptyChunks)) {
            prepared = preparedOrFile;
        } else {
            if (onProgress) onProgress(2, 'Читання прошивки ESC (.hex)...');
            this.log(`[ESC] Читання прошивки ESC (${preparedOrFile.name})...`, 'info');
            const hexText = await preparedOrFile.text();
            prepared = EscAm32.prepareFirmwareImage(hexText, preparedOrFile.name);
        }

        const { nonEmptyChunks, startPage, endPage } = prepared;
        const chunksPerEsc = nonEmptyChunks.length;
        const totalChunksAll = chunksPerEsc * 4;
        let completedChunks = 0;

        if (onProgress) onProgress(5, 'Підключення до 4-Way інтерфейсу...');
        await this.fourWay.enterPassthrough();

        try {
            for (let ch = 0; ch < 4; ch++) {
                this.log(`[ESC] Прошивка регулятора M${ch + 1} (сторінки ${startPage}..${endPage})...`, 'info');
                if (onProgress) {
                    const pct = 5 + Math.round((completedChunks / totalChunksAll) * 90);
                    onProgress(pct, `Прошивка регулятора ESC M${ch + 1} (ініціалізація)...`);
                }

                await this.fourWay.initDevice(ch);

                let manualEraseSupported = true;
                for (let page = startPage; page <= endPage && manualEraseSupported; page++) {
                    try {
                        await this.fourWay.erasePage(page);
                    } catch (e) {
                        manualEraseSupported = false;
                    }
                }

                for (let idx = 0; idx < chunksPerEsc; idx++) {
                    const item = nonEmptyChunks[idx];
                    await this.fourWay.writeFlash(item.offset, item.data);

                    completedChunks++;
                    if (onProgress) {
                        const pct = 5 + Math.round((completedChunks / totalChunksAll) * 90);
                        onProgress(pct, `Прошивка регулятора ESC M${ch + 1} (${Math.round((completedChunks / totalChunksAll) * 100)}%)...`);
                    }
                }

                this.log(`[ESC] ✔ Регулятор M${ch + 1} успішно прошито.`, 'success');
            }
            if (onProgress) onProgress(97, 'Завершення операції ESC...');
        } finally {
            await this.fourWay.exitPassthrough();
        }
        if (onProgress) onProgress(100, 'Прошивку всіх ESC завершено');
    }

    async writeEepromSafe(eepromAddr, dataBytes) {
        const eepromPage = Math.floor(eepromAddr / this.pageSize);
        try {
            await this.fourWay.erasePage(eepromPage);
        } catch (e) {}
        await this.fourWay.writeFlash(eepromAddr, dataBytes);
    }

    // 3. Завантаження конфігурації моторів із закешованого Uint8Array
    async uploadBinConfig(cachedOrFile, onProgress, reverseArray = null) {
        let baseBinData;
        if (cachedOrFile && cachedOrFile.data instanceof Uint8Array) {
            baseBinData = cachedOrFile.data;
        } else {
            if (onProgress) onProgress(5, 'Читання файлу конфігурації ESC (.bin)...');
            this.log(`[ESC] Читання файлу конфігурації ${cachedOrFile.name}...`, 'info');
            const arrayBuf = await cachedOrFile.arrayBuffer();
            baseBinData = new Uint8Array(arrayBuf);
        }

        if (baseBinData.length < 32 || baseBinData.length > this.pageSize) {
            throw new Error(`Некоректний розмір .bin файлу конфігурації (${baseBinData.length} байт)`);
        }

        if (reverseArray) {
            const info = reverseArray.map((rev, idx) => `M${idx + 1}:${rev ? 'REV' : 'NORM'}`).join(', ');
            this.log(`[ESC] Об'єднано запис .bin конфігу та напрямку моторів (${info})...`, 'info');
        }

        if (onProgress) onProgress(15, 'Підключення до 4-Way інтерфейсу...');
        await this.fourWay.enterPassthrough();

        try {
            for (let ch = 0; ch < 4; ch++) {
                if (onProgress) onProgress(20 + ch * 18, `Запис конфігу в регулятор M${ch + 1}...`);
                await this.fourWay.initDevice(ch);
                const eepromAddr = await this.detectEepromAddress(ch);

                const dataToWrite = new Uint8Array(baseBinData);
                if (reverseArray && dataToWrite.length > 17) {
                    dataToWrite[17] = reverseArray[ch] ? 1 : 0;
                }

                await this.writeEepromSafe(eepromAddr, dataToWrite);
                this.log(`[ESC] ✔ Конфігурацію записано у регулятор M${ch + 1} (0x${eepromAddr.toString(16)}).`, 'success');
            }
            if (onProgress) onProgress(95, 'Завершення операції ESC...');
        } finally {
            await this.fourWay.exitPassthrough();
        }
        if (onProgress) onProgress(100, 'Конфігурацію ESC збережено');
    }

    // 4. Встановлення реверсу для обраних моторів
    async setMotorReverse(reverseArray, onProgress) {
        const info = reverseArray.map((rev, idx) => `M${idx + 1}:${rev ? 'REV' : 'NORM'}`).join(', ');
        if (onProgress) onProgress(10, 'Підготовка до запису напрямку моторів...');
        this.log(`[ESC] Запис напрямку обертання моторів (${info})...`, 'info');

        await this.fourWay.enterPassthrough();
        try {
            for (let ch = 0; ch < 4; ch++) {
                if (onProgress) onProgress(20 + ch * 18, `Встановлення напрямку мотора M${ch + 1}...`);
                await this.fourWay.initDevice(ch);
                const eepromAddr = await this.detectEepromAddress(ch);

                const currentEeprom = await this.fourWay.readFlash(eepromAddr, this.eepromSize);
                const updatedEeprom = new Uint8Array(currentEeprom);
                updatedEeprom[17] = reverseArray[ch] ? 1 : 0;

                await this.writeEepromSafe(eepromAddr, updatedEeprom);
                this.log(`[ESC] ✔ Напрямок M${ch + 1} (${reverseArray[ch] ? 'Реверс' : 'Норма'}) записано за адресою 0x${eepromAddr.toString(16)}.`, 'info');
            }
            if (onProgress) onProgress(95, 'Завершення операції ESC...');
        } finally {
            await this.fourWay.exitPassthrough();
        }

        if (onProgress) onProgress(100, 'Напрямок моторів збережено');
        this.log('[ESC] ✔ Напрямок обертання моторів успішно збережено!', 'success');
    }
}
````

## File: js/modules/fc-flasher.js
````javascript
import { HexParser } from './hex-parser.js';
import { Stm32Dfu } from './stm32-dfu.js';

export class FcFlasher {
    constructor(logger) {
        this.log = logger;
        this.dfu = new Stm32Dfu(logger);
    }

    async getFcPorts() {
        const allPorts = await navigator.serial.getPorts();
        return allPorts.filter(p => {
            const info = p.getInfo ? p.getInfo() : {};
            return info.usbVendorId === 0x0483 || info.usbVendorId === 0x2E3C;
        });
    }

    async openPortWithRetry(port = null, retries = 15) {
        let activePort = port;
        for (let attempt = 1; attempt <= retries; attempt++) {
            try {
                const ports = await this.getFcPorts();
                if (ports.length > 0) {
                    activePort = ports[0];
                }
                if (!activePort) {
                    throw new Error('COM-порт FC ще не з\'явився в системі');
                }
                if (!activePort.readable) {
                    await activePort.open({ baudRate: 115200 });
                }
                return activePort;
            } catch (err) {
                if (attempt === retries) {
                    throw new Error(`Не вдалося відкрити COM-порт після перезавантаження (${err.message})`);
                }
                await new Promise(r => setTimeout(r, 250));
            }
        }
    }

    async waitForSerialPort(timeoutMs = 15000) {
        const start = Date.now();
        while (Date.now() - start < timeoutMs) {
            const ports = await this.getFcPorts();
            if (ports.length > 0) {
                await new Promise(r => setTimeout(r, 250));
                const freshPorts = await this.getFcPorts();
                return freshPorts[0] || ports[0];
            }
            await new Promise(r => setTimeout(r, 120));
        }
        throw new Error('Таймаут очікування повернення COM-порту польотного контролера');
    }

    async waitForDfuDevice(timeoutMs = 10000) {
        const start = Date.now();
        while (Date.now() - start < timeoutMs) {
            const dev = await this.dfu.findDfuDevice();
            if (dev) {
                await new Promise(r => setTimeout(r, 200));
                return dev;
            }
            await new Promise(r => setTimeout(r, 120));
        }
        throw new Error('Контролер не перейшов у режим DFU. Перевірте дозвіл «Доступ до DFU» та драйвер WinUSB!');
    }

    async rebootToDfu() {
        const ports = await this.getFcPorts();
        if (ports.length === 0) {
            const existingDfu = await this.dfu.findDfuDevice();
            if (existingDfu) return existingDfu;
            throw new Error('Не знайдено дозволеного COM-порту FC для переведення в DFU');
        }

        const port = await this.openPortWithRetry(ports[0]);
        await new Promise(r => setTimeout(r, 200));

        const writer = port.writable.getWriter();
        const encoder = new TextEncoder();

        try {
            this.log('[FC] Переведення польотного контролера в режим DFU...', 'info');
            await writer.write(encoder.encode('#\r\n'));
            await new Promise(r => setTimeout(r, 180));
            await writer.write(encoder.encode('bl\r\n'));
            await new Promise(r => setTimeout(r, 120));
        } finally {
            try { writer.releaseLock(); } catch (e) {}
            try { await port.close(); } catch (e) {}
        }

        return await this.waitForDfuDevice(10000);
    }

    // 1. Повна прошивка FC із попередньо розпарсеного кешу (або File як фолбек)
    async flashHex(parsedOrFile, onProgress) {
        let segments;
        let fileName;

        if (parsedOrFile && Array.isArray(parsedOrFile.segments)) {
            segments = parsedOrFile.segments;
            fileName = parsedOrFile.name || 'cached.hex';
        } else {
            if (onProgress) onProgress(2, 'Підготовка та парсинг .hex файлу FC...');
            fileName = parsedOrFile.name;
            this.log(`[FC] Читання та парсинг файлу ${fileName}...`, 'info');
            const hexText = await parsedOrFile.text();
            segments = HexParser.parse(hexText);
        }

        if (!segments || segments.length === 0) {
            throw new Error('Файл прошивки .hex порожній або пошкоджений');
        }

        if (onProgress) onProgress(5, 'Переведення FC у режим DFU...');
        const dfuDevice = await this.rebootToDfu();
        this.log(`[FC] Знайдено пристрій STM32 BOOTLOADER. Прошивка ${fileName}...`, 'info');

        await this.dfu.flashSegments(dfuDevice, segments, (dfuPct) => {
            const scaled = 5 + Math.round((dfuPct / 100) * 85);
            const label = dfuPct <= 20 ? 'Стирання пам\'яті FC...' : 'Запис прошивки FC у Flash...';
            if (onProgress) onProgress(scaled, label);
        });
        this.log('[FC] ✔ Прошивку FC успішно завершено!', 'success');

        if (onProgress) onProgress(92, 'Перезавантаження FC у робочий режим...');
        this.log('[FC] Очікування перезавантаження плати у робочий режим...', 'info');
        await this.waitForSerialPort(15000);
        await new Promise(r => setTimeout(r, 250));
        if (onProgress) onProgress(100, 'Прошивку FC завершено');
        this.log('[FC] ✔ Контролер завантажився у нову прошивку.', 'success');
    }


    // 2. Оптимізоване завантаження пресету конфігурації із попередньо розпарсеного масиву команд
    async applyCliPreset(parsedOrFile, forceSave = false, onProgress) {
        let lines;
        let fileName;

        if (parsedOrFile && Array.isArray(parsedOrFile.lines)) {
            lines = parsedOrFile.lines;
            fileName = parsedOrFile.name || 'cached_preset.txt';
        } else {
            if (onProgress) onProgress(5, 'Читання файлу пресету CLI...');
            fileName = parsedOrFile.name;
            const rawText = await parsedOrFile.text();
            lines = rawText
                .split(/\r?\n/)
                .map(l => l.trim())
                .filter(l => l.length > 0 && !l.startsWith('#') && l.toLowerCase() !== 'save' && l.toLowerCase() !== 'exit');
        }

        if (!lines || lines.length === 0) {
            throw new Error('Файл пресету .txt не містить команд');
        }

        this.log(`[FC] Підготовка до завантаження пресету ${fileName} (${lines.length} команд)...`, 'info');
        const initialPort = await this.waitForSerialPort(10000);
        const port = await this.openPortWithRetry(initialPort);
        await new Promise(r => setTimeout(r, 80));

        let keepReading = true;
        let cliResponseText = '';
        const textDecoder = new TextDecoder('utf-8');
        const reader = port.readable.getReader();

        const drainPromise = (async () => {
            try {
                while (keepReading) {
                    const { value, done } = await reader.read();
                    if (done) break;
                    if (value) {
                        cliResponseText += textDecoder.decode(value, { stream: true });
                    }
                }
            } catch (e) {}
        })();

        const writer = port.writable.getWriter();
        const encoder = new TextEncoder();
        let savedSuccessfully = true;

        try {
            if (onProgress) onProgress(10, 'Вхід у командний рядок CLI...');
            this.log(`[FC] Вхід у CLI та відправка ${lines.length} команд...`, 'info');
            await writer.write(encoder.encode('#\r\n'));

            const cliEnterStart = Date.now();
            while (Date.now() - cliEnterStart < 300) {
                if (cliResponseText.includes('#')) break;
                await new Promise(r => setTimeout(r, 15));
            }

            const batchSize = 4;
            for (let i = 0; i < lines.length; i += batchSize) {
                const batch = lines.slice(i, i + batchSize);
                const payload = batch.join('\r\n') + '\r\n';
                await writer.write(encoder.encode(payload));
                await new Promise(r => setTimeout(r, 8));

                if (onProgress) {
                    const doneCount = Math.min(i + batchSize, lines.length);
                    const pct = 10 + Math.round((doneCount / lines.length) * 75);
                    onProgress(pct, `Завантаження пресету FC (${doneCount}/${lines.length})...`);
                }
            }

            let prevLen = -1;
            const settleStart = Date.now();
            while (Date.now() - settleStart < 200) {
                await new Promise(r => setTimeout(r, 20));
                if (cliResponseText.length === prevLen && cliResponseText.endsWith('# ')) {
                    break;
                }
                prevLen = cliResponseText.length;
            }

            const errorLines = cliResponseText
                .split(/\r?\n/)
                .map(l => l.trim())
                .filter(l => l.includes('###ERROR'));

            if (errorLines.length > 0) {
                this.log(`⚠ У пресеті виявлено помилки (${errorLines.length} шт.):`, 'error');
                errorLines.forEach(errLine => {
                    this.log(`[FC CLI] ${errLine}`, 'error');
                });

                if (forceSave) {
                    if (onProgress) onProgress(90, 'Примусове збереження пресету (save)...');
                    this.log('[FC] Увімкнено «Застосувати в разі помилки» — примусове збереження (save x2)...', 'warn');
                    await writer.write(encoder.encode('save\r\n'));
                    await new Promise(r => setTimeout(r, 120));
                    await writer.write(encoder.encode('save\r\n'));
                    await new Promise(r => setTimeout(r, 150));
                    savedSuccessfully = true;
                } else {
                    if (onProgress) onProgress(90, 'Вихід із CLI без збереження (exit)...');
                    this.log('[FC] Збереження пресету скасовано через помилки (exit)...', 'warn');
                    await writer.write(encoder.encode('exit\r\n'));
                    await new Promise(r => setTimeout(r, 150));
                    savedSuccessfully = false;
                }
            } else {
                if (onProgress) onProgress(90, 'Збереження пресету в пам\'ять (save)...');
                this.log('[FC] Помилок у CLI не виявлено. Збереження налаштувань (save)...', 'info');
                await writer.write(encoder.encode('save\r\n'));
                await new Promise(r => setTimeout(r, 150));
                savedSuccessfully = true;
            }
        } finally {
            keepReading = false;
            try { await reader.cancel(); } catch (e) {}
            try { reader.releaseLock(); } catch (e) {}
            try { writer.releaseLock(); } catch (e) {}
            await drainPromise;
            try { await port.close(); } catch (e) {}
        }

        if (onProgress) onProgress(95, 'Перезавантаження FC після пресету...');
        await this.waitForSerialPort(12000);
        await new Promise(r => setTimeout(r, 250));
        if (onProgress) onProgress(100, 'Пресет FC оброблено');

        if (!savedSuccessfully) {
            this.log('[FC] ⚠ Пресет не збережено. Продовжую наступні операції (борт буде враховано з помилкою)...', 'warn');
            return false;
        }

        this.log('[FC] ✔ Пресет конфігурації успішно застосовано та збережено!', 'success');
        return true;
    }

    // 3. Калібрування акселерометра через MSP (MSP_ACC_CALIBRATION = 205)
    async calibrateAccelerometer(onProgress) {
        if (onProgress) onProgress(5, 'Підключення до FC для калібрування...');
        this.log('[FC] Запуск калібрування акселерометра (не рухайте плату!)...', 'info');
        const initialPort = await this.waitForSerialPort(12000);
        const port = await this.openPortWithRetry(initialPort);
        await new Promise(r => setTimeout(r, 80));

        const writer = port.writable.getWriter();
        try {
            const packet = new Uint8Array([36, 77, 60, 0, 205, 205]);
            await writer.write(packet);

            const steps = 18;
            for (let i = 1; i <= steps; i++) {
                await new Promise(r => setTimeout(r, 100));
                if (onProgress) {
                    const pct = 10 + Math.round((i / steps) * 90);
                    onProgress(pct, 'Калібрування акселерометра (не рухайте плату)...');
                }
            }
        } finally {
            try { writer.releaseLock(); } catch (e) {}
            try { await port.close(); } catch (e) {}
        }

        this.log('[FC] ✔ Калібрування акселерометра завершено!', 'success');
    }
}
````

## File: js/modules/four-way.js
````javascript
// Драйвер протоколу 4-Way Interface (BLHeli / AM32 Passthrough) поверх Web Serial
export class FourWayInterface {
    constructor(logger) {
        this.log = logger;
        this.rxBuffer = [];
        this.isReading = false;
        this.activeReader = null;
        this.writer = null;
        this.port = null;
        this.isPassthroughActive = false;
        this.sessionLock = false;
    }

    // Швидка пауза без фонового тротлінгу браузера
    yieldFast() {
        return new Promise((resolve) => {
            const channel = new MessageChannel();
            channel.port1.onmessage = () => resolve();
            channel.port2.postMessage(null);
        });
    }

    // Розрахунок контрольної суми CRC16-XMODEM для пакетів 4-Way
    calcCrc16(bytes) {
        let crc = 0;
        for (let i = 0; i < bytes.length; i++) {
            crc ^= (bytes[i] << 8);
            for (let bit = 0; bit < 8; bit++) {
                if (crc & 0x8000) {
                    crc = ((crc << 1) ^ 0x1021) & 0xFFFF;
                } else {
                    crc = (crc << 1) & 0xFFFF;
                }
            }
        }
        return crc;
    }

    startReadLoop(port) {
        this.rxBuffer = [];
        this.isReading = true;
        this.activeReader = port.readable.getReader();

        (async () => {
            try {
                while (this.isReading) {
                    const { value, done } = await this.activeReader.read();
                    if (done) break;
                    if (value) {
                        for (let i = 0; i < value.length; i++) {
                            this.rxBuffer.push(value[i]);
                        }
                    }
                }
            } catch (e) {
                // Потік закрито
            } finally {
                if (this.activeReader) {
                    try { this.activeReader.releaseLock(); } catch (err) {}
                    this.activeReader = null;
                }
            }
        })();
    }

    async stopReadLoop() {
        this.isReading = false;
        if (this.activeReader) {
            try { await this.activeReader.cancel(); } catch (e) {}
            this.activeReader = null;
        }
    }

    // Утримання єдиної 4-Way сесії для кількох операцій ESC поспіль
    async beginSession() {
        this.sessionLock = true;
        if (!this.isPassthroughActive) {
            await this.enterPassthrough(true);
        }
    }

    async endSession() {
        this.sessionLock = false;
        if (this.isPassthroughActive) {
            await this.exitPassthrough(true);
        }
    }

    // Відкриття порту та переведення польотного контролера в режим 4-Way (MSP_SET_4WAY_IF = 245)
    async enterPassthrough(force = false) {
        if (this.isPassthroughActive) return 4;

        const allPorts = await navigator.serial.getPorts();
        const ports = allPorts.filter(p => {
            const info = p.getInfo ? p.getInfo() : {};
            return info.usbVendorId === 0x0483 || info.usbVendorId === 0x2E3C;
        });
        if (ports.length === 0) {
            throw new Error('Не знайдено дозволеного COM-порту FC для входу в 4-Way режим');
        }

        this.port = ports[0];
        if (!this.port.readable) {
            await this.port.open({ baudRate: 115200 });
            try {
                await this.port.setSignals({ dataTerminalReady: true, requestToSend: false });
            } catch (e) {}
            await new Promise(r => setTimeout(r, 150));
        }

        this.startReadLoop(this.port);
        this.writer = this.port.writable.getWriter();

        for (let attempt = 1; attempt <= 4; attempt++) {
            this.rxBuffer = [];
            await this.writer.write(new Uint8Array([36, 77, 60, 0, 245, 245]));

            const start = Date.now();
            while (Date.now() - start < 1500) {
                const idx = this.rxBuffer.findIndex((b, i) =>
                    b === 36 && this.rxBuffer[i + 1] === 77 && this.rxBuffer[i + 2] === 62
                );
                if (idx !== -1 && this.rxBuffer.length >= idx + 7) {
                    const channels = this.rxBuffer[idx + 5];
                    this.rxBuffer = [];
                    await new Promise(r => setTimeout(r, 1800));
                    await this.sendCommand(0x30, 0, new Uint8Array([0]), 600).catch(() => {});
                    this.isPassthroughActive = true;
                    return channels;
                }

                const errIdx = this.rxBuffer.findIndex((b, i) =>
                    b === 36 && this.rxBuffer[i + 1] === 77 && this.rxBuffer[i + 2] === 33
                );
                if (errIdx !== -1) {
                    await this.exitPassthrough(true);
                    throw new Error('Betaflight відхилив команду 4-Way (перевірте протокол моторів DShot у налаштуваннях FC)');
                }

                await new Promise(r => setTimeout(r, 15));
            }
            await new Promise(r => setTimeout(r, 150));
        }

        await this.exitPassthrough(true);
        throw new Error('Польотний контролер не перейшов у режим 4-Way Passthrough');
    }

    // Вихід із режиму 4-Way (cmd_InterfaceExit = 0x34) та закриття порту
    async exitPassthrough(force = false) {
        if (this.sessionLock && !force) return;

        try {
            if (this.writer) {
                await this.sendCommand(0x34, 0, new Uint8Array([0]), 400).catch(() => {});
                this.writer.releaseLock();
                this.writer = null;
            }
        } catch (e) {}

        await this.stopReadLoop();

        if (this.port && this.port.readable) {
            try { await this.port.close(); } catch (e) {}
        }
        this.port = null;
        this.isPassthroughActive = false;
        await new Promise(r => setTimeout(r, 500));
    }

    tryParseResponse(cmd) {
        const idx = this.rxBuffer.findIndex((b, i) =>
            b === 0x2E && this.rxBuffer[i + 1] === cmd
        );

        if (idx !== -1 && this.rxBuffer.length >= idx + 8) {
            const respLenByte = this.rxBuffer[idx + 4];
            const respDataLen = respLenByte === 0 ? 256 : respLenByte;
            const totalExpected = idx + 8 + respDataLen;

            if (this.rxBuffer.length >= totalExpected) {
                const respAddr = (this.rxBuffer[idx + 2] << 8) | this.rxBuffer[idx + 3];
                const respData = new Uint8Array(this.rxBuffer.slice(idx + 5, idx + 5 + respDataLen));
                const ack = this.rxBuffer[idx + 5 + respDataLen];

                return { cmd, address: respAddr, data: respData, ack };
            }
        }
        return null;
    }

    // Відправка бінарного пакету 4-Way і очікування відповіді
    async sendCommand(cmd, address, payload = new Uint8Array(0), timeoutMs = 2000) {
        const dataLen = payload.length;
        const lenByte = dataLen === 256 ? 0 : dataLen;
        const packetLen = 7 + dataLen;
        const packet = new Uint8Array(packetLen);

        packet[0] = 0x2F; // '/'
        packet[1] = cmd;
        packet[2] = (address >> 8) & 0xFF;
        packet[3] = address & 0xFF;
        packet[4] = lenByte;

        for (let i = 0; i < dataLen; i++) {
            packet[5 + i] = payload[i];
        }

        const crc = this.calcCrc16(packet.slice(0, 5 + dataLen));
        packet[5 + dataLen] = (crc >> 8) & 0xFF;
        packet[6 + dataLen] = crc & 0xFF;

        this.rxBuffer = [];
        await this.writer.write(packet);

        const start = Date.now();
        while (Date.now() - start < timeoutMs) {
            const parsed = this.tryParseResponse(cmd);
            if (parsed) return parsed;
            await this.yieldFast();
        }

        const lateParsed = this.tryParseResponse(cmd);
        if (lateParsed) return lateParsed;

        const hexDump = this.rxBuffer.map(b => b.toString(16).padStart(2, '0')).join(' ');
        throw new Error(`Таймаут 4-Way (cmd 0x${cmd.toString(16)}), отримано байт: [${hexDump || 'порожньо'}]`);
    }

    // Ініціалізація конкретного каналу ESC (channel: 0..3)
    async initDevice(channel) {
        let lastErr;
        for (let i = 0; i < 5; i++) {
            try {
                const res = await this.sendCommand(0x37, 0, new Uint8Array([channel]), 1500);
                if (res.ack !== 0x00) {
                    throw new Error(`ESC ${channel + 1} повернув помилку ACK: 0x${res.ack.toString(16)}`);
                }
                await new Promise(r => setTimeout(r, 25));
                return {
                    channel,
                    signature: (res.data[2] << 8) | res.data[1],
                    bootVersion: res.data[0],
                    mode: res.data[3]
                };
            } catch (err) {
                lastErr = err;
                await new Promise(r => setTimeout(r, 150));
            }
        }
        throw lastErr;
    }

    // Читання пам'яті Flash/EEPROM (cmd_DeviceRead = 0x3A) із автоповтором
    async readFlash(address, length) {
        const payload = new Uint8Array([length === 256 ? 0 : length]);
        let lastErr;
        for (let attempt = 1; attempt <= 3; attempt++) {
            try {
                const res = await this.sendCommand(0x3A, address, payload, 1500);
                if (res.ack !== 0x00) {
                    throw new Error(`Помилка читання пам'яті за адресою 0x${address.toString(16)}`);
                }
                return res.data;
            } catch (err) {
                lastErr = err;
                if (attempt < 3) await new Promise(r => setTimeout(r, 40));
            }
        }
        throw lastErr;
    }

    // Стирання сторінки пам'яті (cmd_DevicePageErase = 0x38) із автоповтором
    async erasePage(pageNumber) {
        let lastErr;
        for (let attempt = 1; attempt <= 3; attempt++) {
            try {
                const res = await this.sendCommand(0x38, 0, new Uint8Array([pageNumber]), 2000);
                if (res.ack !== 0x00) {
                    throw new Error(`Помилка стирання сторінки ${pageNumber}`);
                }
                return;
            } catch (err) {
                lastErr = err;
                if (attempt < 3) await new Promise(r => setTimeout(r, 40));
            }
        }
        throw lastErr;
    }

    // Запис блоку даних у пам'ять (cmd_DeviceWrite = 0x3B) із автоповтором при збої на шині
    async writeFlash(address, dataBytes) {
        let lastErr;
        for (let attempt = 1; attempt <= 3; attempt++) {
            try {
                const res = await this.sendCommand(0x3B, address, dataBytes, 1500);
                if (res.ack !== 0x00) {
                    throw new Error(`Помилка запису пам'яті за адресою 0x${address.toString(16)}`);
                }
                return;
            } catch (err) {
                lastErr = err;
                if (attempt < 3) await new Promise(r => setTimeout(r, 40));
            }
        }
        throw lastErr;
    }
}
````

## File: js/modules/hex-parser.js
````javascript
export class HexParser {
    // Парсить текст Intel HEX у масив неперервних сегментів { address, data: Uint8Array }
    static parse(hexText) {
        const lines = hexText.split(/\r?\n/);
        let upperAddress = 0;
        const chunks = [];

        for (let lineNum = 0; lineNum < lines.length; lineNum++) {
            const line = lines[lineNum].trim();
            if (!line) continue;
            if (line[0] !== ':') {
                throw new Error(`Помилка формату HEX у рядку ${lineNum + 1}`);
            }

            const byteCount = parseInt(line.substring(1, 3), 16);
            const address16 = parseInt(line.substring(3, 7), 16);
            const recordType = parseInt(line.substring(7, 9), 16);

            let checksum = byteCount + (address16 >> 8) + (address16 & 0xFF) + recordType;
            const data = new Uint8Array(byteCount);

            for (let i = 0; i < byteCount; i++) {
                const byteVal = parseInt(line.substring(9 + i * 2, 11 + i * 2), 16);
                data[i] = byteVal;
                checksum += byteVal;
            }

            const fileChecksum = parseInt(line.substring(9 + byteCount * 2, 11 + byteCount * 2), 16);
            if (((~checksum + 1) & 0xFF) !== fileChecksum) {
                throw new Error(`Помилка контрольної суми HEX у рядку ${lineNum + 1}`);
            }

            if (recordType === 0x00) {
                const fullAddress = (upperAddress + address16) >>> 0;
                chunks.push({ address: fullAddress, data });
            } else if (recordType === 0x01) {
                break;
            } else if (recordType === 0x02) {
                upperAddress = ((data[0] << 8) | data[1]) << 4;
            } else if (recordType === 0x04) {
                upperAddress = (((data[0] << 8) | data[1]) << 16) >>> 0;
            }
        }

        chunks.sort((a, b) => a.address - b.address);
        const merged = [];

        for (const chunk of chunks) {
            if (merged.length === 0) {
                merged.push({ address: chunk.address, bytes: Array.from(chunk.data) });
            } else {
                const last = merged[merged.length - 1];
                const expectedNextAddr = (last.address + last.bytes.length) >>> 0;
                if (chunk.address === expectedNextAddr) {
                    for (let i = 0; i < chunk.data.length; i++) {
                        last.bytes.push(chunk.data[i]);
                    }
                } else {
                    merged.push({ address: chunk.address, bytes: Array.from(chunk.data) });
                }
            }
        }

        return merged.map(seg => ({
            address: seg.address,
            data: new Uint8Array(seg.bytes)
        }));
    }
}
````

## File: js/modules/msp-client.js
````javascript
export class MspClient {
    constructor(logger) {
        this.log = logger;
        this.rxBuffer = [];
        this.isReading = false;
        this.activeReader = null;
    }

    buildMspV1Packet(cmd, payload = []) {
        const len = payload.length;
        const buffer = new Uint8Array(6 + len);
        buffer[0] = 36; // '$'
        buffer[1] = 77; // 'M'
        buffer[2] = 60; // '<'
        buffer[3] = len;
        buffer[4] = cmd;

        let checksum = len ^ cmd;
        for (let i = 0; i < len; i++) {
            buffer[5 + i] = payload[i];
            checksum ^= payload[i];
        }
        buffer[5 + len] = checksum;
        return buffer;
    }

    startReadLoop(port) {
        this.rxBuffer = [];
        this.isReading = true;
        this.activeReader = port.readable.getReader();

        (async () => {
            try {
                while (this.isReading) {
                    const { value, done } = await this.activeReader.read();
                    if (done) break;
                    if (value) {
                        for (let i = 0; i < value.length; i++) {
                            this.rxBuffer.push(value[i]);
                        }
                    }
                }
            } catch (e) {
            } finally {
                if (this.activeReader) {
                    try { this.activeReader.releaseLock(); } catch (err) {}
                    this.activeReader = null;
                }
            }
        })();
    }

    async stopReadLoop() {
        this.isReading = false;
        if (this.activeReader) {
            try {
                await this.activeReader.cancel();
            } catch (e) {}
            this.activeReader = null;
        }
    }

    async sendSingleRequest(writer, cmd, timeoutMs = 450, payload = []) {
        this.rxBuffer = [];
        const packet = this.buildMspV1Packet(cmd, payload);
        await writer.write(packet);

        const startTime = Date.now();
        while (Date.now() - startTime < timeoutMs) {
            const headerIdx = this.rxBuffer.findIndex((b, idx) =>
                b === 36 && this.rxBuffer[idx + 1] === 77 && (this.rxBuffer[idx + 2] === 62 || this.rxBuffer[idx + 2] === 33)
            );

            if (headerIdx !== -1 && this.rxBuffer.length >= headerIdx + 6) {
                const isError = this.rxBuffer[headerIdx + 2] === 33; // '!'
                const dataLen = this.rxBuffer[headerIdx + 3];
                const respCmd = this.rxBuffer[headerIdx + 4];
                const totalLen = headerIdx + 6 + dataLen;

                if (this.rxBuffer.length >= totalLen && respCmd === cmd) {
                    if (isError) {
                        throw new Error(`Контролер відхилив команду MSP ${cmd}`);
                    }
                    return new Uint8Array(this.rxBuffer.slice(headerIdx + 5, headerIdx + 5 + dataLen));
                }
            }
            await new Promise(r => setTimeout(r, 4));
        }
        throw new Error(`Таймаут відповіді MSP на команду ${cmd}`);
    }

    async sendRequest(writer, cmd, retries = 2, timeoutMs = 450, payload = []) {
        for (let i = 1; i <= retries; i++) {
            try {
                return await this.sendSingleRequest(writer, cmd, timeoutMs, payload);
            } catch (err) {
                if (i === retries) throw err;
                await new Promise(r => setTimeout(r, 50));
            }
        }
    }

    async readBatteryVoltage(port) {
        if (this.isReading || port.readable) {
            return null;
        }

        await port.open({ baudRate: 115200 });
        this.startReadLoop(port);
        const writer = port.writable.getWriter();

        try {
            const batBytes = await this.sendSingleRequest(writer, 130, 300);
            const vbatRaw = batBytes.length >= 11 ? (batBytes[9] | (batBytes[10] << 8)) / 100 : batBytes[1] / 10;
            return vbatRaw;
        } finally {
            try { writer.releaseLock(); } catch (e) {}
            await this.stopReadLoop();
            if (port.readable) {
                try { await port.close(); } catch (e) {}
            }
        }
    }

    // Прискорена діагностика датчиків (Гіроскоп, Акселерометр, Барометр, OSD MAX7456 / MSP DisplayPort)
    async checkSensors(port, { checkImu = true, checkBaro = true, checkOsd = true } = {}) {
        await this.stopReadLoop();
        if (!port.readable) {
            await port.open({ baudRate: 115200 });
            await new Promise(r => setTimeout(r, 80));
        }

        this.startReadLoop(port);
        const writer = port.writable.getWriter();

        try {
            const statusBytes = await this.sendRequest(writer, 101, 3, 450);
            const statusView = new DataView(statusBytes.buffer, statusBytes.byteOffset, statusBytes.byteLength);
            const sensorMask = statusBytes.length >= 6 ? statusView.getUint16(4, true) : 0;
            const hasAcc = (sensorMask & (1 << 0)) !== 0;
            const hasBaro = (sensorMask & (1 << 1)) !== 0;
            const hasGyro = (sensorMask & (1 << 5)) !== 0;

            const report = {
                ok: true,
                errors: [],
                gyroOk: true,
                accOk: true,
                baroOk: true,
                osdOk: true,
                gyroText: '—',
                accText: '—',
                baroText: '—',
                osdText: '—'
            };

            // 1. Гіроскоп та Акселерометр (MSP_RAW_IMU = 102, 2 швидких семпли)
            if (checkImu) {
                if (!hasGyro) {
                    report.ok = false;
                    report.gyroOk = false;
                    report.gyroText = 'Не виявлено';
                    report.errors.push('Гіроскоп не виявлено на шині (біт GYRO=0)');
                }
                if (!hasAcc) {
                    report.ok = false;
                    report.accOk = false;
                    report.accText = 'Не виявлено';
                    report.errors.push('Акселерометр не виявлено на шині (біт ACC=0)');
                }

                if (hasGyro && hasAcc) {
                    const samples = [];
                    for (let s = 0; s < 2; s++) {
                        const imuBytes = await this.sendRequest(writer, 102, 2, 350);
                        const view = new DataView(imuBytes.buffer, imuBytes.byteOffset, imuBytes.byteLength);
                        samples.push({
                            ax: view.getInt16(0, true),
                            ay: view.getInt16(2, true),
                            az: view.getInt16(4, true),
                            gx: view.getInt16(6, true),
                            gy: view.getInt16(8, true),
                            gz: view.getInt16(10, true)
                        });
                        if (s === 0) await new Promise(r => setTimeout(r, 25));
                    }

                    const last = samples[samples.length - 1];
                    const maxGyro = Math.max(Math.abs(last.gx), Math.abs(last.gy), Math.abs(last.gz));
                    report.gyroText = `[${last.gx}, ${last.gy}, ${last.gz}]`;
                    if (maxGyro > 35) {
                        report.ok = false;
                        report.gyroOk = false;
                        report.errors.push(`Гіроскоп поза межами спокою: ${report.gyroText} (допустимо ±35)`);
                    }

                    const mag = Math.sqrt(last.ax * last.ax + last.ay * last.ay + last.az * last.az);
                    let scale1G = 1024;
                    if (mag < 750) scale1G = 512;
                    else if (mag > 1500) scale1G = 2048;

                    const gForce = mag / scale1G;
                    report.accText = `${gForce.toFixed(2)} G`;
                    if (gForce < 0.85 || gForce > 1.15) {
                        report.ok = false;
                        report.accOk = false;
                        report.errors.push(`Акселерометр поза межами: ${gForce.toFixed(2)}G (допустимо 0.85..1.15G)`);
                    }
                }
            }

            // 2. Барометр (MSP_ALTITUDE = 109, 2 швидких семпли)
            if (checkBaro) {
                if (!hasBaro) {
                    report.ok = false;
                    report.baroOk = false;
                    report.baroText = 'Не виявлено';
                    report.errors.push('Барометр не виявлено на шині (біт BARO=0)');
                } else {
                    const alts = [];
                    for (let s = 0; s < 2; s++) {
                        const altBytes = await this.sendRequest(writer, 109, 2, 350);
                        const view = new DataView(altBytes.buffer, altBytes.byteOffset, altBytes.byteLength);
                        const altMeters = view.getInt32(0, true) / 100;
                        alts.push(altMeters);
                        if (s === 0) await new Promise(r => setTimeout(r, 30));
                    }

                    const lastAlt = alts[alts.length - 1];
                    const spread = Math.max(...alts) - Math.min(...alts);
                    report.baroText = `${lastAlt.toFixed(2)} м`;

                    if (Math.abs(lastAlt) > 15.0 || spread > 1.5) {
                        report.ok = false;
                        report.baroOk = false;
                        report.errors.push(`Барометр поза межами: висота ${lastAlt.toFixed(2)}м, розкид ${spread.toFixed(2)}м (допустимо ±15м, шум ≤1.5м)`);
                    }
                }
            }

            // 3. Перевірка OSD: аналоговий чип (MAX7456) АБО цифровий інтерфейс (MSP DisplayPort)
            if (checkOsd) {
                try {
                    const osdBytes = await this.sendRequest(writer, 84, 2, 350);
                    const osdFlags = osdBytes.length > 0 ? osdBytes[0] : 0;
                    const isOsdEnabled = (osdFlags & (1 << 0)) !== 0;
                    const hasMax7456 = (osdFlags & (1 << 2)) !== 0;
                    const hasMspOsdFlag = (osdFlags & (1 << 4)) !== 0;

                    let hasDisplayPortUart = false;
                    if (!hasMax7456 && !hasMspOsdFlag) {
                        try {
                            const serialBytes = await this.sendRequest(writer, 54, 2, 350);
                            const sView = new DataView(serialBytes.buffer, serialBytes.byteOffset, serialBytes.byteLength);
                            for (let offset = 0; offset + 8 <= serialBytes.length; offset += 9) {
                                const funcMask = sView.getUint32(offset + 1, true);
                                if ((funcMask & (1 << 17)) !== 0 || (funcMask & 1) !== 0) {
                                    hasDisplayPortUart = true;
                                }
                            }
                        } catch (e) {}
                    }

                    if (hasMax7456) {
                        report.osdText = 'AT7456 OK';
                    } else if (isOsdEnabled && (hasMspOsdFlag || hasDisplayPortUart)) {
                        report.osdText = 'MSP DisplayPort OK';
                    } else if (isOsdEnabled) {
                        report.osdText = 'OSD активне';
                    } else {
                        report.ok = false;
                        report.osdOk = false;
                        report.osdText = 'Не виявлено';
                        report.errors.push('OSD вимкнено або чип MAX7456 не виявлено');
                    }
                } catch (e) {
                    report.ok = false;
                    report.osdOk = false;
                    report.osdText = 'Не відповідає';
                    report.errors.push('OSD не відповідає (MSP_OSD_CONFIG)');
                }
            }

            return report;
        } finally {
            try { writer.releaseLock(); } catch (e) {}
            await this.stopReadLoop();
            if (port.readable) {
                try { await port.close(); } catch (e) {}
            }
        }
    }

    async readBoardPassport(port) {
        await this.stopReadLoop();

        if (!port.readable) {
            await port.open({ baudRate: 115200 });
            await new Promise(r => setTimeout(r, 80));
        }

        this.startReadLoop(port);
        const writer = port.writable.getWriter();

        try {
            const decoder = new TextDecoder('ascii');

            const variantBytes = await this.sendRequest(writer, 2, 10, 300);
            const variant = decoder.decode(variantBytes);

            const verBytes = await this.sendRequest(writer, 3, 3, 400);
            const version = `${verBytes[0]}.${verBytes[1]}.${verBytes[2]}`;

            const buildBytes = await this.sendRequest(writer, 5, 3, 400);
            const buildDate = decoder.decode(buildBytes.slice(0, 11)).trim();

            const boardBytes = await this.sendRequest(writer, 4, 3, 400);
            let targetName = decoder.decode(boardBytes.slice(0, 4));
            if (boardBytes.length > 9) {
                const targetLen = boardBytes[8];
                if (targetLen > 0 && boardBytes.length >= 9 + targetLen) {
                    targetName = decoder.decode(boardBytes.slice(9, 9 + targetLen));
                }
            }

            const uidBytes = await this.sendRequest(writer, 160, 3, 400);
            const hexParts = Array.from(uidBytes).map(b => b.toString(16).padStart(2, '0').toUpperCase());
            const uid = `${hexParts.slice(0, 4).join('')}-${hexParts.slice(4, 8).join('')}-${hexParts.slice(8, 12).join('')}`;

            const batBytes = await this.sendRequest(writer, 130, 3, 400);
            const vbatRaw = batBytes.length >= 11 ? (batBytes[9] | (batBytes[10] << 8)) / 100 : batBytes[1] / 10;

            return {
                target: targetName,
                firmware: `${variant} ${version} (${buildDate})`,
                uid: uid,
                vbat: vbatRaw
            };
        } finally {
            try { writer.releaseLock(); } catch (e) {}
            await this.stopReadLoop();
            if (port.readable) {
                try { await port.close(); } catch (e) {}
            }
        }
    }
}
````

## File: js/modules/stm32-dfu.js
````javascript
export class Stm32Dfu {
    constructor(logger) {
        this.log = logger;
        // Резервна карта секторів STM32F405 (1 МБ)
        this.f405Sectors = [
            { start: 0x08000000, size: 16 * 1024 },
            { start: 0x08004000, size: 16 * 1024 },
            { start: 0x08008000, size: 16 * 1024 },
            { start: 0x0800C000, size: 16 * 1024 },
            { start: 0x08010000, size: 64 * 1024 },
            { start: 0x08020000, size: 128 * 1024 },
            { start: 0x08040000, size: 128 * 1024 },
            { start: 0x08060000, size: 128 * 1024 },
            { start: 0x08080000, size: 128 * 1024 },
            { start: 0x080A0000, size: 128 * 1024 },
            { start: 0x080C0000, size: 128 * 1024 },
            { start: 0x080E0000, size: 128 * 1024 }
        ];

        // Резервна карта секторів STM32H743 (2 МБ: 16 секторів по 128 КБ у двох банках)
        this.h743Sectors = Array.from({ length: 16 }, (_, i) => ({
            start: (0x08000000 + i * 128 * 1024) >>> 0,
            size: 128 * 1024
        }));
    }

    async findDfuDevice() {
        const devices = await navigator.usb.getDevices();
        return devices.find(d => d.vendorId === 0x0483 && d.productId === 0xDF11) || null;
    }

    async openDeviceWithRetry(device, retries = 6) {
        for (let attempt = 1; attempt <= retries; attempt++) {
            try {
                if (!device.opened) {
                    await device.open();
                }
                return;
            } catch (err) {
                if (attempt === retries) {
                    throw new Error(`Windows заблокувала доступ до DFU (${err.message}). Закрийте Betaflight Configurator/інші вкладки або перевірте драйвер WinUSB у Zadig.`);
                }
                await new Promise(r => setTimeout(r, 200));
            }
        }
    }

    parseDfuInterfaceLayout(interfaceName) {
        if (!interfaceName || !interfaceName.includes('/')) return null;

        const parts = interfaceName.split('/').map(p => p.trim()).filter(Boolean);
        const sectors = [];
        let currentAddr = null;

        for (const part of parts) {
            if (part.startsWith('@')) continue;
            if (/^0x[0-9a-fA-F]+$/.test(part)) {
                currentAddr = parseInt(part, 16) >>> 0;
                continue;
            }
            if (currentAddr !== null && part.includes('*')) {
                const groups = part.split(',');
                for (const grp of groups) {
                    const match = grp.trim().match(/^(\d+)\*(\d+)([KMB]?)/i);
                    if (match) {
                        const count = parseInt(match[1], 10);
                        const rawSize = parseInt(match[2], 10);
                        const unit = (match[3] || '').toUpperCase();
                        const mult = unit === 'M' ? 1024 * 1024 : (unit === 'K' ? 1024 : 1);
                        const sectorSize = rawSize * mult;

                        for (let i = 0; i < count; i++) {
                            sectors.push({ start: currentAddr, size: sectorSize });
                            currentAddr = (currentAddr + sectorSize) >>> 0;
                        }
                    }
                }
            }
        }

        return sectors.length > 0 ? sectors : null;
    }

    async dnload(device, blockNum, data) {
        const res = await device.controlTransferOut({
            requestType: 'class',
            recipient: 'interface',
            request: 0x01, // DFU_DNLOAD
            value: blockNum,
            index: 0
        }, data);
        if (res.status !== 'ok') {
            throw new Error(`Помилка DFU_DNLOAD (блок ${blockNum})`);
        }
    }

    async getStatus(device) {
        const res = await device.controlTransferIn({
            requestType: 'class',
            recipient: 'interface',
            request: 0x03, // DFU_GETSTATUS
            value: 0,
            index: 0
        }, 6);

        if (res.status !== 'ok' || res.data.byteLength < 6) {
            throw new Error('Не вдалося отримати статус DFU');
        }

        const status = res.data.getUint8(0);
        const pollTimeout = res.data.getUint8(1) | (res.data.getUint8(2) << 8) | (res.data.getUint8(3) << 16);
        const state = res.data.getUint8(4);
        return { status, pollTimeout, state };
    }

    async clearStatus(device) {
        await device.controlTransferOut({
            requestType: 'class',
            recipient: 'interface',
            request: 0x04, // DFU_CLRSTATUS
            value: 0,
            index: 0
        });
    }

    async waitForIdle(device) {
        while (true) {
            const st = await this.getStatus(device);
            if (st.status !== 0x00) {
                throw new Error(`DFU повернув код помилки: 0x${st.status.toString(16)}`);
            }
            if (st.state === 5 || st.state === 2) {
                return st;
            }
            if (st.state === 10) {
                await this.clearStatus(device);
                throw new Error('Контролер перейшов у стан dfuERROR');
            }
            const delay = Math.max(st.pollTimeout, 2);
            await new Promise(r => setTimeout(r, delay));
        }
    }

    async sendSpecialCommand(device, cmdByte, address) {
        const payload = new Uint8Array(5);
        payload[0] = cmdByte;
        payload[1] = address & 0xFF;
        payload[2] = (address >> 8) & 0xFF;
        payload[3] = (address >> 16) & 0xFF;
        payload[4] = (address >> 24) & 0xFF;

        await this.dnload(device, 0, payload);
        await this.waitForIdle(device);
    }

    async detectSectorMap(device, segments = []) {
        try {
            const iface = device.configuration.interfaces[0];
            const alt0 = iface.alternates.find(a => a.alternateSetting === 0) || iface.alternates[0];
            const parsed = this.parseDfuInterfaceLayout(alt0?.interfaceName);
            if (parsed) {
                this.log(`[DFU] Визначено карту пам'яті з USB-дескриптора (${parsed.length} секторів).`, 'info');
                return parsed;
            }
        } catch (e) {}

        const maxAddr = segments.reduce((m, s) => Math.max(m, (s.address + s.data.length) >>> 0), 0);
        if (maxAddr > 0x08100000) {
            this.log('[DFU] Виявлено прошивку > 1 МБ — застосовано карту секторів STM32H743 (128 КБ).', 'info');
            return this.h743Sectors;
        }

        try {
            await this.sendSpecialCommand(device, 0x41, 0x08004000);
            this.log('[DFU] Визначено архітектуру STM32F405.', 'info');
            return this.f405Sectors;
        } catch (e) {
            await this.clearStatus(device).catch(() => {});
            this.log('[DFU] Визначено архітектуру STM32H743 (сектори по 128 КБ).', 'info');
            return this.h743Sectors;
        }
    }

    async flashSegments(device, segments, onProgress) {
        await this.openDeviceWithRetry(device);
        if (device.configuration === null) {
            await device.selectConfiguration(1);
        }
        await device.claimInterface(0);
        await device.selectAlternateInterface(0, 0);

        try {
            const initial = await this.getStatus(device);
            if (initial.state === 10) {
                await this.clearStatus(device);
            }

            const allSectors = await this.detectSectorMap(device, segments);

            const sectorsToErase = allSectors.filter(sec => {
                const secEnd = (sec.start + sec.size) >>> 0;
                return segments.some(seg => {
                    const segStart = seg.address >>> 0;
                    const segEnd = (seg.address + seg.data.length) >>> 0;
                    return segStart < secEnd && segEnd > sec.start;
                });
            });

            this.log(`[DFU] Стирання ${sectorsToErase.length} робочих секторів Flash...`, 'info');
            for (let i = 0; i < sectorsToErase.length; i++) {
                await this.sendSpecialCommand(device, 0x41, sectorsToErase[i].start);
                if (onProgress) onProgress(Math.round(((i + 1) / sectorsToErase.length) * 20));
            }

            const transferSize = 4096;
            const totalBytes = segments.reduce((sum, s) => sum + s.data.length, 0);
            let writtenBytes = 0;

            this.log(`[DFU] Запис прошивки (${(totalBytes / 1024).toFixed(1)} КБ) блоками по ${transferSize} байт...`, 'info');

            for (const seg of segments) {
                let offset = 0;
                while (offset < seg.data.length) {
                    const chunkLen = Math.min(transferSize, seg.data.length - offset);
                    const chunk = seg.data.slice(offset, offset + chunkLen);
                    const targetAddr = (seg.address + offset) >>> 0;

                    await this.sendSpecialCommand(device, 0x21, targetAddr);
                    await this.dnload(device, 2, chunk);
                    await this.waitForIdle(device);

                    offset += chunkLen;
                    writtenBytes += chunkLen;

                    if (onProgress) {
                        const pct = 20 + Math.round((writtenBytes / totalBytes) * 80);
                        onProgress(pct);
                    }
                }
            }

            this.log('[DFU] Завершення запису та перезавантаження контролера...', 'info');
            await this.sendSpecialCommand(device, 0x21, 0x08000000);
            await this.dnload(device, 0, new Uint8Array(0));

            try {
                const st = await this.getStatus(device);
                await new Promise(r => setTimeout(r, Math.max(st.pollTimeout, 50)));
            } catch (e) {}

        } finally {
            try { await device.releaseInterface(0); } catch (e) {}
            try { await device.close(); } catch (e) {}
        }
    }
}
````

## File: js/app.js
````javascript
import { FcFlasher } from './modules/fc-flasher.js';
import { EscAm32 } from './modules/esc-am32.js';
import { MspClient } from './modules/msp-client.js';
import { HexParser } from './modules/hex-parser.js';

class ProductionApp {
    constructor() {
        this.isRunning = false;
        this.isProcessingBoard = false;
        this.awaitingDisconnect = false;
        this.flashedCount = 0;
        this.repeatCount = 0;
        this.errorCount = 0;
        this.flashedUids = new Set();
        this.currentPort = null;
        this.lastBoardSnapshot = null;

        // Кеш попередньо розпарсених файлів у пам'яті
        this.files = {
            fcHex: null,
            fcPreset: null,
            escHex: null,
            escBin: null
        };

        this.fcModule = new FcFlasher(this.log.bind(this));
        this.escModule = new EscAm32(this.log.bind(this));
        this.mspClient = new MspClient(this.log.bind(this));

        this.initElements();
        this.bindEvents();
        this.checkBrowserSupport();
    }

    initElements() {
        this.statusBanner = document.getElementById('statusBanner');
        this.statusTitle = document.getElementById('statusTitle');
        this.statusDesc = document.getElementById('statusDesc');
        this.confirmActions = document.getElementById('confirmActions');
        this.confirmYesBtn = document.getElementById('confirmYesBtn');
        this.confirmNoBtn = document.getElementById('confirmNoBtn');
        
        this.progressWrapper = document.getElementById('progressWrapper');
        this.stepProgressFill = document.getElementById('stepProgressFill');
        this.stepProgressPercent = document.getElementById('stepProgressPercent');
        this.progressFill = document.getElementById('progressFill');
        this.progressPercent = document.getElementById('progressPercent');

        this.infoTarget = document.getElementById('infoTarget');
        this.infoFirmware = document.getElementById('infoFirmware');
        this.infoUid = document.getElementById('infoUid');
        this.infoVbat = document.getElementById('infoVbat');
        this.infoGyro = document.getElementById('infoGyro');
        this.infoAcc = document.getElementById('infoAcc');
        this.infoBaro = document.getElementById('infoBaro');
        this.infoOsd = document.getElementById('infoOsd');
        this.refreshSensorsBtn = document.getElementById('refreshSensorsBtn');

        this.startCycleBtn = document.getElementById('startCycleBtn');
        this.stopCycleBtn = document.getElementById('stopCycleBtn');
        this.grantDfuBtn = document.getElementById('grantDfuBtn');
        this.grantMspBtn = document.getElementById('grantMspBtn');
        this.downloadAllowRegBtn = document.getElementById('downloadAllowRegBtn');
        this.downloadRemoveRegBtn = document.getElementById('downloadRemoveRegBtn');
        this.counterValue = document.getElementById('counterValue');
        this.repeatCountValue = document.getElementById('repeatCountValue');
        this.errorCountValue = document.getElementById('errorCountValue');
        this.resetCounterBtn = document.getElementById('resetCounterBtn');
        this.consoleOutput = document.getElementById('consoleOutput');
        this.clearLogBtn = document.getElementById('clearLogBtn');
        this.chkForcePreset = document.getElementById('chkForcePreset');

        this.tasks = {
            checkSensors: { chk: document.getElementById('chkCheckSensors'), ctrl: null },
            flashFc: { chk: document.getElementById('chkFlashFc'), ctrl: document.getElementById('ctrlFlashFc') },
            presetFc: { chk: document.getElementById('chkPresetFc'), ctrl: document.getElementById('ctrlPresetFc') },
            calibAcc: { chk: document.getElementById('chkCalibAcc'), ctrl: null },
            flashEsc: { chk: document.getElementById('chkFlashEsc'), ctrl: document.getElementById('ctrlFlashEsc') },
            configEsc: { chk: document.getElementById('chkConfigEsc'), ctrl: document.getElementById('ctrlConfigEsc') },
            reverseEsc: { chk: document.getElementById('chkReverseEsc'), ctrl: document.getElementById('ctrlReverseEsc') }
        };

        this.fileInputs = [
            { input: 'fileFcHex', label: 'labelFcHex', key: 'fcHex' },
            { input: 'fileFcPreset', label: 'labelFcPreset', key: 'fcPreset' },
            { input: 'fileEscHex', label: 'labelEscHex', key: 'escHex' },
            { input: 'fileEscBin', label: 'labelEscBin', key: 'escBin' }
        ];
    }

    isFlightControllerPort(port) {
        if (!port || typeof port.getInfo !== 'function') return false;
        const info = port.getInfo();
        // 0x0483 (1155) = STM32 VCP, 0x2E3C (11836) = Artery AT32 VCP
        return info.usbVendorId === 0x0483 || info.usbVendorId === 0x2E3C;
    }

    bindEvents() {
        Object.values(this.tasks).forEach(task => {
            if (!task.ctrl) return;
            
            const syncTaskState = () => {
                const isChecked = task.chk.checked;
                task.ctrl.classList.toggle('disabled', !isChecked);
                task.ctrl.querySelectorAll('input').forEach(el => {
                    el.disabled = !isChecked;
                });
            };

            syncTaskState();
            task.chk.addEventListener('change', syncTaskState);
        });

        // Попередній парсинг і валідація файлів одразу при виборі
        this.fileInputs.forEach(item => {
            const inputEl = document.getElementById(item.input);
            const labelEl = document.getElementById(item.label);

            inputEl.addEventListener('change', async (e) => {
                const file = e.target.files[0];
                if (!file) return;

                try {
                    if (item.key === 'fcHex') {
                        const hexText = await file.text();
                        const segments = HexParser.parse(hexText);
                        if (segments.length === 0) {
                            throw new Error('Файл прошивки .hex порожній або пошкоджений');
                        }
                        const totalKb = (segments.reduce((s, seg) => s + seg.data.length, 0) / 1024).toFixed(1);
                        this.files.fcHex = { name: file.name, segments };
                        labelEl.textContent = `📄 ${file.name} (${totalKb} КБ у кеші)`;
                        labelEl.classList.add('has-file');
                        this.log(`✔ Завантажено та розпарсено прошивку FC: ${file.name} (${segments.length} сегм., ${totalKb} КБ)`, 'success');
                    } else if (item.key === 'fcPreset') {
                        const rawText = await file.text();
                        const lines = rawText
                            .split(/\r?\n/)
                            .map(l => l.trim())
                            .filter(l => l.length > 0 && !l.startsWith('#') && l.toLowerCase() !== 'save' && l.toLowerCase() !== 'exit');
                        if (lines.length === 0) {
                            throw new Error('Файл пресету .txt не містить команд');
                        }
                        this.files.fcPreset = { name: file.name, lines };
                        labelEl.textContent = `📄 ${file.name} (${lines.length} команд у кеші)`;
                        labelEl.classList.add('has-file');
                        this.log(`✔ Завантажено та підготовлено пресет FC: ${file.name} (${lines.length} команд)`, 'success');
                    } else if (item.key === 'escHex') {
                        const hexText = await file.text();
                        const prepared = EscAm32.prepareFirmwareImage(hexText, file.name);
                        const codeKb = ((prepared.totalImageSize - prepared.appStartOffset) / 1024).toFixed(1);
                        this.files.escHex = prepared;
                        labelEl.textContent = `📄 ${file.name} (${codeKb} КБ у кеші)`;
                        labelEl.classList.add('has-file');
                        this.log(`✔ Завантажено та підготовлено прошивку ESC: ${file.name} (${codeKb} КБ, ${prepared.nonEmptyChunks.length} блоків)`, 'success');
                    } else if (item.key === 'escBin') {
                        const arrayBuf = await file.arrayBuffer();
                        const data = new Uint8Array(arrayBuf);
                        if (data.length < 32 || data.length > 1024) {
                            throw new Error(`Некоректний розмір .bin файлу конфігурації (${data.length} байт)`);
                        }
                        this.files.escBin = { name: file.name, data };
                        labelEl.textContent = `📄 ${file.name} (${data.length} Б у кеші)`;
                        labelEl.classList.add('has-file');
                        this.log(`✔ Завантажено та закешовано конфіг ESC: ${file.name} (${data.length} байт)`, 'success');
                    }
                } catch (err) {
                    this.files[item.key] = null;
                    labelEl.classList.remove('has-file');
                    this.log(`✖ Помилка розбору файлу ${file.name}: ${err.message}`, 'error');
                }
            });
        });

        for (let i = 1; i <= 4; i++) {
            const chk = document.getElementById(`motor${i}Rev`);
            chk.addEventListener('change', () => {
                const small = chk.nextElementSibling.querySelector('small');
                small.textContent = chk.checked ? 'Реверс' : 'Норма';
            });
        }

        this.grantDfuBtn.addEventListener('click', () => this.requestDfuAccess());
        this.grantMspBtn.addEventListener('click', () => this.requestMspAccess());
        this.downloadAllowRegBtn.addEventListener('click', () => this.downloadAutoAccessReg(true));
        this.downloadRemoveRegBtn.addEventListener('click', () => this.downloadAutoAccessReg(false));
        this.refreshSensorsBtn.addEventListener('click', () => this.refreshSensorsManual());
        this.startCycleBtn.addEventListener('click', () => this.startPipeline());
        this.stopCycleBtn.addEventListener('click', () => this.stopPipeline());

        this.resetCounterBtn.addEventListener('click', () => {
            this.flashedCount = 0;
            this.repeatCount = 0;
            this.errorCount = 0;
            this.flashedUids.clear();
            this.counterValue.textContent = '0';
            this.repeatCountValue.textContent = '0';
            this.errorCountValue.textContent = '0';
            this.log('Лічильники та історія серійних номерів сесії очищені.', 'info');
        });
        this.clearLogBtn.addEventListener('click', () => {
            this.clearLog();
        });

        if ('serial' in navigator) {
            navigator.serial.addEventListener('connect', (e) => {
                if (this.isFlightControllerPort(e.target)) {
                    this.handlePhysicalConnect(e.target);
                }
            });

            navigator.serial.addEventListener('disconnect', (e) => {
                if (this.isFlightControllerPort(e.target)) {
                    this.handlePhysicalDisconnect(e.target);
                }
            });

            navigator.serial.getPorts().then((ports) => {
                const fcPorts = ports.filter(p => this.isFlightControllerPort(p));
                if (fcPorts.length > 0) {
                    this.grantMspBtn.style.borderColor = 'var(--accent-green-hover)';
                    this.grantMspBtn.textContent = '✔ MSP дозволено';
                    this.handlePhysicalConnect(fcPorts[0]);
                }
            });
        }
    }

    // Повторне ручне зчитування показників датчиків та OSD по кнопці
    async refreshSensorsManual() {
        if (this.isProcessingBoard) {
            this.log('Зачекайте завершення поточної операції прошивки.', 'warn');
            return;
        }

        let port = this.currentPort;
        if (!port && 'serial' in navigator) {
            const ports = await navigator.serial.getPorts();
            const fcPorts = ports.filter(p => this.isFlightControllerPort(p));
            if (fcPorts.length > 0) {
                port = fcPorts[0];
                this.currentPort = port;
            }
        }

        if (!port) {
            this.log('Борт не підключено. Підключіть контролер по USB.', 'warn');
            return;
        }

        this.refreshSensorsBtn.disabled = true;
        this.isProcessingBoard = true;

        try {
            this.log('Повторне опитування датчиків та OSD...', 'info');
            const sensorReport = await this.mspClient.checkSensors(port, { checkImu: true, checkBaro: true, checkOsd: true });
            this.updateSensorsDisplay(sensorReport);

            if (this.lastBoardSnapshot) {
                this.lastBoardSnapshot.sensorReport = sensorReport;
                this.lastBoardSnapshot.timestamp = Date.now();
            }

            if (sensorReport.ok) {
                this.log(
                    `✔ Датчики OK | Гіроскоп: ${sensorReport.gyroText} | Акселерометр: ${sensorReport.accText} | Барометр: ${sensorReport.baroText} | OSD: ${sensorReport.osdText}`,
                    'success'
                );
            } else {
                sensorReport.errors.forEach(errText => this.log(`✖ [Датчики] ${errText}`, 'error'));
            }
        } catch (err) {
            this.log(`Помилка оновлення датчиків: ${err.message}`, 'error');
        } finally {
            this.isProcessingBoard = false;
            this.refreshSensorsBtn.disabled = false;
        }
    }

    downloadAutoAccessReg(enable) {
        const origin = window.location.origin;
        const urls = new Set([origin]);
        if (origin.includes('localhost')) {
            urls.add(origin.replace('localhost', '127.0.0.1'));
        } else if (origin.includes('127.0.0.1')) {
            urls.add(origin.replace('127.0.0.1', 'localhost'));
        }

        const urlsList = Array.from(urls);
        let regContent = 'Windows Registry Editor Version 5.00\r\n\r\n';

        if (enable) {
            const serialJson = JSON.stringify([{
                devices: [{ vendor_id: 1155, product_id: 22336 }],
                urls: urlsList
            }]).replace(/"/g, '\\"');

            const usbJson = JSON.stringify([{
                devices: [{ vendor_id: 1155, product_id: 57105 }],
                urls: urlsList
            }]).replace(/"/g, '\\"');

            regContent += '[HKEY_LOCAL_MACHINE\\SOFTWARE\\Policies\\Google\\Chrome]\r\n';
            regContent += `"SerialAllowUsbDevicesForUrls"="${serialJson}"\r\n`;
            regContent += `"WebUsbAllowDevicesForUrls"="${usbJson}"\r\n\r\n`;

            regContent += '[HKEY_LOCAL_MACHINE\\SOFTWARE\\Policies\\Microsoft\\Edge]\r\n';
            regContent += `"SerialAllowUsbDevicesForUrls"="${serialJson}"\r\n`;
            regContent += `"WebUsbAllowDevicesForUrls"="${usbJson}"\r\n`;
        } else {
            regContent += '[HKEY_LOCAL_MACHINE\\SOFTWARE\\Policies\\Google\\Chrome]\r\n';
            regContent += '"SerialAllowUsbDevicesForUrls"=-\r\n';
            regContent += '"WebUsbAllowDevicesForUrls"=-\r\n\r\n';

            regContent += '[HKEY_LOCAL_MACHINE\\SOFTWARE\\Policies\\Microsoft\\Edge]\r\n';
            regContent += '"SerialAllowUsbDevicesForUrls"=-\r\n';
            regContent += '"WebUsbAllowDevicesForUrls"=-\r\n';
        }

        const blob = new Blob([regContent], { type: 'application/x-ms-regedit' });
        const url = URL.createObjectURL(blob);
        const a = document.createElement('a');
        const fileName = enable ? 'fc_auto_allow.reg' : 'fc_auto_remove.reg';
        a.href = url;
        a.download = fileName;
        document.body.appendChild(a);
        a.click();
        document.body.removeChild(a);
        URL.revokeObjectURL(url);

        if (enable) {
            this.log(`Завантажено файл ${fileName} для адреси ${origin}. Запустіть його (двічі клікніть) і перезапустіть браузер!`, 'success');
        } else {
            this.log(`Завантажено файл ${fileName} для видалення авто-доступу. Запустіть його та перезапустіть браузер.`, 'warn');
        }
    }

    checkBrowserSupport() {
        if (!('usb' in navigator) || !('serial' in navigator)) {
            this.log('УВАГА: WebUSB або Web Serial не підтримуються! Відкрийте сайт через HTTPS або localhost у Chrome/Edge.', 'error');
        } else {
            this.log('Система готова. WebUSB та Web Serial API доступні.', 'success');
        }
    }

    async requestDfuAccess() {
        try {
            const device = await navigator.usb.requestDevice({
                filters: [{ vendorId: 0x0483, productId: 0xDF11 }]
            });
            this.grantDfuBtn.style.borderColor = 'var(--accent-green-hover)';
            this.grantDfuBtn.textContent = '✔ DFU дозволено';
            this.log(`Доступ до DFU отримано: ${device.productName || 'STM32 BOOTLOADER'}`, 'success');
        } catch (err) {
            this.log(`Запит доступу до DFU скасовано: ${err.message}`, 'warn');
        }
    }

    async requestMspAccess() {
        try {
            const port = await navigator.serial.requestPort({
                filters: [{ usbVendorId: 0x0483 }, { usbVendorId: 0x2E3C }]
            });
            this.grantMspBtn.style.borderColor = 'var(--accent-green-hover)';
            this.grantMspBtn.textContent = '✔ MSP дозволено';
            this.log('COM-порт обрано. Зчитування інформації...', 'info');
            await this.handlePhysicalConnect(port);
        } catch (err) {
            this.log(`Помилка вибору MSP порту: ${err.message}`, 'error');
        }
    }

    validateConfig() {
        const t = this.tasks;
        const actionTasks = [t.flashFc, t.presetFc, t.calibAcc, t.flashEsc, t.configEsc, t.reverseEsc];
        const anySelected = actionTasks.some(item => item.chk.checked);
        if (!anySelected) {
            this.log('Помилка: Не обрано жодної операції прошивки або налаштування!', 'error');
            return false;
        }
        if (t.flashFc.chk.checked && !this.files.fcHex) {
            this.log('Помилка: Обрано прошивку FC, але не вказано .hex файл!', 'error');
            return false;
        }
        if (t.presetFc.chk.checked && !this.files.fcPreset) {
            this.log('Помилка: Обрано завантаження пресету FC, але не вказано .txt файл!', 'error');
            return false;
        }
        if (t.flashEsc.chk.checked && !this.files.escHex) {
            this.log('Помилка: Обрано прошивку ESC, але не вказано .hex файл!', 'error');
            return false;
        }
        if (t.configEsc.chk.checked && !this.files.escBin) {
            this.log('Помилка: Обрано конфігурацію ESC, але не вказано .bin файл!', 'error');
            return false;
        }
        return true;
    }

    async startPipeline() {
        if (!this.validateConfig()) return;

        this.isRunning = true;
        this.isProcessingBoard = false;
        this.awaitingDisconnect = false;
        this.startCycleBtn.style.display = 'none';
        this.stopCycleBtn.style.display = 'inline-block';

        this.setInputsLocked(true);
        this.setStatus('waiting', 'ОЧІКУВАННЯ ПІДКЛЮЧЕННЯ ПЛАТИ...', 'Підключіть польотний контролер по USB');
        this.log('=== КОНВЕЄР ЗАПУЩЕНО. Очікування підключення USB ===', 'warn');

        const ports = await navigator.serial.getPorts();
        const fcPorts = ports.filter(p => this.isFlightControllerPort(p));
        if (fcPorts.length > 0) {
            this.currentPort = fcPorts[0];
            await this.processRealBoard(fcPorts[0]);
        }
    }

    stopPipeline() {
        this.isRunning = false;
        this.isProcessingBoard = false;
        this.awaitingDisconnect = false;
        this.startCycleBtn.style.display = 'inline-block';
        this.stopCycleBtn.style.display = 'none';
        this.progressWrapper.style.display = 'none';
        this.confirmActions.style.display = 'none';

        this.setInputsLocked(false);
        this.setStatus('idle', 'ОЧІКУВАННЯ ЗАПУСКУ', 'Цикл зупинено оператором');
        this.log('=== КОНВЕЄР ЗУПИНЕНО ===', 'warn');
    }

    // Форматування тривалості у хвилини та секунди (наприклад: "1 хв 14.5 с" або "28.3 с")
    formatDuration(ms) {
        const totalSec = ms / 1000;
        if (totalSec < 60) {
            return `${totalSec.toFixed(1)} с`;
        }
        const minutes = Math.floor(totalSec / 60);
        const seconds = (totalSec % 60).toFixed(1);
        return `${minutes} хв ${seconds} с`;
    }

    askRepeatConfirmation(uid) {
        return new Promise((resolve) => {
            this.setStatus(
                'working',
                'УВАГА! БОРТ ВЖЕ ПРОШИВАВСЯ У ЦІЙ СЕСІЇ',
                `Серійний номер ${uid} вже є в базі сесії. Прошити його повторно?`
            );
            this.confirmActions.style.display = 'flex';
            this.progressWrapper.style.display = 'none';

            const cleanup = (answer) => {
                this.confirmActions.style.display = 'none';
                this.confirmYesBtn.onclick = null;
                this.confirmNoBtn.onclick = null;
                resolve(answer);
            };

            this.confirmYesBtn.onclick = () => cleanup(true);
            this.confirmNoBtn.onclick = () => cleanup(false);
        });
    }

    async waitForBatteryVoltage(port) {
        this.setStatus('working', 'ПІДКЛЮЧІТЬ БАТАРЕЮ (LiPo)!', 'Для операцій з ESC потрібне живлення АКБ. Очікування підключення...');
        this.log('Блокування старту: немає напруги АКБ (< 6.0V). Підключіть батарею!', 'warn');

        while (this.isRunning && this.currentPort) {
            await new Promise(r => setTimeout(r, 400));
            if (!this.isRunning || !this.currentPort) return false;

            try {
                const vbat = await this.mspClient.readBatteryVoltage(port);
                if (typeof vbat === 'number') {
                    this.updateVbatDisplay(vbat);
                    if (vbat >= 6.0) {
                        this.log(`✔ Батарею підключено (${vbat.toFixed(1)}V). Продовжую...`, 'success');
                        return true;
                    }
                }
            } catch (e) {}
        }
        return false;
    }

    async pollMotorsWithRetry(onStepProgress) {
        for (let attempt = 1; attempt <= 5; attempt++) {
            if (!this.isRunning) return false;
            this.log(`[ESC] Опитування двигунів M1–M4 (спроба ${attempt}/5)...`, 'info');
            const abortOnAnyFail = (attempt < 5);
            const missingMotors = await this.escModule.checkAllMotors((pct, label) => {
                if (onStepProgress) onStepProgress(pct, `${label} (спроба ${attempt}/5)`);
            }, abortOnAnyFail);

            if (missingMotors.length === 0) {
                this.log('✔ Усі 4 двигуни (M1–M4) на зв\'язку.', 'success');
                return true;
            }

            if (attempt < 5) {
                this.log(`[ESC] Миттєвий повтор опитування (спроба ${attempt + 1}/5)...`, 'warn');
                await new Promise(r => setTimeout(r, 400));
            }
        }
        return false;
    }

    // Головний бойовий цикл обробки реального борту (Порядок: Діагностика -> ESC -> FC)
    async processRealBoard(port) {
        if (!this.isRunning || this.isProcessingBoard || this.awaitingDisconnect) return;
        this.isProcessingBoard = true;
        this.refreshSensorsBtn.disabled = true;

        // Накопичуємо лише чистий час діагностики (без очікування фізичного підключення АКБ або підтвердження оператора)
        let diagActiveMs = 0;

        try {
            let passport;
            let sensorReport;

            const hasFreshCache = this.lastBoardSnapshot &&
                this.lastBoardSnapshot.port === port &&
                (Date.now() - this.lastBoardSnapshot.timestamp) < 6000;

            if (hasFreshCache) {
                passport = this.lastBoardSnapshot.passport;
                sensorReport = this.lastBoardSnapshot.sensorReport;
                diagActiveMs += this.lastBoardSnapshot.diagDurationMs || 0;
                this.log(`>>> Використано дані щойно прочитаного борту: ${passport.target} (${passport.uid})`, 'info');
            } else {
                const mspDiagStart = performance.now();
                this.setStatus('working', 'ДІАГНОСТИКА ПІДКЛЮЧЕНОГО БОРТУ', 'Зчитування паспорта та перевірка датчиків по MSP...');
                this.log('>>> Початок діагностики підключеного борту...', 'info');
                passport = await this.mspClient.readBoardPassport(port);
                this.updateBoardInfo(passport);

                const vbatHtml = passport.vbat >= 6.0
                    ? `${passport.vbat.toFixed(1)}V`
                    : `<span class="log-error">${passport.vbat.toFixed(1)}V</span>`;
                this.log(`✔ Паспорт борту: ${passport.target} | ${passport.firmware} | UID: ${passport.uid} | VBAT: ${vbatHtml}`, 'success');

                this.setStatus('working', 'ЗЧИТУВАННЯ ПОКАЗНИКІВ ДАТЧИКІВ', 'Опитування гіроскопа, акселерометра, барометра та OSD...');
                sensorReport = await this.mspClient.checkSensors(port, { checkImu: true, checkBaro: true, checkOsd: true });
                this.updateSensorsDisplay(sensorReport);

                if (sensorReport.ok) {
                    this.log(
                        `✔ Датчики в межах норми | Гіроскоп: ${sensorReport.gyroText} | Акселерометр: ${sensorReport.accText} | Барометр: ${sensorReport.baroText} | OSD: ${sensorReport.osdText}`,
                        'success'
                    );
                } else {
                    sensorReport.errors.forEach(errText => this.log(`✖ [Датчики] ${errText}`, 'error'));
                }
                diagActiveMs += (performance.now() - mspDiagStart);
            }

            if (!sensorReport.ok) {
                if (this.tasks.checkSensors.chk.checked) {
                    this.incrementErrorCount();
                    throw new Error(`Несправний датчик: ${sensorReport.errors[0]}`);
                } else if (hasFreshCache) {
                    this.log('⚠ Виявлено відхилення датчиків, але перевірка для прошивки вимкнена — продовжую роботу...', 'warn');
                }
            }

            // 2. Перевірка серійного номера (UID)
            const isRepeatBoard = this.flashedUids.has(passport.uid);
            if (isRepeatBoard) {
                this.isProcessingBoard = false;
                this.log(`Виявлено дублікат UID (${passport.uid}). Очікування рішення оператора...`, 'warn');
                const shouldRepeat = await this.askRepeatConfirmation(passport.uid);
                this.isProcessingBoard = true;

                if (!shouldRepeat) {
                    this.log('Повторну прошивку скасовано оператором. Відключіть борт.', 'warn');
                    this.awaitingDisconnect = true;
                    this.isProcessingBoard = false;
                    this.refreshSensorsBtn.disabled = false;
                    this.setStatus('done', 'ОПЕРАЦІЮ СКАСОВАНО — ВІДКЛЮЧІТЬ КАБЕЛЬ', 'Відключіть цей борт, щоб перейти до наступного.');
                    return;
                }
                this.log('Оператор підтвердив повторну прошивку борту.', 'info');
            }

            // 3. Очікування батареї (не рахуємо в час діагностики) та опитування ESC (рахуємо в час діагностики)
            const needEsc = this.tasks.flashEsc.chk.checked || this.tasks.configEsc.chk.checked || this.tasks.reverseEsc.chk.checked;

            if (needEsc) {
                if (passport.vbat < 6.0) {
                    const batOk = await this.waitForBatteryVoltage(port);
                    if (!batOk) return;
                }

                const escDiagStart = performance.now();
                this.escModule.resetBoardCache();
                await this.escModule.fourWay.beginSession();

                this.setStatus('working', 'ПЕРЕВІРКА РЕГУЛЯТОРІВ ESC', 'Опитування всіх 4 двигунів (M1–M4) перед стартом...');
                const allMotorsOk = await this.pollMotorsWithRetry((pct, label) => {
                    this.statusDesc.textContent = label;
                });
                if (!allMotorsOk) {
                    await this.escModule.fourWay.endSession();
                    this.incrementErrorCount();
                    throw new Error('Не відповідають усі двигуни ESC після 5 спроб опитування!');
                }
                diagActiveMs += (performance.now() - escDiagStart);
            }

            const diagTimeText = `${(diagActiveMs / 1000).toFixed(1)} с`;

            // 4. Формуємо чергу операцій прошивки та налаштування
            let boardHasErrors = false;
            const steps = [];

            if (needEsc) {
                if (this.tasks.flashEsc.chk.checked) {
                    steps.push({
                        name: 'Прошивка ESC',
                        isEscStep: true,
                        fn: (reportProgress) => this.escModule.flashAm32(this.files.escHex, reportProgress)
                    });
                }

                if (this.tasks.configEsc.chk.checked && this.tasks.reverseEsc.chk.checked) {
                    const revMap = [1, 2, 3, 4].map(i => document.getElementById(`motor${i}Rev`).checked);
                    steps.push({
                        name: 'Конфігурація та реверс ESC',
                        isEscStep: true,
                        fn: (reportProgress) => this.escModule.uploadBinConfig(this.files.escBin, reportProgress, revMap)
                    });
                } else if (this.tasks.configEsc.chk.checked) {
                    steps.push({
                        name: 'Конфігурація ESC',
                        isEscStep: true,
                        fn: (reportProgress) => this.escModule.uploadBinConfig(this.files.escBin, reportProgress)
                    });
                } else if (this.tasks.reverseEsc.chk.checked) {
                    const revMap = [1, 2, 3, 4].map(i => document.getElementById(`motor${i}Rev`).checked);
                    steps.push({
                        name: 'Реверс моторів',
                        isEscStep: true,
                        fn: (reportProgress) => this.escModule.setMotorReverse(revMap, reportProgress)
                    });
                }
            }

            if (this.tasks.flashFc.chk.checked) {
                steps.push({
                    name: 'Прошивка FC',
                    isEscStep: false,
                    fn: (reportProgress) => this.fcModule.flashHex(this.files.fcHex, reportProgress)
                });
            }

            if (this.tasks.presetFc.chk.checked) {
                steps.push({
                    name: 'Пресет FC',
                    isEscStep: false,
                    fn: async (reportProgress) => {
                        const forceSave = this.chkForcePreset.checked;
                        const presetSaved = await this.fcModule.applyCliPreset(this.files.fcPreset, forceSave, reportProgress);
                        if (!presetSaved) boardHasErrors = true;
                    }
                });
            }

            if (this.tasks.calibAcc.chk.checked) {
                steps.push({
                    name: 'Калібрування акселерометра',
                    isEscStep: false,
                    fn: (reportProgress) => this.fcModule.calibrateAccelerometer(reportProgress)
                });
            }

            this.lastBoardSnapshot = null;

            // Початок відліку часу безпосередньої прошивки та налаштування борту
            const flashStartTime = performance.now();

            try {
                if (steps.length > 0) {
                    this.progressWrapper.style.display = 'flex';
                    this.updateDualProgress(0, 0);
                    this.setStatus('working', 'ТРИВАЄ ПРОШИВКА ТА НАЛАШТУВАННЯ', 'Підготовка конвеєра операцій...');

                    const totalSteps = steps.length;
                    const stepWeight = 100 / totalSteps;

                    for (let i = 0; i < totalSteps; i++) {
                        if (!this.isRunning) return;
                        const stepBase = i * stepWeight;
                        const currentStep = steps[i];

                        if (!currentStep.isEscStep && this.escModule.fourWay.isPassthroughActive) {
                            await this.escModule.fourWay.endSession();
                        }

                        this.updateDualProgress(Math.round(stepBase), 0);
                        this.statusDesc.textContent = `Етап ${i + 1}/${totalSteps}: ${currentStep.name}...`;

                        await currentStep.fn((stepPct, subLabel) => {
                            const clampedStep = Math.max(0, Math.min(100, Math.round(stepPct)));
                            const totalPct = Math.min(100, Math.round(stepBase + (clampedStep / 100) * stepWeight));
                            this.updateDualProgress(totalPct, clampedStep);
                            if (subLabel) {
                                this.statusDesc.textContent = `Етап ${i + 1}/${totalSteps}: ${subLabel}`;
                            }
                        });

                        this.updateDualProgress(Math.round((i + 1) * stepWeight), 100);
                    }
                    this.updateDualProgress(100, 100);
                }
            } finally {
                if (this.escModule.fourWay.isPassthroughActive) {
                    await this.escModule.fourWay.endSession();
                }
            }

            const flashActiveMs = performance.now() - flashStartTime;
            const flashTimeText = this.formatDuration(flashActiveMs);
            const totalTimeText = this.formatDuration(diagActiveMs + flashActiveMs);

            this.awaitingDisconnect = true;
            this.isProcessingBoard = false;
            this.refreshSensorsBtn.disabled = false;

            if (boardHasErrors) {
                this.incrementErrorCount();
                this.setStatus(
                    'error',
                    'ЗАВЕРШЕНО З ПОМИЛКАМИ ПРЕСЕТУ — ВІДКЛЮЧІТЬ КАБЕЛЬ',
                    `Діагностика: ${diagTimeText} | Прошивка: ${flashTimeText}. Пресет FC не збережено.`
                );
                this.log(
                    `⚠ ЦИКЛ ЗАВЕРШЕНО З ПОМИЛКАМИ | ⏱ Час діагностики: ${diagTimeText} | Час прошивки: ${flashTimeText} (Разом: ${totalTimeText})`,
                    'error'
                );
            } else {
                if (isRepeatBoard) {
                    this.repeatCount++;
                    this.repeatCountValue.textContent = this.repeatCount;
                } else {
                    this.flashedUids.add(passport.uid);
                    this.flashedCount++;
                    this.counterValue.textContent = this.flashedCount;
                }
                this.setStatus(
                    'done',
                    'ГОТОВО! ВІДКЛЮЧІТЬ КАБЕЛЬ',
                    `Діагностика: ${diagTimeText} | Прошивка: ${flashTimeText} (Разом: ${totalTimeText})`
                );
                this.log(
                    `✔ УСІ ОПЕРАЦІЇ УСПІШНО ЗАВЕРШЕНО! | ⏱ Час діагностики: ${diagTimeText} | Час прошивки: ${flashTimeText} (Разом: ${totalTimeText})`,
                    'success'
                );
            }

        } catch (err) {
            await this.escModule.fourWay.endSession().catch(() => {});
            this.awaitingDisconnect = true;
            this.isProcessingBoard = false;
            this.refreshSensorsBtn.disabled = false;
            this.setStatus('error', 'ПОМИЛКА ВИКОНАННЯ — ВІДКЛЮЧІТЬ КАБЕЛЬ', err.message);
            this.log(`✖ ПОМИЛКА: ${err.message}`, 'error');
        }
    }

    incrementErrorCount() {
        this.errorCount++;
        this.errorCountValue.textContent = this.errorCount;
    }

    async handlePhysicalConnect(port) {
        if (this.isProcessingBoard || this.awaitingDisconnect) return;

        this.currentPort = port;
        this.lastBoardSnapshot = null;

        if (this.isRunning) {
            await this.processRealBoard(port);
        } else {
            const connectDiagStart = performance.now();
            this.log('Виявлено фізичне підключення USB. Зчитування даних...', 'info');
            try {
                const passport = await this.mspClient.readBoardPassport(port);
                this.updateBoardInfo(passport);
                const vbatHtml = passport.vbat >= 6.0
                    ? `${passport.vbat.toFixed(1)}V`
                    : `<span class="log-error">${passport.vbat.toFixed(1)}V</span>`;
                this.log(`✔ Прочитано борт: ${passport.target} | ${passport.firmware} | UID: ${passport.uid} | VBAT: ${vbatHtml}`, 'success');

                const sensorReport = await this.mspClient.checkSensors(port, { checkImu: true, checkBaro: true, checkOsd: true });
                this.updateSensorsDisplay(sensorReport);
                const diagDurationMs = performance.now() - connectDiagStart;

                if (sensorReport.ok) {
                    this.log(
                        `✔ Датчики OK (${(diagDurationMs / 1000).toFixed(1)} с) | Гіроскоп: ${sensorReport.gyroText} | Акселерометр: ${sensorReport.accText} | Барометр: ${sensorReport.baroText} | OSD: ${sensorReport.osdText}`,
                        'success'
                    );
                } else {
                    sensorReport.errors.forEach(errText => this.log(`✖ [Датчики] ${errText}`, 'error'));
                }

                this.lastBoardSnapshot = {
                    port,
                    passport,
                    sensorReport,
                    diagDurationMs,
                    timestamp: Date.now()
                };
            } catch (err) {
                this.log(`Не вдалося автоматично зчитати MSP: ${err.message}`, 'warn');
            }
        }
    }

    handlePhysicalDisconnect(port) {
        if (this.isProcessingBoard) return;

        this.currentPort = null;
        this.awaitingDisconnect = false;
        this.lastBoardSnapshot = null;
        this.resetBoardInfo();
        this.clearLog();

        if (this.isRunning) {
            this.progressWrapper.style.display = 'none';
            this.confirmActions.style.display = 'none';
            this.setStatus('waiting', 'ОЧІКУВАННЯ НАСТУПНОЇ ПЛАТИ...', 'Підключіть наступний польотний контролер по USB');
            this.log('Борт відключено. Готовий до прийому наступної плати...', 'info');
        } else {
            this.log('Борт фізично відключено від USB.', 'warn');
        }
    }

    updateVbatDisplay(vbat) {
        if (typeof vbat === 'number') {
            this.infoVbat.textContent = `${vbat.toFixed(1)} V`;
            this.infoVbat.className = vbat >= 6.0 ? 'info-value vbat-ok' : 'info-value vbat-low';
        } else {
            this.infoVbat.textContent = '—';
            this.infoVbat.className = 'info-value';
        }
    }

    updateSensorsDisplay(report) {
        if (!report) {
            this.infoGyro.textContent = '—';
            this.infoGyro.className = 'info-value mono';
            this.infoAcc.textContent = '—';
            this.infoAcc.className = 'info-value mono';
            this.infoBaro.textContent = '—';
            this.infoBaro.className = 'info-value mono';
            this.infoOsd.textContent = '—';
            this.infoOsd.className = 'info-value mono';
            return;
        }
        this.infoGyro.textContent = report.gyroText;
        this.infoGyro.className = report.gyroOk ? 'info-value mono sensor-ok' : 'info-value mono sensor-bad';

        this.infoAcc.textContent = report.accText;
        this.infoAcc.className = report.accOk ? 'info-value mono sensor-ok' : 'info-value mono sensor-bad';

        this.infoBaro.textContent = report.baroText;
        this.infoBaro.className = report.baroOk ? 'info-value mono sensor-ok' : 'info-value mono sensor-bad';

        this.infoOsd.textContent = report.osdText;
        this.infoOsd.className = report.osdOk ? 'info-value mono sensor-ok' : 'info-value mono sensor-bad';
    }

    updateBoardInfo(data) {
        this.infoTarget.textContent = data.target || '—';
        this.infoFirmware.textContent = data.firmware || '—';
        this.infoUid.textContent = data.uid || '—';
        this.updateVbatDisplay(data.vbat);
    }

    resetBoardInfo() {
        this.updateBoardInfo({ target: '—', firmware: '—', uid: '—', vbat: null });
        this.updateSensorsDisplay(null);
    }

    setStatus(state, title, desc) {
        this.statusBanner.className = `status-banner status-${state}`;
        this.statusTitle.textContent = title;
        this.statusDesc.textContent = desc;
    }

    updateDualProgress(totalPercent, stepPercent) {
        this.progressFill.style.width = `${totalPercent}%`;
        this.progressPercent.textContent = `${totalPercent}%`;
        this.stepProgressFill.style.width = `${stepPercent}%`;
        this.stepProgressPercent.textContent = `${stepPercent}%`;
    }

    setInputsLocked(locked) {
        document.querySelectorAll('.grid-layout input').forEach(el => {
            if (locked) {
                el.dataset.prevDisabled = el.disabled;
                el.disabled = true;
            } else {
                el.disabled = el.dataset.prevDisabled === 'true';
            }
        });
    }

    log(message, type = 'info') {
        const now = new Date().toLocaleTimeString('uk-UA');
        const line = document.createElement('div');
        line.className = 'log-line';
        line.innerHTML = `<span class="log-time">[${now}]</span><span class="log-${type}">${message}</span>`;
        this.consoleOutput.appendChild(line);
        this.consoleOutput.scrollTop = this.consoleOutput.scrollHeight;
    }

    clearLog() {
        this.consoleOutput.innerHTML = '';
    }
}

window.addEventListener('DOMContentLoaded', () => {
    new ProductionApp();
});
````

## File: build-protected.js
````javascript
const fs = require('fs');
const path = require('path');
const esbuild = require('esbuild');
const JavaScriptObfuscator = require('javascript-obfuscator');

const distDir = path.join(__dirname, 'dist-app');

function cleanDir(dir) {
    if (fs.existsSync(dir)) {
        fs.rmSync(dir, { recursive: true, force: true });
    }
    fs.mkdirSync(dir, { recursive: true });
}

function copyFolderSync(from, to) {
    if (!fs.existsSync(from)) return;
    fs.mkdirSync(to, { recursive: true });
    for (const item of fs.readdirSync(from)) {
        const src = path.join(from, item);
        const dst = path.join(to, item);
        if (fs.lstatSync(src).isDirectory()) {
            copyFolderSync(src, dst);
        } else {
            fs.copyFileSync(src, dst);
        }
    }
}

async function build() {
    console.log('1. Очищення робочої директорії dist-app...');
    cleanDir(distDir);

    console.log('2. Збірка та обфускація клієнтського коду (renderer)...');
    const rawRendererJs = path.join(distDir, 'renderer.raw.js');
    await esbuild.build({
        entryPoints: [path.join(__dirname, 'js', 'app.js')],
        bundle: true,
        minify: false,
        format: 'iife',
        target: 'chrome130',
        outfile: rawRendererJs
    });

    const rawRendererCode = fs.readFileSync(rawRendererJs, 'utf8');
    const obfuscatedRenderer = JavaScriptObfuscator.obfuscate(rawRendererCode, {
        compact: true,
        controlFlowFlattening: true,
        controlFlowFlatteningThreshold: 0.75,
        deadCodeInjection: false,
        debugProtection: false,
        disableConsoleOutput: false,
        identifierNamesGenerator: 'hexadecimal',
        renameGlobals: false,
        rotateStringArray: true,
        selfDefending: false,
        shuffleStringArray: true,
        splitStrings: true,
        splitStringsChunkLength: 8,
        stringArray: true,
        stringArrayEncoding: ['rc4'],
        stringArrayThreshold: 0.85,
        unicodeEscapeSequence: false
    }).getObfuscatedCode();

    fs.writeFileSync(path.join(distDir, 'renderer.protected.js'), obfuscatedRenderer, 'utf8');
    fs.unlinkSync(rawRendererJs);

    console.log('3. Збірка головного процесу (main)...');
    await esbuild.build({
        entryPoints: [path.join(__dirname, 'main.js')],
        bundle: true,
        minify: true,
        platform: 'node',
        external: ['electron'],
        outfile: path.join(distDir, 'main-loader.js')
    });

    console.log('4. Копіювання стилів та підготовка index.html...');
    copyFolderSync(path.join(__dirname, 'css'), path.join(distDir, 'css'));

    let html = fs.readFileSync(path.join(__dirname, 'index.html'), 'utf8');
    html = html.replace(/<script[^>]*app\.js[^>]*>\s*<\/script>/gi, '');
    html = html.replace(/<\/body>/i, `<script src="renderer.protected.js"></script>\n</body>`);
    fs.writeFileSync(path.join(distDir, 'index.html'), html, 'utf8');

    console.log('✔ Захищена збірка dist-app готова!');
}

build().catch((err) => {
    console.error('Помилка збірки:', err);
    process.exit(1);
});
````

## File: DOCUMENTATION.md
````markdown
# Технічна документація проєкту: FC & ESC Production Flasher (v1.1)

> **Призначення документа:** Цей файл є вичерпним технічним паспортом кодової бази проєкту (`Версія 1.1`). Він створений спеціально для швидкого онбордингу розробника або AI-асистента у новій сесії без втрати низькорівневих деталей протоколів, апаратних таймінгів, карти пам'яті мікроконтролерів та архітектурних обмежень.

---

## 1. Призначення та загальна архітектура

**FC & ESC Production Flasher** — це односторінковий веб-додаток (SPA) на чистому модульному JavaScript (ES6 Modules) без зовнішніх залежностей та фреймворків, призначений для автоматизованої конвеєрної діагностики, прошивки та налаштування польотних контролерів (**STM32F405**, **STM32H743**) та регуляторів обертів (**AM32 ESC на базі AT32F421**) безпосередньо з браузера (Google Chrome / Microsoft Edge).

### Ключові технології та протоколи
* **WebUSB API (`navigator.usb`):** Використовується для прошивки польотних контролерів STM32 у режимі завантажувача (**DfuSe**, `VID: 0x0483`, `PID: 0xDF11`).
* **Web Serial API (`navigator.serial`):** Використовується для:
  1. Спілкування з прошивкою Betaflight по протоколу **MSPv1** (зчитування паспорта, напруги АКБ, телеметрії датчиків та OSD, калібрування акселерометра).
  2. Роботи з командним рядком **Betaflight CLI** (переведення плати в DFU командою `bl`, завантаження `.txt` конфігів).
  3. Прошивки та налаштування ESC через тунель **4-Way Interface Passthrough** (`MSP_SET_4WAY_IF` = `245`).
* **Архітектурний принцип:** Однопотоковий асинхронний конвеєр (`async/await`) із суворим взаємовиключним блокуванням доступу до COM-порту між фоновим моніторингом напруги (`vbatTimer`), ручним оновленням датчиків (`refreshSensorsManual`) та активними операціями запису/читання.

---

## 2. Структура файлів проєкту

```text
project-root/
├── index.html                  # Головна розмітка інтерфейсу стенда (DOM-елементи, чекбокси, прогрес-бари)
├── DOCUMENTATION.md            # Ця технічна документація (Версія 1.1)
├── css/
│   └── style.css               # Стилі інтерфейсу (темна тема, індикатори станів, сітка карток, консоль)
└── js/
    ├── app.js                  # Головний оркестратор конвеєра (ProductionApp), керування станами та UI
    └── modules/
        ├── hex-parser.js       # Парсер файлів формату Intel HEX (.hex) у неперервні сегменти пам'яті
        ├── stm32-dfu.js        # Низькорівневий драйвер протоколу DfuSe (WebUSB) для STM32F405 та STM32H743
        ├── fc-flasher.js       # Високорівневі операції з FC: прошивка DFU, заливка CLI-пресету, калібрування
        ├── msp-client.js       # Клієнт протоколу MSPv1 (паспорт борту, VBAT, діагностика IMU, Baro, OSD)
        ├── four-way.js         # Бінарний драйвер 4-Way Passthrough поверх Web Serial (CRC16-XMODEM)
        └── esc-am32.js         # Робота з ESC: опитування моторів, запис прошивки (.hex), .bin та реверсу
```

---

## 3. Контракт DOM-елементів (`index.html` ↔ `js/app.js`)

При редагуванні розмітки або логіки необхідно суворо зберігати відповідність наступних `id`:

| Група | ID елемента | Тип / Призначення |
| :--- | :--- | :--- |
| **Лічильники** | `counterValue`, `repeatCountValue`, `errorCountValue`, `resetCounterBtn` | Лічильники успішних, повторних, помилкових бортів та кнопка скидання |
| **Керування доступом** | `grantDfuBtn`, `grantMspBtn`, `downloadAllowRegBtn`, `downloadRemoveRegBtn` | Ручний вибір USB/COM порту та генерація `.reg`-файлів політик Chrome/Edge (`fc_auto_allow.reg` / `fc_auto_remove.reg`) |
| **Керування циклом та датчиками** | `refreshSensorsBtn`, `startCycleBtn`, `stopCycleBtn` | Жовта кнопка повторного опитування датчиків (`↻ Оновити датчики`), кнопки старту (`▶ Запустити`) та зупинки (`⏹ Зупинити`) |
| **Статусний банер** | `statusBanner`, `statusTitle`, `statusDesc` | Головний індикатор стану (класи: `status-idle`, `status-waiting`, `status-working`, `status-done`, `status-error`) |
| **Діалог дубліката** | `confirmActions`, `confirmYesBtn`, `confirmNoBtn` | Кнопки підтвердження повторної прошивки при збігу UID |
| **Прогрес-бари** | `progressWrapper`, `stepProgressFill`, `stepProgressPercent`, `progressFill`, `progressPercent` | Подвійний прогрес-бар: поточна операція (`step*`) та загальний цикл |
| **Паспорт борту** | `infoTarget`, `infoFirmware`, `infoUid`, `infoVbat` | Таргет плати, прошивка/дата, 96-бітний UID, напруга АКБ (`vbat-ok` / `vbat-low`) |
| **Панель датчиків** | `infoGyro`, `infoAcc`, `infoBaro`, `infoOsd` | Показники датчиків та OSD у реальному часі (`sensor-ok` зелений / `sensor-bad` червоний) |
| **Задачі FC (Блок 1)** | `chkCheckSensors`, `chkFlashFc`, `chkPresetFc`, `chkForcePreset`, `chkCalibAcc` | Чекбокси (усі **вимкнені** за замовчуванням у HTML) |
| **Файли FC** | `fileFcHex`, `labelFcHex`, `fileFcPreset`, `labelFcPreset` | Input-поля вибору `.hex` та `.txt` файлів FC |
| **Задачі ESC (Блок 2)** | `chkFlashEsc`, `chkConfigEsc`, `chkReverseEsc` | Чекбокси операцій з регуляторами ESC |
| **Файли та мотори ESC** | `fileEscHex`, `labelEscHex`, `fileEscBin`, `labelEscBin`, `motor1Rev`..`motor4Rev` | Input-поля `.hex` / `.bin` та перемикачі реверсу M1–M4 |
| **Консоль** | `consoleOutput`, `clearLogBtn` | Вікно журналу з кольоровим форматуванням (`log-info`, `log-success`, `log-warn`, `log-error`) |

---

## 4. Детальний опис кожного файлу та його методів

### 4.1. `index.html` та `css/style.css`
Відповідають за візуальне представлення стенда та містять ключові DOM-ідентифікатори, до яких прив'язаний `js/app.js`:
* **Верхня панель (`header`):** Лічильники сесії (`#counterValue`, `#repeatCountValue`, `#errorCountValue`), кнопка скидання (`#resetCounterBtn`), кнопки ручного надання прав (`#grantDfuBtn`, `#grantMspBtn`), генератори політик реєстру (`#downloadAllowRegBtn`, `#downloadRemoveRegBtn`), велика жовта кнопка повторного зчитування датчиків (`#refreshSensorsBtn` із класом `.btn-warning.btn-lg`), а також кнопки запуску/зупинки конвеєра (`#startCycleBtn`, `#stopCycleBtn`).
* **Статусний банер (`#statusBanner`):** Має 5 візуальних станів через CSS-класи: `status-idle` (сірий), `status-waiting` (синій, пульсуючий `@keyframes pulse 1.5s`), `status-working` (жовтий, пульсуючий `@keyframes pulse 0.8s`), `status-done` (зелений), `status-error` (червоний). Містить блок підтвердження (`#confirmActions`) та подвійний прогрес-бар (`#stepProgressFill` — синя смужка поточної операції, `#progressFill` — жовта смужка загального прогресу). Усі чекбокси операцій у DOM за замовчуванням **вимкнені** (без атрибута `checked`).
* **Панель борту (`#boardInfoBar`):**
  * Верхній рядок (`.board-info-bar`, 4 колонки): `#infoTarget`, `#infoFirmware`, `#infoUid`, `#infoVbat`.
  * Нижній рядок (`.board-sensors-bar`, 4 колонки): `#infoGyro`, `#infoAcc`, `#infoBaro`, `#infoOsd`. Значення підсвічуються класами `.vbat-ok` / `.sensor-ok` (`#3fb950 !important`) або `.vbat-low` / `.sensor-bad` (`#f85149 !important`).
* **Картки налаштувань (`.grid-layout`):**
  * Картка 1 (`#cardFc` — Польотний контролер (FC)) та Картка 2 (`#cardEsc` — Регулятори обертів (ESC)). Блоки контролів `.task-controls` автоматично отримують клас `.disabled`, коли відповідний чекбокс знятий.

### 4.2. `js/app.js` — Клас `ProductionApp`
Головний контролер програми. Ініціалізується по події `DOMContentLoaded` та створює екземпляри `FcFlasher`, `EscAm32` і `MspClient`.
* **Властивості стану та інваріанти конкурентності:**
  * `isRunning` (`boolean`): чи запущено режим конвеєра.
  * `isProcessingBoard` (`boolean`): критичний м'ютекс. Поки `true`, ігноруються повторні події `connect`/`disconnect` (які виникають при перезавантаженні плати після DFU або CLI `save`), блокується кнопка `#refreshSensorsBtn` та призупиняється фоновий моніторинг `vbatTimer`.
  * `awaitingDisconnect` (`boolean`): прапорець завершення роботи з поточним бортом (успішної або з помилкою); блокує повторний запуск циклу до фізичного виймання кабелю.
  * `isPollingVbat` (`boolean`): прапорець активного запиту напруги у фоновому таймері.
  * `flashedUids` (`Set<string>`): зберігає унікальні ідентифікатори процесорів (UID), успішно прошитих за поточну сесію.
* **Основні методи:**
  * `initElements()` та `bindEvents()` — кешують DOM-вузли, синхронізують стан інпутів із чекбоксами, підписуються на події `navigator.serial` (`connect` / `disconnect`), а при старті сторінки перевіряють `navigator.serial.getPorts()`, щоб одразу підхопити вже підключений борт.
  * `refreshSensorsManual()` — обробник кнопки `#refreshSensorsBtn`. Перевіряє, чи вільний порт (`!isProcessingBoard`), за потреби отримує порт із `navigator.serial.getPorts()`, блокує кнопку та встановлює `isProcessingBoard = true`, чекає `waitUntilVbatPollIdle()`, викликає `mspClient.checkSensors()` і оновлює панель датчиків та лог без відключення USB-кабелю.
  * `downloadAutoAccessReg(enable)` — генерує та ініціює завантаження `.reg`-файлу (`fc_auto_allow.reg` або `fc_auto_remove.reg`) для Chrome та Edge під поточний `window.location.origin` (включно з автоматичною підстановкою пари `localhost` / `127.0.0.1`).
  * `startVbatMonitor()` / `stopVbatMonitor()` / `waitUntilVbatPollIdle()` — керують фоновим інтервалом (кожні `1500 мс`), який оновлює напругу АКБ через `mspClient.readBatteryVoltage()`, коли порт вільний. Метод `waitUntilVbatPollIdle()` гарантує відсутність гонки потоків перед стартом `processRealBoard()` або `refreshSensorsManual()`.
  * `validateConfig()` — перевіряє перед стартом, чи обрана хоча б одна реальна операція дії (`flashFc`, `presetFc`, `calibAcc`, `flashEsc`, `configEsc`, `reverseEsc` — чекбокс `checkSensors` сам по собі не вважається операцією прошивки) та чи завантажені необхідні файли для обраних чекбоксів.
  * `processRealBoard(port)` — головний конвеєр обробки підключеної плати.
  * `pollMotorsWithRetry(onStepProgress)` — виконує до 5 спроб опитування всіх 4 моторів ESC з паузою `2000 мс` між невдалими спробами.
  * `handlePhysicalConnect(port)` / `handlePhysicalDisconnect(port)` — обробники подій Web Serial API при підключенні/відключенні USB-кабелю. У режимі очікування (`!isRunning`) `handlePhysicalConnect` автоматично зчитує паспорт, тестує датчики й OSD та запускає монітор VBAT.

### 4.3. `js/modules/hex-parser.js` — Клас `HexParser`
* `static parse(hexText)` — розбирає текстовий вміст Intel HEX файлу. Підтримує типи записів `0x00` (Data), `0x01` (EOF), `0x02` (Extended Segment Address, `upperAddress << 4`) та `0x04` (Extended Linear Address, `upperAddress << 16`), перевіряє контрольну суму кожного рядка (`((~checksum + 1) & 0xFF) === fileChecksum`), сортує блоки за адресою та склеює сусідні байти (`chunk.address === expectedNextAddr`) у неперервні сегменти `{ address, data: Uint8Array }`.

### 4.4. `js/modules/stm32-dfu.js` — Клас `Stm32Dfu`
Низькорівнева реалізація протоколу **STMicroelectronics DfuSe** поверх WebUSB.
* **Карти пам'яті в конструкторі:**
  * `this.f405Sectors`: 12 секторів STM32F405 (4×16 КБ `0x08000000`..`0x0800C000`, 1×64 КБ `0x08010000`, 7×128 КБ `0x08020000`..`0x080E0000`).
  * `this.h743Sectors`: 16 секторів STM32H743 по 128 КБ (`0x08000000`..`0x081E0000`, 2 МБ).
* `findDfuDevice()` — шукає серед дозволених WebUSB-пристроїв контролер із `vendorId === 0x0483` та `productId === 0xDF11`.
* `parseDfuInterfaceLayout(interfaceName)` — регулярним виразом `/^(\d+)\*(\d+)([KMB]?)/i` парсить рядок опису пам'яті з USB-дескриптора (напр., `@Internal Flash /0x08000000/16*128Kg`) у масив секторів `{ start, size }`.
* `detectSectorMap(device, segments)` — автоматично визначає карту секторів контролера:
  1. Спершу намагається прочитати дескриптор інтерфейсу `device.configuration.interfaces[0].alternates[0].interfaceName`.
  2. Якщо адреса прошивки виходить за межі 1 МБ (`> 0x08100000`) — застосовує карту **STM32H743** (16 секторів по 128 КБ).
  3. Інакше виконує пробне стирання адреси `0x08004000`: якщо команда проходить — це **STM32F405**; якщо бутлоадер відхиляє адресу — очищає `dfuERROR` і застосовує карту **STM32H743**.
* `sendSpecialCommand(device, cmdByte, address)` — надсилає службові команди DfuSe (`blockNum = 0`): `0x41` (Erase Sector) або `0x21` (Set Address Pointer).
* `flashSegments(device, segments, onProgress)` — стирає **лише ті сектори Flash**, які перетинаються з сегментами `.hex` файлу, записує дані універсальними блоками по **`1024` байти** (`transferSize = 1024`, сумісно з F405 і H743) і виконує вихід із DFU (Manifestation) за адресою `0x08000000` через порожній `dnload(device, 0, new Uint8Array(0))`.

### 4.5. `js/modules/fc-flasher.js` — Клас `FcFlasher`
Високорівневе керування польотним контролером.
* `waitForSerialPort(timeoutMs)` / `waitForDfuDevice(timeoutMs)` — опитують `navigator.serial.getPorts()` або `dfu.findDfuDevice()` кожні `250 мс` до повернення порту або появи DFU-пристрою.
* `rebootToDfu()` — відкриває COM-порт (`115200`), надсилає `#\r\n` (пауза `200 мс`), потім `bl\r\n` (пауза `150 мс`), закриває порт і чекає появи пристрою через `waitForDfuDevice(8000)`.
* `flashHex(file, onProgress)` — парсить `.hex`, переводить плату в DFU, викликає `dfu.flashSegments()` і чекає повернення COM-порту (`waitForSerialPort(15000)` + `1500 мс` стабілізації).
* `applyCliPreset(file, forceSave = false, onProgress)` — відкриває COM-порт, входить у CLI (`#`), построково відправляє команди пресету з затримкою `12 мс` (ігноруючи вшиті у файл команди `save` та `exit`), паралельно зчитуючи потік відповідей через фоновий читач `drainPromise`:
  * Якщо помилок `###ERROR` немає — надсилає `save\r\n`.
  * Якщо виявлено рядки з `###ERROR` і `forceSave === true` — надсилає **`save\r\n` двічі** з інтервалом `250 мс` (особливість Betaflight CLI: перший `save` виводить попередження про помилки, другий примусово зберігає конфігурацію в EEPROM).
  * Якщо `forceSave === false` — надсилає `exit\r\n` (вихід без збереження) і повертає `false`.
* `calibrateAccelerometer(onProgress)` — надсилає пакет MSPv1 `MSP_ACC_CALIBRATION` (`[36, 77, 60, 0, 205, 205]`, `cmd = 205`) і витримує 2.5 секунди (25 кроків по `100 мс`) з плавним оновленням прогрес-бара.

### 4.6. `js/modules/msp-client.js` — Клас `MspClient`
Реалізація бінарного протоколу **MSPv1** (`$M<` запит `[36, 77, 60, len, cmd, ...payload, crc]`, `$M>` відповідь `[36, 77, 62, len, cmd, ...data, crc]`).
* `startReadLoop(port)` / `stopReadLoop()` / `sendSingleRequest(writer, cmd, timeoutMs)` — керують потоковим читанням із `port.readable` у буфер `this.rxBuffer` та очікуванням кадру відповіді з відповідним `cmd`.
* `readBoardPassport(port)` — послідовно запитує:
  * `MSP_FC_VARIANT` (`2`) — тип прошивки (напр. `BTFL`).
  * `MSP_FC_VERSION` (`3`) — версія (напр. `4.5.1`).
  * `MSP_BUILD_INFO` (`5`) — перші 11 байт ASCII, дата збірки.
  * `MSP_BOARD_INFO` (`4`) — 4 байти ідентифікатора або повна назва таргету плати (`bytes[9..9+bytes[8]]`).
  * `MSP_UID` (`160`) — 96-бітний унікальний серійний номер MCU у форматі `XXXXXXXX-XXXXXXXX-XXXXXXXX`.
  * `MSP_BATTERY_STATE` (`130`) — напруга АКБ (`uint16 LE` за зміщенням `9..10` у сотих вольта, або fallback `byte[1] / 10`).
* `readBatteryVoltage(port)` — швидке одиночне опитування команди `130` для фонового таймера (повертає `null`, якщо порт зайнятий).
* `checkSensors(port, { checkImu = true, checkBaro = true, checkOsd = true })` — комплексна апаратна та фізична перевірка датчиків і OSD (виконується при кожному підключенні плати та по кнопці `↻ Оновити датчики`):
  1. Запитує `MSP_STATUS` (`101`): читає бітову маску `activeSensors` (`uint16 LE` за зміщенням **4..5**: `bit 0` = ACC, `bit 1` = BARO, `bit 2` = MAG, `bit 5` = GYRO).
  2. Запитує `MSP_RAW_IMU` (`102`) 3 рази з інтервалом `60 мс`:
     * **Гіроскоп:** перевіряє, щоб `max(|gx|, |gy|, |gz|) <= 35` од. (стан спокою).
     * **Акселерометр:** обчислює модуль вектора `mag = sqrt(ax² + ay² + az²)`, автоматично визначає масштаб `1G` (`mag < 750` ➔ `512`; `mag > 1500` ➔ `2048`; інакше `1024` для високоточних IMU на кшталт ICM42688-P) і перевіряє, щоб `gForce = mag / scale1G` перебував у межах **`0.85 G .. 1.15 G`**.
  3. Запитує `MSP_ALTITUDE` (`109`) 3 рази з інтервалом `60 мс`:
     * **Барометр:** перевіряє, щоб базова висота (`Int32 LE / 100`) була в межах `±15.0 м`, а розкид між замірами не перевищував `1.5 м`.
  4. Запитує `MSP_OSD_CONFIG` (`84`) та за потреби `MSP_SERIAL_CONFIG` (`54`) для універсальної перевірки аналогового та цифрового OSD:
     * Читає `osdFlags = osdBytes[0]`: `bit 0` (`0x01`) = `OSD_FEATURE`, `bit 2` (`0x04`) = апаратний чип `MAX7456`, `bit 4` (`0x10`) = `OSD_DEVICE_MSP`.
     * Якщо активний `bit 2` ➔ повертає **`AT7456 OK`**.
     * Якщо активний `bit 0` і є `bit 4` або у `MSP_SERIAL_CONFIG` (`54`) на одному з UART увімкнено `MSP DisplayPort` (`bit 17 = 0x20000`) ➔ повертає **`MSP DisplayPort OK`**.
     * Якщо активний `bit 0` без окремого прапорця ➔ повертає **`OSD активне`**.
     * Інакше ➔ фіксує помилку **`Не виявлено`**.

### 4.7. `js/modules/four-way.js` (`FourWayInterface`) та `js/modules/esc-am32.js` (`EscAm32`)
* **Протокол 4-Way (`four-way.js`):**
  * Формат кадру запиту: `[0x2F ('/'), cmd, addrHi, addrLo, lenByte, ...payload, crcHi, crcLo]`, контрольна сума — **CRC16-XMODEM** (`0x1021`, `calcCrc16`). Відповідь: `[0x2E ('.'), cmd, addrHi, addrLo, lenByte, ...data, ack, crcHi, crcLo]`, де `ack === 0x00` означає успіх.
  * **Особливість ініціалізації Bootloader ESC (`enterPassthrough`):** Після відправки `MSP_SET_4WAY_IF` (`245`) польотний контролер припиняє генерацію DShot. Завантажувач ESC на AT32F421 виходить із робочого циклу в режим прослуховування команд через ~1.5 с, тому в `enterPassthrough()` закладено обов'язкову затримку **`1800 мс`** та пробуджуючий пакет `cmd_InterfaceTestAlive` (`0x30`) — це гарантує відповідь першого мотора `M1` (`channel = 0`) з першої спроби.
  * Низькорівневі методи: `initDevice(channel)` (`0x37`), `readFlash(address, length)` (`0x3A`), `erasePage(pageNumber)` (`0x38`), `writeFlash(address, dataBytes)` (`0x3B`), `exitPassthrough()` (`0x34`).
* **Особливість запису пам'яті та EEPROM ESC (`esc-am32.js`):**
  * Завантажувач AM32 не вимагає ручної команди `cmd_DevicePageErase` (`0x38`) — він автоматично стирає 1 КБ сторінку при отриманні команди запису (`0x3B`) на її початкову адресу (`offset % 1024 === 0`). Тому `writeEepromSafe()` та `flashAm32()` обертають `erasePage()` у `try/catch`.
  * Запис прошивки (`flashAm32`) виконується з офсету `0x1000` (перші 4 КБ — область бутлоадера, не зачіпається) блоками по **`128` байт** (`writeChunkSize = 128`).
  * Адреса EEPROM автоматично визначається методом `detectEepromAddress()` між **`0x7C00`** (сторінка 31, 32 КБ чипи AT32F421K6) та **`0xF800`** (сторінка 62, 64 КБ чипи AT32F421K8).
  * Завантаження конфігурації (`uploadBinConfig`) перевіряє розмір `.bin` (`32..1024` байт) і записує його в EEPROM.
  * Напрямок обертання мотора (`setMotorReverse`) зчитує повний блок EEPROM (`184` байти), модифікує лише байт за індексом **`17`** (`updatedEeprom[17] = reverseArray[ch] ? 1 : 0`, де `0` = Норма, `1` = Реверс) і записує блок назад.

---

## 5. Покрокова схема життєвого циклу конвеєра

1. **Режим очікування (`isRunning === false`):**
   * При підключенні USB (`connect`) викликається `handlePhysicalConnect(port)`.
   * Зчитується паспорт плати (`readBoardPassport`), тестуються датчики та OSD (`checkSensors`), дані виводяться в панель борту та лог, після чого запускається фоновий моніторинг напруги (`startVbatMonitor`).
   * За потреби оператор може натиснути кнопку **«↻ Оновити датчики»** (`refreshSensorsManual`), щоб повторно опитати датчики без виймання кабелю.
2. **Запуск конвеєра (`startPipeline`):**
   * Перевіряється конфігурація (`validateConfig`), блокуються всі елементи керування в картках (`setInputsLocked(true)`), банер переводиться у стан `waiting`.
   * Якщо плата вже підключена на момент натискання кнопки — одразу запускається `processRealBoard(port)`.
3. **Обробка борту (`processRealBoard(port)`):**
   * **Крок 0 (Блокування):** `isProcessingBoard = true`, `refreshSensorsBtn.disabled = true`, очікування завершення поточного тіку VBAT (`waitUntilVbatPollIdle`).
   * **Крок 1 (Паспорт, датчики та OSD):** Зчитування паспорта та обов'язкове опитування датчиків і OSD із виведенням у панель. Якщо є відхилення і активний чекбокс `chkCheckSensors` — інкремент `errorCount` і негайна зупинка циклу до прошивки.
   * **Крок 2 (Контроль дублікатів UID):** Якщо `flashedUids.has(uid)` — запит оператору у банері (`askRepeatConfirmation`). При відмові цикл завершується без зміни лічильників.
   * **Крок 3 (Перевірка живлення та ESC):** Якщо обрана будь-яка операція з ESC (`flashEsc`, `configEsc`, `reverseEsc`), перевіряється `vbat >= 6.0V` (інакше очікування підключення LiPo у циклі `waitForBatteryVoltage`) та виконується первинне опитування `pollMotorsWithRetry()`.
   * **Крок 4 (Виконання черги завдань):** Формується масив кроків `steps` у суворому порядку:
     1. `Прошивка FC` (DFU)
     2. `Пресет FC` (CLI)
     3. `Калібрування акселерометра` (MSP)
     4. `Повторне опитування ESC` (виконується автоматично, якщо перед ESC були операції з FC, оскільки перезавантаження FC скидає таймери моторів)
     5. `Прошивка ESC` (4-Way `.hex`)
     6. `Конфігурація ESC` (4-Way `.bin`)
     7. `Реверс моторів` (4-Way EEPROM byte 17)
   * **Крок 5 (Фіксація результату):** Встановлюється `awaitingDisconnect = true`, `isProcessingBoard = false`, `refreshSensorsBtn.disabled = false`, оновлюється відповідний лічильник (`Успішно`, `Повторно` або `Помилки`), банер переходить у `done` або `error`.
4. **Відключення кабелю (`handlePhysicalDisconnect`):**
   * Зупиняється `vbatTimer`, очищається панель інформації про борт та консоль логів, скидаються прогрес-бари, і банер повертається в режим `waiting` («ОЧІКУВАННЯ НАСТУПНОЇ ПЛАТИ...»).

---

## 6. Інструкція розгортання та налаштування робочого місця (Windows)

### 6.1. Запуск локального веб-сервера
WebUSB та Web Serial API працюють лише у безпечному контексті (`http://localhost` або `https://`). Відкривати `index.html` напряму через `file://` не можна (ES6-модулі будуть заблоковані CORS).
* Запускайте проєкт через будь-який локальний HTTP-сервер (наприклад, **VS Code Live Server**, `python -m http.server 8080`, або Node.js `npx serve`).

### 6.2. Налаштування USB-драйвера для режиму DFU (Zadig)
Щоб WebUSB у Windows бачив пристрій `STM32 BOOTLOADER`:
1. Переведіть польотний контролер у режим DFU (затиснувши кнопку `BOOT` при підключенні USB або через команду CLI `bl`).
2. Запустіть утиліту **Zadig** (`Options -> List All Devices`).
3. Оберіть у списку **`STM32 BOOTLOADER`** (USB ID: `0483:DF11`).
4. У полі цільового драйвера оберіть **`WinUSB`** (не `libusbK` і не `STTub30`) та натисніть **Replace Driver / Install Driver**.
5. *Примітка:* Для робочого режиму MSP (COM-порт `0483:5740`) жодних замін драйвера робити не потрібно — Windows використовує стандартний `usbser.sys`.

### 6.3. Налаштування автоматичного доступу до всіх плат без спливаючих вікон
Оскільки кожен новий екземпляр контролера має унікальний USB Serial Number, браузер за замовчуванням запитує дозвіл для кожної нової плати. Щоб надати постійний дозвіл на весь клас пристроїв STM32:
1. Відкрийте додаток у браузері та натисніть кнопку **«➕ Авто-доступ (.reg)»** у верхній панелі.
2. Запустіть завантажений файл **`fc_auto_allow.reg`** подвійним кліком і підтвердіть додавання записів у реєстр Windows (потрібні права адміністратора).
3. Повністю закрийте браузер (усі вікна та фонові процеси в Диспетчері завдань) і відкрийте його знову.
4. Перевірити активність політик можна на сторінці `chrome://policy` (або `edge://policy`): мають відображатися активні правила `SerialAllowUsbDevicesForUrls` (`VID: 1155, PID: 22336`) та `WebUsbAllowDevicesForUrls` (`VID: 1155, PID: 57105`).
5. Для видалення цих правил із системи скористайтеся кнопкою **«➖ Прибрати (.reg)»** (`fc_auto_remove.reg`).

---

## 7. Рекомендації для подальшого розвитку проєкту (для майбутніх сесій)

При додаванні нових функцій у майбутніх сесіях необхідно дотримуватися таких правил архітектури:
1. **Не звертатися до `navigator.serial` паралельно з `isProcessingBoard === true`:** Усі нові діагностичні перевірки по MSP (наприклад, приймача `MSP_RC` (`105`), GPS або Flash/Blackbox `MSP_DATAFLASH_SUMMARY` (`70`)) мають викликатися всередині послідовності `processRealBoard()` до входу в DFU або 4-Way Passthrough.
2. **Підтримка нових МК у `stm32-dfu.js`:** Якщо планується додавання інших контролерів (наприклад, STM32F722 або AT32F435), достатньо додати їхню карту секторів у конструктор `Stm32Dfu` та перевірку в `detectSectorMap()`.
3. **Додавання нових налаштувань ESC:** Структура AM32 EEPROM зчитується повністю (`184` байти) у `setMotorReverse()`. Щоб змінити інший параметр регулятора (наприклад, `startup_power`, `motor_poles`, `sinusoidal_startup`), достатньо модифікувати відповідний байт у масиві `updatedEeprom` перед викликом `writeEepromSafe()`.
4. **Експорт виробничих звітів:** Усі дані по прошитих бортах (`passport.target`, `passport.firmware`, `passport.uid`, показники датчиків і OSD, статус виконання) сконцентровані в кінці методу `processRealBoard()` у `js/app.js`, що дозволяє легко додати запис у CSV/JSON лог-файл або відправку на сервер обліку виробництва.
````

## File: index.html
````html
<!DOCTYPE html>
<html lang="uk">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>FC & ESC — Конвеєрний прошивальник</title>
    <link rel="stylesheet" href="css/style.css">
</head>
<body>
    <div class="container">
        <!-- Верхня панель -->
        <header class="header">
            <div style="display: flex; flex-direction: column; align-items: stretch; gap: 10px; width: 100%;">
                <div class="stats-box" style="justify-content: space-between; flex-wrap: wrap;">
                    <div style="display: flex; align-items: center; gap: 16px; flex-wrap: wrap;">
                        <div class="stat-item">
                            <span class="stat-label">Успішно:</span>
                            <span class="stat-value stat-success" id="counterValue">0</span>
                        </div>
                        <div class="stat-item">
                            <span class="stat-label">Повторно:</span>
                            <span class="stat-value stat-repeat" id="repeatCountValue">0</span>
                        </div>
                        <div class="stat-item">
                            <span class="stat-label">Помилки:</span>
                            <span class="stat-value stat-error" id="errorCountValue">0</span>
                        </div>
                        <button class="btn btn-secondary btn-sm" id="resetCounterBtn">Скинути</button>
                    </div>
                    <div style="display: flex; align-items: center; gap: 8px; flex-wrap: wrap;">
                        <button class="btn btn-secondary btn-sm" id="grantDfuBtn" title="Надати браузеру доступ до STM32 BOOTLOADER">🔑 Доступ до DFU</button>
                        <button class="btn btn-secondary btn-sm" id="grantMspBtn" title="Надати браузеру доступ до COM-порту польотника">🔌 Доступ до MSP</button>
                        <button class="btn btn-secondary btn-sm" id="downloadAllowRegBtn" title="Завантажити .reg файл для автоматичного доступу до всіх бортів у Chrome/Edge">➕ Авто-доступ (.reg)</button>
                        <button class="btn btn-secondary btn-sm" id="downloadRemoveRegBtn" title="Завантажити .reg файл для видалення політики авто-доступу">➖ Прибрати (.reg)</button>
                        <div style="width: 1px; height: 28px; background: var(--border-color); margin: 0 2px;"></div>
                        <button class="btn btn-warning btn-lg" id="refreshSensorsBtn" title="Повторно зчитати дані з усіх датчиків">↻ Оновити датчики</button>
                        <button class="btn btn-primary btn-lg" id="startCycleBtn">▶ Запустити</button>
                        <button class="btn btn-danger btn-lg" id="stopCycleBtn" style="display: none;">⏹ Зупинити</button>
                    </div>
                </div>
                <div style="display: flex; align-items: center; justify-content: space-between; gap: 12px; flex-wrap: wrap;">
                    <span class="warning-note">⚠️ Для роботи з ESC необхідно підключити LiPo акумулятор (пропелери мають бути зняті!).</span>
                </div>
            </div>
        </header>

        <!-- Великий статусний банер для роботи на стенді -->
        <section class="status-banner status-idle" id="statusBanner">
            <div class="status-indicator"></div>
            <div class="status-text-block">
                <h2 id="statusTitle">ОЧІКУВАННЯ ЗАПУСКУ</h2>
                <p id="statusDesc">Оберіть потрібні операції, завантажте файли та натисніть «Запустити»</p>
            </div>
            <!-- Кнопки підтвердження повторної прошивки дубліката UID -->
            <div class="confirm-actions" id="confirmActions" style="display: none;">
                <button class="btn btn-primary" id="confirmYesBtn">✔ Так, прошити повторно</button>
                <button class="btn btn-danger" id="confirmNoBtn">✖ Ні, пропустити</button>
            </div>
            <!-- Подвійний прогрес-бар (поточна операція + загальний прогрес) -->
            <div class="progress-wrapper" id="progressWrapper" style="display: none;">
                <div class="progress-row">
                    <span class="progress-label">Операція:</span>
                    <div class="progress-bar">
                        <div class="progress-fill progress-fill-step" id="stepProgressFill" style="width: 0%;"></div>
                    </div>
                    <span class="progress-percent" id="stepProgressPercent">0%</span>
                </div>
                <div class="progress-row">
                    <span class="progress-label">Загальний:</span>
                    <div class="progress-bar">
                        <div class="progress-fill" id="progressFill" style="width: 0%;"></div>
                    </div>
                    <span class="progress-percent" id="progressPercent">0%</span>
                </div>
            </div>
        </section>

        <!-- Панель інформації про підключений борт -->
        <section class="board-info-wrapper" id="boardInfoBar">
            <div class="board-info-bar">
                <div class="info-cell">
                    <span class="info-label">Таргет плати:</span>
                    <span class="info-value" id="infoTarget">—</span>
                </div>
                <div class="info-cell">
                    <span class="info-label">Прошивка / Дата збірки:</span>
                    <span class="info-value" id="infoFirmware">—</span>
                </div>
                <div class="info-cell">
                    <span class="info-label">Серійний номер (UID):</span>
                    <span class="info-value mono" id="infoUid">—</span>
                </div>
                <div class="info-cell">
                    <span class="info-label">Напруга АКБ (VBAT):</span>
                    <span class="info-value" id="infoVbat">—</span>
                </div>
            </div>
            <div class="board-sensors-bar">
                <div class="info-cell">
                    <span class="info-label">Гіроскоп (GYRO):</span>
                    <span class="info-value mono" id="infoGyro">—</span>
                </div>
                <div class="info-cell">
                    <span class="info-label">Акселерометр (ACC):</span>
                    <span class="info-value mono" id="infoAcc">—</span>
                </div>
                <div class="info-cell">
                    <span class="info-label">Барометр (BARO):</span>
                    <span class="info-value mono" id="infoBaro">—</span>
                </div>
                <div class="info-cell">
                    <span class="info-label">OSD інтерфейс:</span>
                    <span class="info-value mono" id="infoOsd">—</span>
                </div>
            </div>
        </section>
        <!-- Сітка блоків налаштувань -->
        <main class="grid-layout">
            <!-- БЛОК 1: Польотний контролер -->
            <section class="card" id="cardFc">
                <div class="card-header">
                    <h3>1. Польотний контролер (FC)</h3>
                    <span class="tag tag-usb">WebUSB / DFU</span>
                </div>
                
                <div class="card-body">
                    <!-- Перевірка датчиків до прошивки -->
                    <div class="task-row">
                        <label class="checkbox-label" style="margin-bottom: 4px;">
                            <input type="checkbox" id="chkCheckSensors">
                            <span class="custom-checkbox"></span>
                            <span class="task-title">Діагностика датчиків</span>
                        </label>
                        <p class="hint-text">Перевірка гіроскопа, акселерометра, барометра та OSD до початку прошивки</p>
                    </div>

                    <hr class="divider">

                    <!-- Операція 1.1: Прошивка FC -->
                    <div class="task-row">
                        <label class="checkbox-label">
                            <input type="checkbox" id="chkFlashFc">
                            <span class="custom-checkbox"></span>
                            <span class="task-title">Прошити контролер (.hex)</span>
                        </label>
                        <div class="task-controls" id="ctrlFlashFc">
                            <input type="file" id="fileFcHex" accept=".hex" class="file-input">
                            <label for="fileFcHex" class="file-label" id="labelFcHex">Обрати .hex файл...</label>
                        </div>
                    </div>

                    <hr class="divider">

                    <!-- Операція 1.2: Пресет конфігурації -->
                    <div class="task-row">
                        <label class="checkbox-label">
                            <input type="checkbox" id="chkPresetFc">
                            <span class="custom-checkbox"></span>
                            <span class="task-title">Завантажити пресет CLI (.txt)</span>
                        </label>
                        <div class="task-controls" id="ctrlPresetFc">
                            <input type="file" id="fileFcPreset" accept=".txt" class="file-input">
                            <label for="fileFcPreset" class="file-label" id="labelFcPreset">Обрати .txt пресет...</label>
                            
                            <label class="checkbox-label" style="margin-top: 10px; margin-bottom: 0;">
                                <input type="checkbox" id="chkForcePreset">
                                <span class="custom-checkbox"></span>
                                <span class="task-title" style="font-size: 13px; color: var(--text-muted);">Застосувати в разі помилки</span>
                            </label>
                        </div>
                    </div>

                    <hr class="divider">

                    <!-- Операція 1.3: Калібрування акселерометра -->
                    <div class="task-row">
                        <label class="checkbox-label">
                            <input type="checkbox" id="chkCalibAcc">
                            <span class="custom-checkbox"></span>
                            <span class="task-title">Калібрування акселерометра</span>
                        </label>
                        <p class="hint-text">Плата повинна лежати нерухомо на горизонтальній поверхні</p>
                    </div>
                </div>
            </section>

            <!-- БЛОК 2: Регулятори обертів (ESC) -->
            <section class="card" id="cardEsc">
                <div class="card-header">
                    <h3>2. Регулятори обертів (ESC)</h3>
                    <span class="tag tag-serial">4-Way Passthrough</span>
                </div>

                <div class="card-body">
                    <!-- Операція 2.1: Прошивка ESC -->
                    <div class="task-row">
                        <label class="checkbox-label">
                            <input type="checkbox" id="chkFlashEsc">
                            <span class="custom-checkbox"></span>
                            <span class="task-title">Прошити регулятори ESC (.hex)</span>
                        </label>
                        <div class="task-controls" id="ctrlFlashEsc">
                            <input type="file" id="fileEscHex" accept=".hex" class="file-input">
                            <label for="fileEscHex" class="file-label" id="labelEscHex">Обрати .hex прошивку ESC...</label>
                        </div>
                    </div>

                    <hr class="divider">

                    <!-- Операція 2.2: Конфігурація моторів (.bin) -->
                    <div class="task-row">
                        <label class="checkbox-label">
                            <input type="checkbox" id="chkConfigEsc">
                            <span class="custom-checkbox"></span>
                            <span class="task-title">Завантажити конфігурацію моторів (.bin)</span>
                        </label>
                        <div class="task-controls" id="ctrlConfigEsc">
                            <input type="file" id="fileEscBin" accept=".bin" class="file-input">
                            <label for="fileEscBin" class="file-label" id="labelEscBin">Обрати .bin файл налаштувань...</label>
                        </div>
                    </div>

                    <hr class="divider">

                    <!-- Операція 2.3: Реверс певних моторів -->
                    <div class="task-row">
                        <label class="checkbox-label">
                            <input type="checkbox" id="chkReverseEsc">
                            <span class="custom-checkbox"></span>
                            <span class="task-title">Встановити реверс на обрані мотори</span>
                        </label>
                        <div class="task-controls" id="ctrlReverseEsc">
                            <div class="motors-grid">
                                <label class="motor-toggle">
                                    <input type="checkbox" id="motor1Rev">
                                    <span class="motor-box">M1<small>Норма</small></span>
                                </label>
                                <label class="motor-toggle">
                                    <input type="checkbox" id="motor2Rev">
                                    <span class="motor-box">M2<small>Норма</small></span>
                                </label>
                                <label class="motor-toggle">
                                    <input type="checkbox" id="motor3Rev">
                                    <span class="motor-box">M3<small>Норма</small></span>
                                </label>
                                <label class="motor-toggle">
                                    <input type="checkbox" id="motor4Rev">
                                    <span class="motor-box">M4<small>Норма</small></span>
                                </label>
                            </div>
                        </div>
                    </div>
                </div>
            </section>
        </main>

        <!-- Консоль логів -->
        <section class="console-section">
            <div class="console-header">
                <span>Журнал операцій</span>
                <button class="btn btn-secondary btn-sm" id="clearLogBtn">Очистити лог</button>
            </div>
            <div class="console-output" id="consoleOutput"></div>
        </section>
    </div>

    <script type="module" src="js/app.js"></script>
</body>
</html>
````

## File: main.js
````javascript
const { app, BrowserWindow, dialog } = require('electron');
const path = require('path');

let mainWindow;

function createWindow() {
    mainWindow = new BrowserWindow({
        width: 1400,
        height: 920,
        minWidth: 1100,
        minHeight: 750,
        title: 'FPV Production Flasher v1.2',
        autoHideMenuBar: true,
        backgroundColor: '#0f172a',
        webPreferences: {
            contextIsolation: true,
            nodeIntegration: false,
            devTools: false
        }
    });

    const ses = mainWindow.webContents.session;

    // 1. Автоматичний вибір COM-порту (Web Serial) без спливаючих вікон
    ses.on('select-serial-port', (event, portList, webContents, callback) => {
        event.preventDefault();
        if (portList && portList.length > 0) {
            const stmPort = portList.find(p =>
                String(p.vendorId).toLowerCase() === '1155' ||
                String(p.vendorId).toLowerCase() === '0x0483' ||
                String(p.vendorId).toLowerCase() === '483'
            );
            callback(stmPort ? stmPort.portId : portList[0].portId);
        } else {
            callback('');
        }
    });

    if (typeof ses.setSerialPortPermissionsHandler === 'function') {
        ses.setSerialPortPermissionsHandler(() => true);
    }

    // 2. Автоматичний вибір STM32 DFU пристрою (WebUSB) без спливаючих вікон
    ses.on('select-usb-device', (event, details, callback) => {
        event.preventDefault();
        if (details.deviceList && details.deviceList.length > 0) {
            const dfuDev = details.deviceList.find(d => d.vendorId === 0x0483 && d.productId === 0xDF11);
            callback(dfuDev ? dfuDev.deviceId : details.deviceList[0].deviceId);
        } else {
            callback('');
        }
    });

    if (typeof ses.setPermissionCheckHandler === 'function') {
        ses.setPermissionCheckHandler(() => true);
    }
    if (typeof ses.setDevicePermissionHandler === 'function') {
        ses.setDevicePermissionHandler(() => true);
    }

    // Заборона відкриття DevTools гарячими клавішами
    mainWindow.webContents.on('before-input-event', (event, input) => {
        if (
            input.key === 'F12' ||
            (input.control && input.shift && (input.key === 'I' || input.key === 'J' || input.key === 'C')) ||
            (input.control && input.key === 'U')
        ) {
            event.preventDefault();
        }
    });

    mainWindow.webContents.on('did-fail-load', (event, errorCode, errorDescription, validatedURL) => {
        dialog.showErrorBox('Помилка завантаження інтерфейсу', `${errorDescription} (${errorCode})\n${validatedURL}`);
    });

    const htmlPath = path.join(app.getAppPath(), 'dist-app', 'index.html');
    mainWindow.loadFile(htmlPath);
}

app.whenReady().then(() => {
    createWindow();
    app.on('activate', () => {
        if (BrowserWindow.getAllWindows().length === 0) createWindow();
    });
});

app.on('window-all-closed', () => {
    if (process.platform !== 'darwin') app.quit();
});
````

## File: package.json
````json
{
  "name": "fpv-production-flasher",
  "version": "1.2.0",
  "description": "Автоматизований стенд прошивки та діагностики FPV (FC + AM32 ESC)",
  "main": "dist-app/main-loader.js",
  "scripts": {
    "build:protect": "node build-protected.js",
    "dist:win": "npm run build:protect && electron-builder --win portable"
  },
  "build": {
    "appId": "ua.fpv.production.flasher",
    "productName": "FPV Production Flasher",
    "asar": false,
    "directories": {
      "output": "release"
    },
    "files": [
      "dist-app/**/*"
    ],
    "win": {
      "target": [
        {
          "target": "portable",
          "arch": [
            "x64"
          ]
        }
      ]
    }
  },
  "devDependencies": {
    "electron": "^33.2.0",
    "electron-builder": "^25.1.8",
    "esbuild": "^0.24.0",
    "javascript-obfuscator": "^4.1.1"
  }
}
````
