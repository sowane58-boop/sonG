<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>妞抉技扭忘扼 妤抉抖攸 我 坎忘抖忘扶扼忘</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet">
  <style>
    :root {
      --glass-bg: rgba(255, 255, 255, 0.58);
      --glass-inner: rgba(255, 255, 255, 0.48);
      --glass-border: rgba(255, 255, 255, 0.86);
      --text-main: #2d3834;
      --text-muted: #5d6c66;
      --sage: #698e7e;
      --sage-hover: #587b6c;
      --lavender: #887eb2;
      --sand: #c59f72;
      --peach: #d3967c;
    }

    * {
      box-sizing: border-box;
    }

    body {
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
      color: var(--text-main);
      background-color: #edf2ef;
      min-height: 100vh;
      margin: 0;
      overflow-x: hidden;
    }

    /* 妤抖忘志扶抉 忱抑扮忘投我抄 扭忘扼找快抖抆扶抑抄 扳抉扶 */
    .ambient-bg {
      position: fixed;
      inset: 0;
      z-index: -1;
      background:
        radial-gradient(circle at 14% 18%, rgba(166, 197, 180, 0.46), transparent 48%),
        radial-gradient(circle at 86% 16%, rgba(210, 196, 230, 0.44), transparent 50%),
        radial-gradient(circle at 78% 84%, rgba(238, 206, 184, 0.46), transparent 52%),
        radial-gradient(circle at 20% 82%, rgba(233, 217, 194, 0.42), transparent 50%),
        linear-gradient(150deg, #edf2ef 0%, #f6efe7 50%, #eceaf5 100%);
      animation: ambientBreath 22s ease-in-out infinite alternate;
    }

    @keyframes ambientBreath {
      0% {
        transform: scale(1);
        filter: saturate(0.96);
      }
      50% {
        transform: scale(1.02);
        filter: saturate(1.03);
      }
      100% {
        transform: scale(1);
        filter: saturate(0.98);
      }
    }

    /* 妊找快抗抖攸扶扶抑快 抗忘把找抉折抗我 */
    .glass-card {
      background: var(--glass-bg);
      backdrop-filter: blur(22px);
      -webkit-backdrop-filter: blur(22px);
      border: 1px solid var(--glass-border);
      border-radius: 28px;
      box-shadow:
        0 14px 36px -18px rgba(45, 56, 52, 0.14),
        inset 0 1px 0 rgba(255, 255, 255, 0.92);
      transition: box-shadow 0.3s ease;
    }

    .glass-card:hover {
      box-shadow:
        0 18px 42px -18px rgba(45, 56, 52, 0.18),
        inset 0 1px 0 rgba(255, 255, 255, 0.96);
    }

    .glass-inner {
      background: var(--glass-inner);
      backdrop-filter: blur(14px);
      -webkit-backdrop-filter: blur(14px);
      border: 1px solid rgba(255, 255, 255, 0.74);
      border-radius: 22px;
    }

    .soft-input {
      background: rgba(255, 255, 255, 0.72);
      border: 1px solid rgba(105, 142, 126, 0.25);
      border-radius: 18px;
      color: var(--text-main);
      transition: border-color 0.25s ease, background-color 0.25s ease, box-shadow 0.25s ease;
    }

    .soft-input:focus {
      outline: none;
      background: rgba(255, 255, 255, 0.94);
      border-color: rgba(105, 142, 126, 0.65);
      box-shadow: 0 0 0 4px rgba(105, 142, 126, 0.12);
    }

    input[type="range"].calm-slider {
      -webkit-appearance: none;
      appearance: none;
      width: 100%;
      height: 8px;
      border-radius: 999px;
      background: rgba(105, 142, 126, 0.22);
      outline: none;
      cursor: pointer;
    }

    input[type="range"].calm-slider::-webkit-slider-thumb {
      -webkit-appearance: none;
      appearance: none;
      width: 24px;
      height: 24px;
      border-radius: 50%;
      background: #ffffff;
      border: 2.5px solid var(--sage);
      box-shadow: 0 4px 12px rgba(45, 56, 52, 0.16);
      transition: transform 0.2s ease, border-color 0.2s ease;
    }

    input[type="range"].calm-slider::-webkit-slider-thumb:hover {
      transform: scale(1.08);
      border-color: var(--lavender);
    }

    input[type="range"].calm-slider::-moz-range-thumb {
      width: 24px;
      height: 24px;
      border-radius: 50%;
      background: #ffffff;
      border: 2.5px solid var(--sage);
      box-shadow: 0 4px 12px rgba(45, 56, 52, 0.16);
      cursor: pointer;
    }

    .pill-btn {
      border-radius: 999px;
      transition: transform 0.18s ease, background-color 0.25s ease, box-shadow 0.25s ease;
      cursor: pointer;
    }

    .pill-btn:active {
      transform: scale(0.98);
    }

    /* 夾我志忘攸 志我戒批忘抖我戒忘扯我攸 忍抉抖抉扼忘 / 扭批抖抆扼忘扯我我 */
    .voice-wave-bar {
      width: 6px;
      height: 10px;
      border-radius: 999px;
      background: linear-gradient(180deg, #698e7e, #887eb2);
      transition: height 0.18s ease, opacity 0.25s ease;
      opacity: 0.45;
    }

    .voice-listening .voice-wave-bar {
      opacity: 1;
      animation: voicePulse 1.15s ease-in-out infinite;
    }

    .voice-listening .voice-wave-bar:nth-child(2) { animation-delay: 0.12s; }
    .voice-listening .voice-wave-bar:nth-child(3) { animation-delay: 0.24s; }
    .voice-listening .voice-wave-bar:nth-child(4) { animation-delay: 0.36s; }
    .voice-listening .voice-wave-bar:nth-child(5) { animation-delay: 0.48s; }
    .voice-listening .voice-wave-bar:nth-child(6) { animation-delay: 0.60s; }
    .voice-listening .voice-wave-bar:nth-child(7) { animation-delay: 0.72s; }

    @keyframes voicePulse {
      0%, 100% { height: 10px; }
      50% { height: 32px; }
    }

    .mic-active {
      box-shadow: 0 0 0 8px rgba(105, 142, 126, 0.22);
    }

    /* 妤抖忘志扶抑抄 扶忘抗抖抉扶 抗抉把抉技抑扼抖忘 ?志快扼抉志-抗忘折快抖快抄? */
    .seesaw-beam {
      transition: transform 0.55s cubic-bezier(0.22, 1, 0.36, 1);
      transform-origin: center center;
    }

    /* 坏抑抒忘找快抖抆扶忘攸 扼扳快把忘 4-4-6 */
    .breath-orb {
      width: 146px;
      height: 146px;
      border-radius: 50%;
      background: radial-gradient(circle at 35% 30%, rgba(255, 255, 255, 0.95), rgba(136, 126, 178, 0.35) 60%, rgba(105, 142, 126, 0.26));
      box-shadow:
        0 0 44px rgba(136, 126, 178, 0.22),
        inset 0 0 22px rgba(255, 255, 255, 0.85);
      transition: transform 4s ease-in-out;
    }

    .breath-orb.inhale {
      transform: scale(1.26);
      transition-duration: 4s;
    }

    .breath-orb.hold {
      transform: scale(1.26);
      transition-duration: 0.4s;
    }

    .breath-orb.exhale {
      transform: scale(0.85);
      transition-duration: 6s;
    }

    /* 妣我扶我我 忍快抗扼忘忍把忘技技抑 妒 孛戒我扶 */
    .yang-line {
      height: 7px;
      width: 100%;
      border-radius: 999px;
      background: linear-gradient(90deg, rgba(105, 142, 126, 0.82), rgba(136, 126, 178, 0.82));
    }

    .yin-line {
      height: 7px;
      width: 100%;
      display: flex;
      justify-content: space-between;
      gap: 14px;
    }

    .yin-line span {
      flex: 1;
      height: 100%;
      border-radius: 999px;
      background: linear-gradient(90deg, rgba(197, 159, 114, 0.84), rgba(211, 150, 124, 0.84));
    }

    .fade-in {
      animation: fadeInSoft 0.38s ease;
    }

    @keyframes fadeInSoft {
      from {
        opacity: 0;
        transform: translateY(6px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }
  </style>
</head>
<body>
  <div class="ambient-bg" aria-hidden="true"></div>
  <!-- Остальная разметка и скрипты из приложенного файла so.txt[span_2](start_span)[span_2](end_span) -->
</body>
</html>

