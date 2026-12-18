<img width="900" height="260" alt="header (3)" src="https://github.com/user-attachments/assets/82d3203e-e9d9-44f7-b35f-946894dfa659" />
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 260" width="900" height="260" role="img" aria-label="Adrian Ariel - Full-Stack Developer">
  <defs>
    <clipPath id="cardClip">
      <rect x="0.5" y="0.5" width="899" height="259" rx="10"/>
    </clipPath>

    <!-- Matte obsidian background gradient -->
    <linearGradient id="bgGrad" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="0%" stop-color="#09090B"/>
      <stop offset="55%" stop-color="#0D0D10"/>
      <stop offset="100%" stop-color="#121216"/>
    </linearGradient>

    <!-- Very subtle top-right ambient sheen -->
    <radialGradient id="sheen" cx="82%" cy="18%" r="48%">
      <stop offset="0%" stop-color="#FFFFFF" stop-opacity="0.055"/>
      <stop offset="55%" stop-color="#FFFFFF" stop-opacity="0.015"/>
      <stop offset="100%" stop-color="#FFFFFF" stop-opacity="0"/>
    </radialGradient>

    <!-- Subtle hairline border gradient -->
    <linearGradient id="borderGrad" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="0%" stop-color="#34343B"/>
      <stop offset="40%" stop-color="#222227"/>
      <stop offset="100%" stop-color="#1C1C21"/>
    </linearGradient>

    <!-- Subtle dot grid pattern on the right -->
    <pattern id="dotGrid" width="24" height="24" patternUnits="userSpaceOnUse">
      <circle cx="1.5" cy="1.5" r="0.9" fill="#FFFFFF"/>
    </pattern>

    <!-- Mask to fade the dot grid gently toward the left -->
    <linearGradient id="gridMaskGrad" x1="0%" y1="0%" x2="100%" y2="0%">
      <stop offset="0%" stop-color="#000000"/>
      <stop offset="48%" stop-color="#000000"/>
      <stop offset="100%" stop-color="#FFFFFF"/>
    </linearGradient>
    <mask id="gridFade">
      <rect x="0" y="0" width="900" height="260" fill="url(#gridMaskGrad)"/>
    </mask>

    <!-- Divider gradient -->
    <linearGradient id="ruleGrad" x1="0%" y1="0%" x2="100%" y2="0%">
      <stop offset="0%" stop-color="#E4E4E7" stop-opacity="0.9"/>
      <stop offset="18%" stop-color="#E4E4E7" stop-opacity="0.25"/>
      <stop offset="100%" stop-color="#27272A" stop-opacity="0"/>
    </linearGradient>

    <style>
      .sans {
        font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Inter, 'Helvetica Neue', Arial, sans-serif;
      }
      .mono {
        font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, 'Liberation Mono', monospace;
      }
      .eyebrow {
        font-size: 11px;
        font-weight: 500;
        letter-spacing: 3px;
        fill: #8E8E98;
      }
      .name {
        font-size: 48px;
        font-weight: 600;
        letter-spacing: -0.8px;
        fill: #F4F4F5;
      }
      .stack {
        font-size: 13px;
        letter-spacing: 0.4px;
        fill: #A1A1AA;
      }
      .sep {
        fill: #52525B;
      }
      .handle {
        font-size: 11.5px;
        letter-spacing: 0.6px;
        fill: #6E6E77;
      }
      .dot-pulse {
        animation: subtlePulse 3.6s ease-in-out infinite;
      }
      @keyframes subtlePulse {
        0%, 100% { opacity: 0.55; }
        50% { opacity: 1; }
      }
    </style>
  </defs>

  <g clip-path="url(#cardClip)">
    <!-- Background -->
    <rect x="0" y="0" width="900" height="260" fill="url(#bgGrad)"/>
    <rect x="0" y="0" width="900" height="260" fill="url(#sheen)"/>

    <!-- Faded minimalist dot matrix on the right -->
    <rect x="0" y="0" width="900" height="260" fill="url(#dotGrid)" opacity="0.075" mask="url(#gridFade)"/>

    <!-- Subtle architectural geometric lines on the right -->
    <g fill="none" stroke="#FFFFFF" stroke-opacity="0.055" stroke-width="1">
      <rect x="688" y="54" width="152" height="152" rx="6"/>
      <rect x="708" y="74" width="112" height="112" rx="4" stroke-opacity="0.045"/>
      <line x1="664" y1="130" x2="864" y2="130" stroke-opacity="0.04"/>
      <line x1="764" y1="30" x2="764" y2="230" stroke-opacity="0.04"/>
    </g>

    <!-- Restrained geometric monogram (A) -->
    <g transform="translate(764, 130)" fill="none" stroke="#E4E4E7" stroke-opacity="0.16" stroke-width="1.4" stroke-linecap="round" stroke-linejoin="round">
      <path d="M -22 20 L 0 -24 L 22 20"/>
      <line x1="-12" y1="6" x2="12" y2="6" stroke-opacity="0.12"/>
    </g>

    <!-- Subtle corner registration tick -->
    <g stroke="#3F3F46" stroke-width="1" opacity="0.65">
      <line x1="844" y1="224" x2="844" y2="232"/>
      <line x1="836" y1="228" x2="844" y2="228"/>
    </g>

    <!-- Minimal left accent bar -->
    <rect x="52" y="64" width="2" height="132" rx="1" fill="#E4E4E7" opacity="0.14"/>

    <!-- Typography -->
    <g transform="translate(76, 0)">
      <!-- Eyebrow -->
      <circle class="dot-pulse" cx="4" cy="74" r="2.6" fill="#E4E4E7"/>
      <text x="16" y="78" class="sans eyebrow">FULL-STACK DEVELOPER</text>

      <!-- Name -->
      <text x="0" y="132" class="sans name">Adrian Ariel</text>

      <!-- Hairline divider -->
      <rect x="0" y="152" width="440" height="1" fill="url(#ruleGrad)"/>

      <!-- Tech stack -->
      <text x="0" y="182" class="mono stack">
        C#<tspan class="sep">  ·  </tspan>.NET<tspan class="sep">  ·  </tspan>ASP.NET Core<tspan class="sep">  ·  </tspan>JavaScript<tspan class="sep">  ·  </tspan>Python
      </text>

      <!-- Subtle handle -->
      <text x="0" y="216" class="mono handle">github.com/adrian-ariel</text>
    </g>
  </g>

  <!-- Crisp 1px outer frame -->
  <rect x="0.5" y="0.5" width="899" height="259" rx="10" fill="none" stroke="url(#borderGrad)" stroke-width="1"/>
</svg>
