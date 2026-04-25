# WeChat-helper
```油猴脚本
// ==UserScript==
// @name         微信公众号编辑器 · 侧边大纲（历史记录下方）
// @namespace    https://github.com/yourname/mp-outline
// @version      1.1
// @description  在公众号编辑器侧边栏的历史记录下方显示文章大纲，支持点击跳转
// @match        https://mp.weixin.qq.com/cgi-bin/appmsg*
// @grant        none
// ==/UserScript==

(function () {
  'use strict';

  // ---------- 判断是否属于"标题行" ----------
  function isHeading(text) {
    if (!text) return false;
    const t = text.trim();
    if (t.length === 0) return false;
    // 过滤掉 URL
    if (/^https?:\/\//i.test(t)) return false;
    // 不以 。！？，： 结尾
    const last = t[t.length - 1];
    const endingPunctuation = ['。', '！', '？', '，', '：'];
    if (endingPunctuation.includes(last)) return false;
    return true;
  }

  // 获取编辑器元素
  function getEditor() {
    return document.querySelector('.ProseMirror');
  }

  // ---------- 刷新大纲列表 ----------
  function updateOutline() {
    const editor = getEditor();
    if (!editor) return;

    const list = document.getElementById('wx-outline-list');
    if (!list) return;

    // 清空列表
    list.innerHTML = '';

    const children = editor.children;
    if (!children.length) return;

    for (let i = 0; i < children.length; i++) {
      const el = children[i];
      const raw = el.textContent || '';
      const text = raw.trim();

      if (!isHeading(text)) continue;

      const item = document.createElement('div');
      item.className = 'wx-outline-item';

      // 截断过长的标题
      let display = text;
      if (display.length > 28) {
        display = display.slice(0, 28) + '…';
      }
      item.textContent = display;
      item.title = text;

      // 点击跳转
      item.addEventListener('click', (e) => {
        e.stopPropagation();
        el.scrollIntoView({ behavior: 'smooth', block: 'center' });
      });

      list.appendChild(item);
    }
  }

  // 防抖
  let timer = null;
  function debouncedUpdate() {
    clearTimeout(timer);
    timer = setTimeout(updateOutline, 300);
  }

  // ---------- 创建大纲面板并插入到历史记录下方 ----------
  function createOutlinePanel() {
    // 避免重复创建
    if (document.getElementById('wx-outline-section')) return;

    // 等待侧边栏加载
    const sideWrapper = document.querySelector('.appmsg-side__wrapper');
    if (!sideWrapper) return;

    // 创建大纲容器
    const outlineSection = document.createElement('div');
    outlineSection.id = 'wx-outline-section';
    outlineSection.style.cssText = `
      margin: 0 0 8px 0;
      border: 1px solid #e0e0e0;
      border-radius: 6px;
      background: #fafafa;
      overflow: hidden;
    `;

    // 标题栏
    const header = document.createElement('div');
    header.id = 'wx-outline-header';
    header.textContent = '📑 文章大纲';
    header.style.cssText = `
      padding: 10px 14px;
      background: #ebebeb;
      font-weight: 600;
      font-size: 13px;
      color: #333;
      cursor: pointer;
      user-select: none;
      border-bottom: 1px solid #ddd;
    `;

    // 列表区域
    const list = document.createElement('div');
    list.id = 'wx-outline-list';
    list.style.cssText = `
      max-height: 360px;
      overflow-y: auto;
      font-size: 12px;
    `;

    // 注入列表项样式
    const styleId = 'wx-outline-style';
    if (!document.getElementById(styleId)) {
      const style = document.createElement('style');
      style.id = styleId;
      style.textContent = `
        .wx-outline-item {
          padding: 8px 14px;
          cursor: pointer;
          border-bottom: 1px solid #eee;
          color: #333;
          line-height: 1.6;
          transition: background 0.15s;
          word-break: break-all;
        }
        .wx-outline-item:hover {
          background: #e8e8e8;
          color: #000;
        }
        .wx-outline-item:last-child {
          border-bottom: none;
        }
      `;
      document.head.appendChild(style);
    }

    outlineSection.appendChild(header);
    outlineSection.appendChild(list);

    // 折叠/展开
    let listVisible = true;
    header.addEventListener('click', () => {
      listVisible = !listVisible;
      list.style.display = listVisible ? 'block' : 'none';
    });

    // ---------- 目标：插入到历史记录下方 ----------
    const historyBar = document.querySelector('#js_editor_history_bar');
    const historyPopup = document.querySelector('#history_pop');

    let targetElement = historyPopup || historyBar;

    if (targetElement && targetElement.parentNode) {
      targetElement.insertAdjacentElement('afterend', outlineSection);
    } else {
      // 终极备用：添加到侧边栏末尾
      sideWrapper.appendChild(outlineSection);
    }

    // 首次刷新
    updateOutline();
  }

  // 启动 MutationObserver 监听编辑器变化
  function startObserving() {
    const editor = getEditor();
    if (!editor) return;

    const observer = new MutationObserver(debouncedUpdate);
    observer.observe(editor, {
      childList: true,
      subtree: true,
      characterData: true,
    });
  }

  // ---------- 等待所有元素就绪 ----------
  function waitAndInit() {
    // 等待侧边栏出现
    const check = setInterval(() => {
      if (document.querySelector('.appmsg-side__wrapper')) {
        clearInterval(check);
        createOutlinePanel();

        // 等待编辑器出现并开始监听
        const editorCheck = setInterval(() => {
          const editor = getEditor();
          if (editor) {
            clearInterval(editorCheck);
            startObserving();
            updateOutline();
          }
        }, 300);
      }
    }, 500);
  }

  // 页面加载状态判断
  if (document.readyState === 'loading') {
    document.addEventListener('DOMContentLoaded', waitAndInit);
  } else {
    waitAndInit();
  }
})();
```
