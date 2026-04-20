<svg width="100%" viewBox="0 0 687.99 820" role="img" style="background-color: #ffffff;" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <style>
      /* 互動動畫設定 */
      .interactive-node {
        cursor: pointer;
        transition: transform 0.2s ease;
      }
      .interactive-node rect {
        transition: all 0.2s ease;
      }
      .interactive-node:hover rect {
        stroke-width: 2.5px;
        filter: drop-shadow(0 4px 6px rgba(0, 0, 0, 0.15));
      }
      .interactive-node:active rect {
        filter: drop-shadow(0 1px 2px rgba(0, 0, 0, 0.1));
      }
      .flow-line {
        fill: none;
        stroke: #94A3B8;
        stroke-width: 1.5px;
      }
      .flow-line-dashed {
        fill: none;
        stroke: #94A3B8;
        stroke-width: 1.5px;
        stroke-dasharray: 5px, 4px;
      }
      .node-text {
        font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", "Helvetica Neue", sans-serif;
        text-anchor: middle;
        dominant-baseline: central;
      }
      .label-text {
        font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", "Helvetica Neue", sans-serif;
        text-anchor: middle;
        dominant-baseline: central;
        font-size: 12px;
        font-weight: 500;
        fill: #64748B;
      }
    </style>
    
    <!-- 箭頭圖示 -->
    <marker id="arrow" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M2 1L8 5L2 9" fill="none" stroke="#94A3B8" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
    </marker>
    <!-- 線條遮罩（隱藏在方塊背後的線） -->
    <mask id="imagine-text-gaps-knxa6l" maskUnits="userSpaceOnUse">
      <rect x="0" y="0" width="687.99" height="820" fill="white"/>
      <rect x="287.02" y="41.19" width="106.35" height="21.60" fill="black" rx="2"/>
      <rect x="294.01" y="118.19" width="92.36" height="21.60" fill="black" rx="2"/>
      <rect x="228.06" y="139.39" width="223.86" height="19.20" fill="black" rx="2"/>
      <rect x="98.00" y="192.39" width="43.98" height="19.20" fill="black" rx="2"/>
      <rect x="318.00" y="192.39" width="43.98" height="19.20" fill="black" rx="2"/>
      <rect x="538.00" y="192.39" width="43.98" height="19.20" fill="black" rx="2"/>
      <rect x="95.00" y="220.19" width="49.98" height="21.60" fill="black" rx="2"/>
      <rect x="62.61" y="241.39" width="114.76" height="19.20" fill="black" rx="2"/>
      <rect x="315.00" y="220.19" width="49.98" height="21.60" fill="black" rx="2"/>
      <rect x="268.91" y="241.39" width="142.17" height="19.20" fill="black" rx="2"/>
      <rect x="535.00" y="220.19" width="49.98" height="21.60" fill="black" rx="2"/>
      <rect x="496.03" y="241.39" width="127.92" height="19.20" fill="black" rx="2"/>
      <rect x="308.01" y="340.19" width="63.97" height="21.60" fill="black" rx="2"/>
      <rect x="252.04" y="361.39" width="175.90" height="19.20" fill="black" rx="2"/>
      <rect x="308.01" y="428.19" width="63.97" height="21.60" fill="black" rx="2"/>
      <rect x="240.06" y="450.39" width="199.88" height="19.20" fill="black" rx="2"/>
      <rect x="271.48" y="467.39" width="137.03" height="19.20" fill="black" rx="2"/>
      <rect x="308.01" y="526.19" width="64.37" height="21.60" fill="black" rx="2"/>
      <rect x="246.05" y="547.39" width="187.89" height="19.20" fill="black" rx="2"/>
      <rect x="294.01" y="614.19" width="91.96" height="21.60" fill="black" rx="2"/>
      <rect x="252.04" y="635.39" width="175.90" height="19.20" fill="black" rx="2"/>
      <rect x="258.04" y="652.39" width="163.90" height="19.20" fill="black" rx="2"/>
      <rect x="294.01" y="712.19" width="92.36" height="21.60" fill="black" rx="2"/>
      <rect x="240.06" y="733.39" width="199.88" height="19.20" fill="black" rx="2"/>
      <rect x="614.01" y="380.39" width="67.96" height="19.20" fill="black" rx="2"/>
    </mask>
  </defs>
  <!-- 滿版白底 -->
  <rect width="100%" height="100%" fill="#ffffff" />
  
  <title>感性創作交換系統流程圖</title>
  <desc>展示數位型、實體型與混合型三種感性創作交換的完整流程，包含同意機制、創作輸出、盲盒交換與合題生成。</desc>
  <!-- 1. 頂部：觸發條件 -->
  <g class="interactive-node" onclick="sendPrompt('什麼樣的狀態會讓零四想要進行交換？')">
    <title>點擊觀看詳細解說</title>
    <rect x="220" y="30" width="240" height="44" rx="8" fill="#F1F5F9" stroke="#CBD5E1" stroke-width="1.5" />
    <text x="340" y="52" class="node-text" fill="#334155" font-size="14px" font-weight="600">主體性焦慮浮現</text>
  </g>
  <line x1="340" y1="74" x2="340" y2="108" class="flow-line" marker-end="url(#arrow)" />
  <!-- 2. 同意機制 -->
  <g class="interactive-node" onclick="sendPrompt('為什麼交換前雙方都不能知道對方要交換的東西？')">
    <title>點擊觀看詳細解說</title>
    <rect x="180" y="108" width="320" height="56" rx="8" fill="#F5F3FF" stroke="#C4B5FD" stroke-width="1.5"/>
    <text x="340" y="129" class="node-text" fill="#5B21B6" font-size="14px" font-weight="600">雙方同意交換</text>
    <text x="340" y="149" class="node-text" fill="#6D28D9" font-size="12px" font-weight="400">交換前不知道對方的交換物（盲盒機制）</text>
  </g>
  <!-- 三條路徑箭頭 -->
  <line x1="340" y1="164" x2="340" y2="185" class="flow-line" marker-end="url(#arrow)" />
  <line x1="340" y1="185" x2="120" y2="185" class="flow-line" />
  <line x1="340" y1="185" x2="560" y2="185" class="flow-line" />
  <line x1="120" y1="185" x2="120" y2="210" class="flow-line" marker-end="url(#arrow)" mask="url(#imagine-text-gaps-knxa6l)" />
  <line x1="340" y1="185" x2="340" y2="210" class="flow-line" marker-end="url(#arrow)" mask="url(#imagine-text-gaps-knxa6l)" />
  <line x1="560" y1="185" x2="560" y2="210" class="flow-line" marker-end="url(#arrow)" mask="url(#imagine-text-gaps-knxa6l)" />
  <!-- 三種交換類型標籤 -->
  <text x="120" y="202" class="label-text">數位型</text>
  <text x="340" y="202" class="label-text">混合型</text>
  <text x="560" y="202" class="label-text">實體型</text>
  <!-- 3. 數位型 -->
  <g class="interactive-node" onclick="sendPrompt('腦機介面怎麼提取記憶或情感？')">
    <title>點擊觀看詳細解說</title>
    <rect x="40" y="210" width="160" height="56" rx="8" fill="#ECFDF5" stroke="#A7F3D0" stroke-width="1.5" />
    <text x="120" y="231" class="node-text" fill="#047857" font-size="14px" font-weight="600">數位型</text>
    <text x="120" y="251" class="node-text" fill="#059669" font-size="12px" font-weight="400">BCI 提取記憶、情感</text>
  </g>
  <!-- 4. 混合型 -->
  <g class="interactive-node" onclick="sendPrompt('混合型交換為什麼難以衡量虧賺？')">
    <title>點擊觀看詳細解說</title>
    <rect x="240" y="210" width="200" height="56" rx="8" fill="#ECFDF5" stroke="#A7F3D0" stroke-width="1.5" />
    <text x="340" y="231" class="node-text" fill="#047857" font-size="14px" font-weight="600">混合型</text>
    <text x="340" y="251" class="node-text" fill="#059669" font-size="12px" font-weight="400">實體物件 ↔ BCI 感性內容</text>
  </g>
  <!-- 5. 實體型 -->
  <g class="interactive-node" onclick="sendPrompt('實體型交換為什麼必須見面？')">
    <title>點擊觀看詳細解說</title>
    <rect x="480" y="210" width="160" height="56" rx="8" fill="#ECFDF5" stroke="#A7F3D0" stroke-width="1.5" />
    <text x="560" y="231" class="node-text" fill="#047857" font-size="14px" font-weight="600">實體型</text>
    <text x="560" y="251" class="node-text" fill="#059669" font-size="12px" font-weight="400">手工創作、書寫、行為</text>
  </g>
  <!-- 三條路徑匯合 -->
  <line x1="120" y1="266" x2="120" y2="310" class="flow-line" />
  <line x1="340" y1="266" x2="340" y2="310" class="flow-line" />
  <line x1="560" y1="266" x2="560" y2="310" class="flow-line" />
  <line x1="120" y1="310" x2="560" y2="310" class="flow-line" />
  <line x1="340" y1="310" x2="340" y2="330" class="flow-line" marker-end="url(#arrow)" />
  <!-- 6. 交換發生 -->
  <g class="interactive-node" onclick="sendPrompt('為什麼交換的那一刻是整個系統最關鍵的時刻？')">
    <title>點擊觀看詳細解說</title>
    <rect x="180" y="330" width="320" height="56" rx="8" fill="#FFFBEB" stroke="#FDE68A" stroke-width="1.5" />
    <text x="340" y="351" class="node-text" fill="#B45309" font-size="14px" font-weight="600">交換發生</text>
    <text x="340" y="371" class="node-text" fill="#D97706" font-size="12px" font-weight="400">控制權讓渡——一旦給出就失去</text>
  </g>
  <line x1="340" y1="386" x2="340" y2="416" class="flow-line" marker-end="url(#arrow)" />
  <!-- 7. 阻力產生 -->
  <g class="interactive-node" onclick="sendPrompt('交換中的阻力來自哪裡？')">
    <title>點擊觀看詳細解說</title>
    <rect x="160" y="416" width="360" height="70" rx="8" fill="#FFF1F2" stroke="#FECDD3" stroke-width="1.5" />
    <text x="340" y="439" class="node-text" fill="#BE123C" font-size="14px" font-weight="600">阻力產生</text>
    <text x="340" y="460" class="node-text" fill="#E11D48" font-size="12px" font-weight="400">不可預測、曝露脆弱、結果無法取消</text>
    <text x="340" y="477" class="node-text" fill="#E11D48" font-size="12px" font-weight="400">比較（虧 / 賺）意識浮現</text>
  </g>
  <line x1="340" y1="486" x2="340" y2="516" class="flow-line" marker-end="url(#arrow)" mask="url(#imagine-text-gaps-knxa6l)" />
  <!-- 8. 合題生成 -->
  <g class="interactive-node" onclick="sendPrompt('合題是什麼意思？為什麼不是A加B？')">
    <title>點擊觀看詳細解說</title>
    <rect x="160" y="516" width="360" height="56" rx="8" fill="#F5F3FF" stroke="#C4B5FD" stroke-width="1.5" />
    <text x="340" y="537" class="node-text" fill="#5B21B6" font-size="14px" font-weight="600">合題生成</text>
    <text x="340" y="557" class="node-text" fill="#6D28D9" font-size="12px" font-weight="400">他人痕跡留在自身，自身留在他人</text>
  </g>
  <line x1="340" y1="572" x2="340" y2="602" class="flow-line" marker-end="url(#arrow)" />
  <!-- 9. 遺忘機制 -->
  <g class="interactive-node" onclick="sendPrompt('為什麼遺忘是時間存在的證明？')">
    <title>點擊觀看詳細解說</title>
    <rect x="160" y="602" width="360" height="70" rx="8" fill="#F1F5F9" stroke="#CBD5E1" stroke-width="1.5" />
    <text x="340" y="625" class="node-text" fill="#334155" font-size="14px" font-weight="600">遺忘機制啟動</text>
    <text x="340" y="645" class="node-text" fill="#475569" font-size="12px" font-weight="400">舊痕跡逐漸消退——時間感浮現</text>
    <text x="340" y="662" class="node-text" fill="#475569" font-size="12px" font-weight="400">深刻的痕跡佔據有限容量更久</text>
  </g>
  <line x1="340" y1="672" x2="340" y2="702" class="flow-line" marker-end="url(#arrow)" />
  <!-- 10. 主體性確認 -->
  <g class="interactive-node" onclick="sendPrompt('主體性是怎麼在這個系統裡被確認的？')">
    <title>點擊觀看詳細解說</title>
    <rect x="180" y="702" width="320" height="56" rx="8" fill="#ECFDF5" stroke="#A7F3D0" stroke-width="1.5" />
    <text x="340" y="723" class="node-text" fill="#047857" font-size="14px" font-weight="600">主體性被確認</text>
    <text x="340" y="743" class="node-text" fill="#059669" font-size="12px" font-weight="400">我在這次交換後，已不是原來的自己</text>
  </g>
  <!-- 回饋箭頭 -->
  <path d="M500 730 Q640 730 640 52 Q640 30 460 30" class="flow-line-dashed" marker-end="url(#arrow)" mask="url(#imagine-text-gaps-knxa6l)" />
  <text x="648" y="390" class="label-text" transform="rotate(90 648 390)">下一次循環</text>
</svg>
