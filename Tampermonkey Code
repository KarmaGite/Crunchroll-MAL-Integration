// ==UserScript==
// @name         Crunchylist: MAL Score und Reviews
// @namespace    local.crunchylist.mal
// @version      1.3.0
// @description  Zeigt MyAnimeList-Score und Review-Verteilung auf Crunchyroll-Listen.
// @match        https://www.crunchyroll.com/*
// @match        https://crunchyroll.com/*
// @grant        GM_xmlhttpRequest
// @grant        GM_getValue
// @grant        GM_setValue
// @connect      myanimelist.net
// @run-at       document-idle
// ==/UserScript==

(() => {
    'use strict';

    const CARD_SELECTOR = '[data-t~="custom-list-card"]';
    const CACHE_AGE = 24 * 60 * 60 * 1000;
    const cards = new WeakMap();
    const pending = new Map();
    const pendingPages = new Map();
    let queue = Promise.resolve();
    let lastRequest = 0;
    let scanTimer;

    const style = document.createElement('style');
    style.textContent = `
        .cr-mal-info { margin: 8px 0 12px; padding: 8px 10px; background: #23252b; color: #eee;
          border: 1px solid #494b52; border-radius: 6px; font: 12px/1.5 Arial, sans-serif;
          overflow-wrap: anywhere; }
        .cr-mal-info a { color: #9ab7ff; text-decoration: underline; }
        .cr-mal-info button { border: 0; padding: 0; background: none; color: #9ab7ff;
          font: inherit; text-decoration: underline; cursor: pointer; }
        .cr-mal-score { font-weight: bold; }
        .cr-mal-match, .cr-mal-detail { margin-top: 3px; color: #c7c7c7; }
        .cr-mal-counts { display: flex; flex-wrap: wrap; gap: 4px 10px; margin-top: 5px; }
        .cr-mal-positive { color: #a7bdff; }
        .cr-mal-mixed { color: #d3d3d3; }
        .cr-mal-negative { color: #ff9a9e; }
        .cr-mal-bar { display: flex; height: 5px; margin-top: 5px; background: #555; overflow: hidden; }
        .cr-mal-bar span:nth-child(1) { background: #a7bdff; }
        .cr-mal-bar span:nth-child(2) { background: #ccc; }
        .cr-mal-bar span:nth-child(3) { background: #ff9a9e; }
        .cr-mal-seasons { margin-top: 8px; border-top: 1px solid #494b52; padding-top: 6px; }
        .cr-mal-season { margin-top: 3px; }
    `;
    document.head.append(style);

    function normalize(text) {
        return text.normalize('NFKC').toLocaleLowerCase().replace(/[^\p{L}\p{N}]+/gu, '');
    }

    function getTitle(card) {
        return card.querySelector('[data-t="custom-list-card-title"]')?.textContent.trim() || '';
    }

    function request(url, allowMissing = false) {
        const work = queue.then(async () => {
            const delay = Math.max(0, 1200 - (Date.now() - lastRequest));
            if (delay) await new Promise(resolve => setTimeout(resolve, delay));
            lastRequest = Date.now();
            return new Promise((resolve, reject) => {
                GM_xmlhttpRequest({
                    method: 'GET',
                    url,
                    timeout: 20000,
                    anonymous: true,
                    onload(response) {
                        const finalUrl = new URL(response.finalUrl || url);
                        if (finalUrl.protocol !== 'https:' || finalUrl.hostname !== 'myanimelist.net') {
                            reject(new Error('Ungültige MAL-Antwort'));
                        } else if (allowMissing && response.status === 404) {
                            resolve(null);
                        } else if (response.status !== 200) {
                            reject(new Error(`MAL antwortet mit HTTP ${response.status}`));
                        } else {
                            resolve({ url: finalUrl.href, html: response.responseText });
                        }
                    },
                    onerror: () => reject(new Error('MAL ist nicht erreichbar')),
                    ontimeout: () => reject(new Error('Zeitüberschreitung bei MAL'))
                });
            });
        });
        queue = work.catch(() => {});
        return work;
    }

    function animeId(url) {
        const parsed = new URL(url, 'https://myanimelist.net');
        if (parsed.protocol !== 'https:' || parsed.hostname !== 'myanimelist.net') return null;
        return /^\/anime\/(\d+)(?:\/|$)/.exec(parsed.pathname)?.[1] || null;
    }

    function parsePage(url, html) {
        const detail = new DOMParser().parseFromString(html, 'text/html');
        const title = detail.querySelector('h1.title-name')?.textContent.trim();
        if (!title) throw new Error('MAL-Titel konnte nicht gelesen werden');
        const scoreText = detail.querySelector('[itemprop="ratingValue"]')?.textContent.trim();
        const score = scoreText && /^\d+(?:\.\d+)?$/.test(scoreText) ? Number(scoreText) : null;
        const ratio = detail.querySelector('.review-ratio__bar');
        const values = ratio && ['data-recommended', 'data-mixed_feeling', 'data-not_recommended']
            .map(name => ratio.getAttribute(name));
        const reviews = values && values.every(value => value !== null && /^\d+$/.test(value))
            ? values.map(Number) : null;
        const related = [];
        for (const entry of detail.querySelectorAll('.related-entries .entry')) {
            const relation = entry.querySelector('.relation')?.textContent.trim().replace(/\s+/g, ' ');
            const match = /^(Prequel|Sequel)\s*\((TV|TV Special|ONA|Movie)\)$/.exec(relation || '');
            const href = entry.querySelector('.title a')?.getAttribute('href');
            if (!match || !href) continue;
            const link = new URL(href, 'https://myanimelist.net');
            if (animeId(link.href)) related.push({ url: link.href, relation: match[1], type: match[2] });
        }
        return { url, title, score, reviews, related };
    }

    async function getPage(url) {
        const id = animeId(url);
        if (!id) throw new Error('Ungültiger MAL-Treffer');
        const key = `cr-mal-page-v1:${id}`;
        const cached = GM_getValue(key, null);
        if (cached && Date.now() - cached.time < CACHE_AGE) return cached.value;
        if (pendingPages.has(key)) return pendingPages.get(key);
        const task = (async () => {
            const response = await request(url);
            if (animeId(response.url) !== id) throw new Error('Ungültige MAL-Antwort');
            const value = parsePage(response.url, response.html);
            GM_setValue(key, { time: Date.now(), value });
            return value;
        })();
        pendingPages.set(key, task);
        try {
            return await task;
        } finally {
            pendingPages.delete(key);
        }
    }

    async function lookup(title) {
        const key = `cr-mal-v2:${title}`;
        const cached = GM_getValue(key, null);
        if (cached && Date.now() - cached.time < CACHE_AGE) return cached.value;
        if (pending.has(key)) return pending.get(key);

        const task = (async () => {
            const search = new URL('https://myanimelist.net/anime.php');
            search.searchParams.set('q', title);
            const response = await request(search.href, true);
            if (response === null) throw new Error('Kein MAL-Treffer gefunden');
            const searchDoc = new DOMParser().parseFromString(response.html, 'text/html');
            let url = new URL(response.url);
            let value;
            if (animeId(url.href)) {
                value = parsePage(url.href, response.html);
                GM_setValue(`cr-mal-page-v1:${animeId(url.href)}`, { time: Date.now(), value });
            } else {
                if (url.pathname !== '/anime.php') throw new Error('Ungültige MAL-Antwort');
                const links = [...searchDoc.querySelectorAll('a.hoverinfo_trigger.fw-b[href*="/anime/"]')];
                if (!links.length) throw new Error('Kein MAL-Treffer gefunden');
                const selected = links.find(link => normalize(link.textContent) === normalize(title)) || links[0];
                url = new URL(selected.getAttribute('href'), 'https://myanimelist.net');
                value = await getPage(url.href);
            }
            GM_setValue(key, { time: Date.now(), value });
            return value;
        })();
        pending.set(key, task);
        try {
            return await task;
        } finally {
            pending.delete(key);
        }
    }

    function render(box, title, result) {
        box.replaceChildren();
        const link = document.createElement('a');
        link.href = result.url;
        link.target = '_blank';
        link.rel = 'noopener noreferrer';
        link.className = 'cr-mal-score';
        link.textContent = result.score === null ? 'MAL: kein Score' : `MAL: ${result.score.toFixed(2)} / 10`;
        box.append(link);

        const match = document.createElement('div');
        match.className = 'cr-mal-match';
        match.textContent = `${normalize(title) === normalize(result.title) ? 'MAL' : 'Möglicher Treffer'}: ${result.title}`;
        box.append(match);

        if (!result.reviews) {
            const message = document.createElement('div');
            message.className = 'cr-mal-detail';
            message.textContent = 'Review-Verteilung nicht verfügbar';
            box.append(message);
            return;
        }

        const labels = ['Empfohlen', 'Gemischt', 'Nicht empfohlen'];
        const classes = ['cr-mal-positive', 'cr-mal-mixed', 'cr-mal-negative'];
        const counts = document.createElement('div');
        counts.className = 'cr-mal-counts';
        result.reviews.forEach((count, index) => {
            const item = document.createElement('span');
            item.className = classes[index];
            item.textContent = `${count.toLocaleString('de-DE')} ${labels[index]}`;
            counts.append(item);
        });
        box.append(counts);
        const total = result.reviews.reduce((sum, count) => sum + count, 0);
        if (total) {
            const bar = document.createElement('div');
            bar.className = 'cr-mal-bar';
            bar.setAttribute('aria-hidden', 'true');
            result.reviews.forEach(count => {
                const part = document.createElement('span');
                part.style.width = `${count / total * 100}%`;
                bar.append(part);
            });
            box.append(bar);
        }
    }

    async function loadSeasons(card, box, result) {
        if (!result.related.length) return;
        const section = document.createElement('div');
        section.className = 'cr-mal-seasons';
        const heading = document.createElement('strong');
        heading.textContent = 'Weitere Staffeln und Teile';
        const list = document.createElement('div');
        const status = document.createElement('div');
        status.className = 'cr-mal-detail';
        section.append(heading, list, status);
        box.append(section);

        const active = () => cards.get(card)?.box === box && card.isConnected && box.isConnected;
        const seen = new Set([animeId(result.url)]);
        const pages = [result];
        const queue = result.related.map(item => ({ ...item, parent: animeId(result.url) }));
        const failures = [];
        let limited = false;
        while (queue.length && active()) {
            const item = queue.shift();
            const id = animeId(item.url);
            if (seen.has(id)) continue;
            // shortcut: stop after 30 related entries, raise this limit if longer series need it.
            if (seen.size >= 31) {
                limited = true;
                break;
            }
            seen.add(id);
            status.textContent = 'Weitere MAL-Bewertungen werden geladen …';
            try {
                const page = await getPage(item.url);
                if (!active()) return;
                const parentIndex = pages.findIndex(entry => animeId(entry.url) === item.parent);
                pages.splice(item.relation === 'Prequel' ? parentIndex : parentIndex + 1, 0, { ...page, type: item.type });
                for (const related of page.related) queue.push({ ...related, parent: id });
                list.replaceChildren();
                for (const season of pages) {
                    if (animeId(season.url) === animeId(result.url) || season.type === 'Movie') continue;
                    const row = document.createElement('div');
                    row.className = 'cr-mal-season';
                    const link = document.createElement('a');
                    link.href = season.url;
                    link.target = '_blank';
                    link.rel = 'noopener noreferrer';
                    link.textContent = `${season.title}: ${season.score === null ? 'kein Score' : `${season.score.toFixed(2)} / 10`}`;
                    row.append(link);
                    list.append(row);
                }
            } catch (error) {
                failures.push(error.message || 'MAL-Daten konnten nicht geladen werden');
            }
        }
        if (!active()) return;
        if (!list.children.length && !limited && !failures.length) {
            section.remove();
            return;
        }
        status.textContent = limited ? 'Weitere Einträge wurden nicht geladen (Limit: 30 verknüpfte MAL-Einträge).' : '';
        if (failures.length) {
            status.textContent += ` ${failures.length} Eintrag/Einträge nicht geladen: ${failures[0]} – `;
            const retry = document.createElement('button');
            retry.type = 'button';
            retry.textContent = 'Erneut versuchen';
            retry.addEventListener('click', () => {
                section.remove();
                loadSeasons(card, box, result);
            });
            status.append(retry);
        }
    }

    async function load(card, title, box) {
        box.textContent = 'MAL-Daten werden geladen …';
        try {
            const result = await lookup(title);
            if (cards.get(card)?.box === box && card.isConnected && box.isConnected) {
                render(box, title, result);
                loadSeasons(card, box, result);
            }
        } catch (error) {
            if (cards.get(card)?.box !== box || !card.isConnected || !box.isConnected) return;
            box.textContent = `${error.message || 'MAL-Daten konnten nicht geladen werden'} – `;
            const retry = document.createElement('button');
            retry.type = 'button';
            retry.textContent = 'Erneut versuchen';
            retry.addEventListener('click', () => load(card, title, box));
            box.append(retry);
        }
    }

    const visible = new IntersectionObserver(entries => {
        for (const entry of entries) {
            if (!entry.isIntersecting) continue;
            visible.unobserve(entry.target);
            const state = cards.get(entry.target);
            if (state) load(entry.target, state.title, state.box);
        }
    }, { rootMargin: '400px' });

    function scan() {
        if (!/^\/(?:[a-z]{2}(?:-[a-z]{2})?\/)?crunchylists\/[^/]+\/?$/i.test(location.pathname)) {
            document.querySelectorAll('.cr-mal-info').forEach(box => box.remove());
            return;
        }
        for (const card of document.querySelectorAll(CARD_SELECTOR)) {
            const title = getTitle(card);
            if (!title) continue;
            const current = cards.get(card);
            if (current?.title === title && current.box.isConnected) continue;
            if (current) {
                visible.unobserve(card);
                current.box.remove();
            }
            const box = document.createElement('div');
            box.className = 'cr-mal-info';
            box.textContent = 'MAL-Daten warten …';
            box.addEventListener('click', event => event.stopPropagation());
            card.after(box);
            cards.set(card, { title, box });
            visible.observe(card);
        }
    }

    function scheduleScan() {
        clearTimeout(scanTimer);
        scanTimer = setTimeout(scan, 200);
    }

    new MutationObserver(scheduleScan).observe(document.body, { childList: true, characterData: true, subtree: true });
    window.addEventListener('popstate', scheduleScan);
    scan();
})();
