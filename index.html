<!DOCTYPE html>
<html lang="ja" class="antialiased">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="default" />
  <meta name="apple-mobile-web-app-title" content="TOEIC単語" />
  <meta name="theme-color" content="#4f46e5" />
  <link rel="icon" type="image/svg+xml" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 128 128'%3E%3Crect width='128' height='128' rx='28' fill='%234f46e5'/%3E%3Ctext x='50%25' y='54%25' dominant-baseline='middle' text-anchor='middle' fill='white' font-family='Inter,sans-serif' font-weight='800' font-size='56'%3ET8%3C/text%3E%3C/svg%3E" />
  <link rel="apple-touch-icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 128 128'%3E%3Crect width='128' height='128' rx='28' fill='%234f46e5'/%3E%3Ctext x='50%25' y='54%25' dominant-baseline='middle' text-anchor='middle' fill='white' font-family='Inter,sans-serif' font-weight='800' font-size='56'%3ET8%3C/text%3E%3C/svg%3E" />
  <title>TOEIC 600→800 セルフジャッジ英単語</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'Hiragino Sans', 'Hiragino Kaku Gothic ProN', 'Meiryo', 'sans-serif'],
          },
        },
      },
    };
  </script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <style>
    /* カスタムユーティリティ：タップハイライト抑制・スムーズなアニメーション */
    * { -webkit-tap-highlight-color: transparent; }
    body { overscroll-behavior-y: none; }
    .fade-in { animation: fadeIn 0.16s ease-out; }
    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(4px); }
      to { opacity: 1; transform: translateY(0); }
    }
    .red-sheet-hidden {
      color: transparent !important;
      background-color: rgba(244, 63, 94, 0.16);
      border-radius: 0.375rem;
      user-select: none;
    }
    .dark .red-sheet-hidden {
      background-color: rgba(244, 63, 94, 0.25);
    }
  </style>
</head>
<body class="bg-slate-50 text-slate-900 dark:bg-slate-950 dark:text-slate-100 min-h-screen transition-colors duration-200">
  <!-- メインコンテナ（スマホ片手操作最適化・PC中央カラム最大720px） -->
  <div id="app" class="max-w-[720px] mx-auto min-h-screen flex flex-col relative pb-20">
    <!-- ヘッダー -->
    <header class="sticky top-0 z-30 bg-white/90 dark:bg-slate-900/90 backdrop-blur border-b border-slate-200 dark:border-slate-800 px-4 py-3 flex items-center justify-between">
      <button id="headerHomeBtn" class="flex items-center gap-2 text-left group">
        <div class="w-8 h-8 rounded-xl bg-indigo-600 text-white flex items-center justify-center font-extrabold text-sm shadow-sm group-hover:bg-indigo-500 transition">
          T8
        </div>
        <div>
          <h1 class="text-sm sm:text-base font-bold leading-tight tracking-tight">TOEIC セルフジャッジ</h1>
          <p class="text-[11px] text-slate-500 dark:text-slate-400 leading-tight">600 → 800+ 高速周回単語帳</p>
        </div>
      </button>
      <div class="flex items-center gap-2">
        <button id="openManageBtn" class="px-3 py-1.5 rounded-xl text-xs font-semibold bg-slate-100 hover:bg-slate-200 dark:bg-slate-800 dark:hover:bg-slate-700 text-slate-700 dark:text-slate-200 transition flex items-center gap-1.5">
          <span>＋ 単語追加・管理</span>
        </button>
        <button id="themeToggleBtn" aria-label="テーマ切替" class="p-2 rounded-xl bg-slate-100 hover:bg-slate-200 dark:bg-slate-800 dark:hover:bg-slate-700 text-slate-700 dark:text-slate-200 transition">
          <span id="themeIcon" class="text-sm">🌙</span>
        </button>
      </div>
    </header>

    <!-- メインビュー描画領域 -->
    <main id="mainView" class="flex-1 px-4 py-4 fade-in"></main>
  </div>

  <!-- クイズ設定モーダル -->
  <div id="quizConfigModal" class="fixed inset-0 z-50 hidden items-end sm:items-center justify-center bg-slate-900/60 backdrop-blur-xs p-0 sm:p-4">
    <div class="bg-white dark:bg-slate-900 w-full sm:max-w-md rounded-t-3xl sm:rounded-3xl p-5 shadow-2xl border border-slate-200 dark:border-slate-800 max-h-[90vh] overflow-y-auto">
      <div class="flex items-center justify-between mb-4">
        <div>
          <h2 class="text-lg font-bold">クイズ設定</h2>
          <p id="quizConfigTargetLabel" class="text-xs text-slate-500 dark:text-slate-400"></p>
        </div>
        <button onclick="closeQuizConfig()" class="p-2 rounded-xl text-slate-400 hover:bg-slate-100 dark:hover:bg-slate-800">✕</button>
      </div>

      <!-- 問題数選択 -->
      <div class="mb-5">
        <label class="block text-xs font-semibold text-slate-500 dark:text-slate-400 mb-2">出題数</label>
        <div class="grid grid-cols-4 gap-2 mb-2" id="quizCountPresets">
          <button type="button" data-count="10" class="quiz-count-btn py-2 rounded-xl text-sm font-bold border transition">10問</button>
          <button type="button" data-count="20" class="quiz-count-btn py-2 rounded-xl text-sm font-bold border transition">20問</button>
          <button type="button" data-count="30" class="quiz-count-btn py-2 rounded-xl text-sm font-bold border transition">30問</button>
          <button type="button" data-count="50" class="quiz-count-btn py-2 rounded-xl text-sm font-bold border transition">50問</button>
        </div>
        <div class="flex items-center gap-2">
          <span class="text-xs text-slate-500 dark:text-slate-400">任意の数:</span>
          <input id="quizCustomCount" type="number" min="1" max="500" class="w-24 px-3 py-1.5 rounded-xl border border-slate-300 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-indigo-500" />
          <span class="text-xs text-slate-500 dark:text-slate-400">問</span>
        </div>
      </div>

      <!-- 出題モード・対象ステータス -->
      <div class="mb-5">
        <label class="block text-xs font-semibold text-slate-500 dark:text-slate-400 mb-2">出題対象</label>
        <div class="space-y-2">
          <label class="flex items-start gap-3 p-3 rounded-2xl border border-slate-200 dark:border-slate-700 cursor-pointer hover:bg-slate-50 dark:hover:bg-slate-800/60 transition">
            <input type="radio" name="quizFilterMode" value="smart" class="mt-1 accent-indigo-600" checked />
            <div>
              <div class="text-sm font-bold">おまかせ（忘却曲線・重み付け）</div>
              <div class="text-xs text-slate-500 dark:text-slate-400">× ＞ △ ＞ 未学習を優先し、〇は復習時期が来た単語だけ出題します。</div>
            </div>
          </label>
          <label class="flex items-start gap-3 p-3 rounded-2xl border border-slate-200 dark:border-slate-700 cursor-pointer hover:bg-slate-50 dark:hover:bg-slate-800/60 transition">
            <input type="radio" name="quizFilterMode" value="custom" class="mt-1 accent-indigo-600" />
            <div class="w-full">
              <div class="text-sm font-bold mb-2">ステータスを指定して出題</div>
              <div class="flex flex-wrap gap-2" id="quizStatusCheckboxes">
                <label class="inline-flex items-center gap-1.5 px-2.5 py-1.5 rounded-xl bg-slate-100 dark:bg-slate-800 text-xs font-semibold cursor-pointer">
                  <input type="checkbox" value="unseen" class="quiz-status-cb accent-slate-600" checked /> 未学習
                </label>
                <label class="inline-flex items-center gap-1.5 px-2.5 py-1.5 rounded-xl bg-rose-100 dark:bg-rose-950/60 text-rose-700 dark:text-rose-300 text-xs font-semibold cursor-pointer">
                  <input type="checkbox" value="x" class="quiz-status-cb accent-rose-600" checked /> × 分からない
                </label>
                <label class="inline-flex items-center gap-1.5 px-2.5 py-1.5 rounded-xl bg-amber-100 dark:bg-amber-950/60 text-amber-700 dark:text-amber-300 text-xs font-semibold cursor-pointer">
                  <input type="checkbox" value="tri" class="quiz-status-cb accent-amber-600" checked /> △ 惜しい
                </label>
                <label class="inline-flex items-center gap-1.5 px-2.5 py-1.5 rounded-xl bg-emerald-100 dark:bg-emerald-950/60 text-emerald-700 dark:text-emerald-300 text-xs font-semibold cursor-pointer">
                  <input type="checkbox" value="maru" class="quiz-status-cb accent-emerald-600" /> 〇 完璧
                </label>
              </div>
            </div>
          </label>
        </div>
      </div>

      <!-- 表面フレーズ表示設定 -->
      <div class="mb-6 flex items-center justify-between p-3 rounded-2xl bg-slate-100 dark:bg-slate-800/70">
        <div>
          <div class="text-sm font-semibold">表面にも英語フレーズを表示</div>
          <div class="text-xs text-slate-500 dark:text-slate-400">OFFにすると単語の瞬発力を鍛えられます</div>
        </div>
        <input id="showFrontPhraseToggle" type="checkbox" class="w-5 h-5 accent-indigo-600 cursor-pointer" />
      </div>

      <button id="startQuizConfirmBtn" class="w-full py-3.5 rounded-2xl bg-indigo-600 hover:bg-indigo-500 active:scale-[0.99] text-white font-bold text-base shadow-md transition">
        クイズを開始する
      </button>
    </div>
  </div>

  <!-- 汎用確認モーダル（confirm()の代替） -->
  <div id="confirmModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/60 backdrop-blur-xs p-4">
    <div class="bg-white dark:bg-slate-900 w-full max-w-sm rounded-3xl p-5 shadow-2xl border border-slate-200 dark:border-slate-800">
      <h3 id="confirmModalTitle" class="text-base font-bold mb-2">確認</h3>
      <p id="confirmModalMessage" class="text-sm text-slate-600 dark:text-slate-300 mb-5"></p>
      <div class="flex gap-2 justify-end">
        <button id="confirmCancelBtn" class="px-4 py-2 rounded-xl text-sm font-semibold bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-200">キャンセル</button>
        <button id="confirmOkBtn" class="px-4 py-2 rounded-xl text-sm font-semibold bg-rose-600 text-white">実行する</button>
      </div>
    </div>
  </div>

  <!-- 単語編集モーダル -->
  <div id="editWordModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/60 backdrop-blur-xs p-4">
    <div class="bg-white dark:bg-slate-900 w-full max-w-md rounded-3xl p-5 shadow-2xl border border-slate-200 dark:border-slate-800 max-h-[90vh] overflow-y-auto">
      <div class="flex items-center justify-between mb-4">
        <h3 class="text-base font-bold">単語を編集</h3>
        <button onclick="closeEditWordModal()" class="p-1.5 rounded-lg text-slate-400 hover:bg-slate-100 dark:hover:bg-slate-800">✕</button>
      </div>
      <form id="editWordForm" class="space-y-3">
        <input type="hidden" id="editWordId" />
        <div>
          <label class="block text-xs font-semibold text-slate-500 mb-1">英単語 *</label>
          <input id="editWordEn" type="text" required class="w-full px-3 py-2 rounded-xl border border-slate-300 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 text-sm" />
        </div>
        <div class="grid grid-cols-3 gap-2">
          <div>
            <label class="block text-xs font-semibold text-slate-500 mb-1">品詞</label>
            <select id="editWordPos" class="w-full px-3 py-2 rounded-xl border border-slate-300 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 text-sm">
              <option value="名">名</option>
              <option value="動">動</option>
              <option value="形">形</option>
              <option value="副">副</option>
              <option value="他">他</option>
            </select>
          </div>
          <div class="col-span-2">
            <label class="block text-xs font-semibold text-slate-500 mb-1">日本語訳 *</label>
            <input id="editWordJa" type="text" required class="w-full px-3 py-2 rounded-xl border border-slate-300 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 text-sm" />
          </div>
        </div>
        <div>
          <label class="block text-xs font-semibold text-slate-500 mb-1">英語フレーズ（任意）</label>
          <input id="editWordPhraseEn" type="text" class="w-full px-3 py-2 rounded-xl border border-slate-300 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 text-sm" />
        </div>
        <div>
          <label class="block text-xs font-semibold text-slate-500 mb-1">フレーズ日本語訳（任意）</label>
          <input id="editWordPhraseJa" type="text" class="w-full px-3 py-2 rounded-xl border border-slate-300 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 text-sm" />
        </div>
        <div class="flex justify-end gap-2 pt-2">
          <button type="button" onclick="closeEditWordModal()" class="px-4 py-2 rounded-xl text-sm font-semibold bg-slate-100 dark:bg-slate-800">キャンセル</button>
          <button type="submit" class="px-4 py-2 rounded-xl text-sm font-semibold bg-indigo-600 text-white">保存する</button>
        </div>
      </form>
    </div>
  </div>

  <!-- トースト通知 -->
  <div id="toast" class="fixed bottom-5 left-1/2 -translate-x-1/2 z-50 px-4 py-2.5 rounded-2xl bg-slate-900 dark:bg-white text-white dark:text-slate-900 text-xs sm:text-sm font-semibold shadow-xl opacity-0 pointer-events-none transition-opacity duration-200"></div>

  <script>
    // =========================================================================
    // 1. 内蔵TOEIC頻出500語データ（5ユニット × 各100語、重複なし・完全実在）
    // 形式: word|pos|meaning|phraseEn|phraseJa
    // =========================================================================
    const BUILTIN_UNITS = [
      { id: 'u1', name: 'Unit 1：〜600点 基礎ビジネス', level: '〜600点', desc: 'TOEICの土台となる必須ビジネス語彙（100語）' },
      { id: 'u2', name: 'Unit 2：650点 実務・オフィス', level: '650点', desc: '会議・連絡・出張・日常業務の頻出語（100語）' },
      { id: 'u3', name: 'Unit 3：730点 標準ビジネス', level: '730点', desc: '契約・人事・物流・財務・マーケティング（100語）' },
      { id: 'u4', name: 'Unit 4：800点 実践・言い換え', level: '800点', desc: 'Part 5/6/7でスコアを伸ばす抽象語・言い換え（100語）' },
      { id: 'u5', name: 'Unit 5：800点超 高難度語彙', level: '800点超', desc: '800点確実突破〜850点以上を狙う重要語（100語）' },
    ];

    const RAW_WORD_DATA = {
      u1: `
conference|名|会議|attend a conference|会議に出席する
invoice|名|請求書|issue an invoice|請求書を発行する
schedule|名|予定、スケジュール|ahead of schedule|予定より早く
confirm|動|確認する|confirm a reservation|予約を確認する
available|形|利用可能な、都合がつく|be available for a meeting|会議に出席できる
department|名|部署、部門|the sales department|営業部
employee|名|従業員|a full-time employee|正社員
manager|名|部長、責任者|report to the manager|部長に報告する
client|名|顧客、取引先|meet with a client|顧客と面談する
contract|名|契約、契約書|sign a contract|契約書に署名する
document|名|書類、文書|review the document|書類を確認する
project|名|事業、プロジェクト|lead a new project|新プロジェクトを率いる
deadline|名|締め切り|meet the deadline|締め切りに間に合う
budget|名|予算|within the budget|予算内で
payment|名|支払い|make a payment|支払いをする
receipt|名|領収書|keep the receipt|領収書を保管する
refund|名|返金|request a full refund|全額返金を求める
discount|名|割引|offer a 20% discount|20%割引を提供する
delivery|名|配達、納品|free delivery service|無料配達サービス
shipment|名|発送、積み荷|track a shipment|発送物を追跡する
warehouse|名|倉庫|store goods in a warehouse|倉庫に商品を保管する
factory|名|工場|visit the main factory|主工場を視察する
equipment|名|機器、設備|office equipment|事務機器
facility|名|施設|a modern fitness facility|最新のフィットネス施設
location|名|場所、立地|a convenient location|便利な立地
branch|名|支店、支社|open a new branch|新支店を開設する
headquarters|名|本社|company headquarters|会社の本社
colleague|名|同僚|discuss with colleagues|同僚と話し合う
supervisor|名|上司、監督者|ask my supervisor|上司に尋ねる
applicant|名|応募者|interview an applicant|応募者を面接する
resume|名|履歴書|submit a resume|履歴書を提出する
position|名|職位、ポジション|apply for a position|職に応募する
salary|名|給料|an annual salary|年収
benefit|名|福利厚生、利益|employee benefits|従業員の福利厚生
training|名|研修、訓練|attend a training session|研修会に参加する
seminar|名|セミナー、講習会|host a seminar|セミナーを主催する
presentation|名|発表、プレゼン|give a presentation|プレゼンを行う
agenda|名|議題|the first item on the agenda|最初の議題
memo|名|社内メモ、連絡文書|send a memo to staff|社員にメモを送る
notice|名|通知、お知らせ|until further notice|追って通知があるまで
announcement|名|発表、アナウンス|make an announcement|発表を行う
request|名|依頼、要請|submit a request|依頼を提出する
inquiry|名|問い合わせ|respond to an inquiry|問い合わせに回答する
response|名|返答、対応|a prompt response|迅速な返答
feedback|名|意見、フィードバック|provide useful feedback|有益な意見を提供する
survey|名|調査、アンケート|complete a customer survey|顧客アンケートに回答する
policy|名|方針、規定|company policy|会社の方針
procedure|名|手続き、手順|follow the procedure|手順に従う
regulation|名|規則、規制|safety regulations|安全規則
guideline|名|指針、ガイドライン|follow the guidelines|指針に従う
approve|動|承認する|approve the proposal|提案を承認する
cancel|動|取り消す|cancel an appointment|予約を取り消す
postpone|動|延期する|postpone the meeting|会議を延期する
reschedule|動|予定を変更する|reschedule the flight|フライトの予定を変更する
arrange|動|手配する|arrange transportation|交通手段を手配する
reserve|動|予約する|reserve a conference room|会議室を予約する
register|動|登録する|register online|オンラインで登録する
submit|動|提出する|submit a report|報告書を提出する
attach|動|添付する|attach a file|ファイルを添付する
forward|動|転送する|forward an e-mail|メールを転送する
inform|動|知らせる|inform clients of the change|顧客に変更を知らせる
notify|動|通知する|notify us in advance|事前に私たちに通知する
remind|動|思い出させる、念押しする|remind staff of the deadline|社員に締め切りを念押しする
recommend|動|勧める、推薦する|recommend a hotel|ホテルを勧める
suggest|動|提案する|suggest an alternative|代替案を提案する
require|動|必要とする、要求する|require a signature|署名を必要とする
provide|動|提供する|provide customer support|顧客サポートを提供する
offer|動|提供する、申し出る|offer a discount|割引を提供する
purchase|動|購入する|purchase office supplies|事務用品を購入する
order|動|注文する|order a replacement part|交換部品を注文する
supply|動|供給する|supply raw materials|原材料を供給する
deliver|動|配達する|deliver on time|時間通りに配達する
ship|動|発送する|ship the package|荷物を発送する
repair|動|修理する|repair the copy machine|コピー機を修理する
replace|動|交換する、取り替える|replace the broken part|壊れた部品を交換する
install|動|設置する、インストールする|install new software|新しいソフトを入れる
maintain|動|維持する、保守する|maintain high quality|高品質を維持する
inspect|動|検査する|inspect the facility|施設を検査する
update|動|更新する|update the database|データベースを更新する
improve|動|改善する|improve efficiency|効率を改善する
increase|動|増加する、増やす|increase annual sales|年間売上を増やす
reduce|動|減らす、削減する|reduce operating costs|運営費を削減する
expand|動|拡大する|expand our business|事業を拡大する
promote|動|昇進させる、販促する|promote a new product|新製品を宣伝する
hire|動|雇う|hire additional staff|追加スタッフを雇う
retire|動|退職する|retire next month|来月退職する
annual|形|年次の、毎年の|an annual report|年次報告書
monthly|形|毎月の|a monthly subscription|月額定期購読
recent|形|最近の|a recent survey|最近の調査
current|形|現在の|the current address|現住所
previous|形|以前の、前の|my previous job|前職
additional|形|追加の|at no additional cost|追加料金なしで
necessary|形|必要な|take necessary steps|必要な措置を講じる
urgent|形|緊急の|an urgent matter|緊急の用件
local|形|地元の|a local restaurant|地元のレストラン
international|形|国際的な|an international flight|国際線
directly|副|直接に|contact me directly|私に直接連絡する
immediately|副|直ちに|respond immediately|直ちに返答する
recently|副|最近|recently renovated|最近改装された
currently|副|現在|currently unavailable|現在利用できない
      `,
      u2: `
itinerary|名|旅程表|check the travel itinerary|旅程表を確認する
brochure|名|パンフレット|a travel brochure|旅行パンフレット
catalog|名|カタログ|an online catalog|オンラインカタログ
inventory|名|在庫|check the inventory|在庫を確認する
merchandise|名|商品|display merchandise|商品を陳列する
warranty|名|保証、保証書|a two-year warranty|2年保証
estimate|名|見積もり|request a cost estimate|費用の見積もりを依頼する
quotation|名|見積書|send a price quotation|見積書を送る
proposal|名|提案、企画書|review the proposal|提案書を検討する
draft|名|下書き、草案|the first draft|最初の下書き
revision|名|改訂、修正|make minor revisions|小幅な修正を加える
manual|名|説明書、マニュアル|read the user manual|取扱説明書を読む
directory|名|名簿、案内板|the company directory|社内名簿
bulletin|名|掲示、会報|a bulletin board|掲示板
newsletter|名|会報、ニュースレター|subscribe to a newsletter|ニュースレターを購読する
subscription|名|定期購読|renew a subscription|定期購読を更新する
membership|名|会員資格|a gym membership|ジムの会員資格
admission|名|入場、入場料|free admission|入場無料
exhibition|名|展示会|attend an exhibition|展示会に参加する
venue|名|会場|book a wedding venue|結婚式場を予約する
banquet|名|宴会、晩餐会|a formal banquet|公式の晩餐会
refreshment|名|軽食、飲み物|light refreshments|軽い飲食物
accommodation|名|宿泊施設|book accommodations|宿泊施設を予約する
departure|名|出発|the departure gate|出発ゲート
arrival|名|到着|upon arrival|到着次第
commute|動|通勤する|commute by train|電車で通勤する
transfer|動|異動する、乗り換える|transfer to another branch|別支店に異動する
relocate|動|移転する|relocate the headquarters|本社を移転する
renovate|動|改装する|renovate the lobby|ロビーを改装する
construct|動|建設する|construct a new bridge|新しい橋を建設する
establish|動|設立する|establish a branch office|支店を設立する
launch|動|発売する、開始する|launch a new campaign|新キャンペーンを開始する
manufacture|動|製造する|manufacture electronics|電子機器を製造する
distribute|動|配布する、流通させる|distribute handouts|配布資料を配る
assemble|動|組み立てる、集まる|assemble the furniture|家具を組み立てる
operate|動|操作する、運営する|operate heavy machinery|重機を操作する
assist|動|手伝う、支援する|assist customers|顧客に対応する
cooperate|動|協力する|cooperate with partners|パートナーと協力する
collaborate|動|共同作業する|collaborate on a project|プロジェクトで協業する
coordinate|動|調整する|coordinate the schedule|日程を調整する
supervise|動|監督する|supervise a team of ten|10人のチームを監督する
evaluate|動|評価する|evaluate job performance|勤務成績を評価する
examine|動|調査する、診察する|examine the data closely|データを精査する
verify|動|確認する、検証する|verify your identity|本人確認をする
clarify|動|明確にする|clarify the details|詳細を明確にする
specify|動|明記する、指定する|specify the delivery date|配達日を指定する
indicate|動|示す|indicate your preference|希望を示す
mention|動|言及する|as mentioned earlier|先ほど述べたように
summarize|動|要約する|summarize the main points|要点を要約する
emphasize|動|強調する|emphasize safety|安全を強調する
apologize|動|謝罪する|apologize for the delay|遅延を謝罪する
complain|動|苦情を言う|complain about the noise|騒音について苦情を言う
resolve|動|解決する|resolve the issue quickly|問題を迅速に解決する
handle|動|扱う、対処する|handle customer complaints|顧客の苦情に対処する
manage|動|管理する、どうにか〜する|manage a busy office|忙しいオフィスを管理する
accomplish|動|達成する|accomplish our goals|目標を達成する
achieve|動|達成する|achieve high results|高い成果を上げる
obtain|動|得る、入手する|obtain permission|許可を得る
acquire|動|習得する、買収する|acquire new skills|新しいスキルを習得する
retain|動|保持する、維持する|retain loyal customers|常連客を維持する
participate|動|参加する|participate in a workshop|ワークショップに参加する
contribute|動|貢献する、寄付する|contribute to the team|チームに貢献する
hesitate|動|ためらう|do not hesitate to ask|遠慮なく尋ねてください
appreciate|動|感謝する、高く評価する|appreciate your patience|お待ちいただきありがとうございます
encourage|動|奨励する、励ます|encourage innovation|革新を奨励する
ensure|動|確実にする|ensure customer satisfaction|顧客満足を確実にする
prevent|動|防ぐ|prevent accidents|事故を防ぐ
avoid|動|避ける|avoid heavy traffic|激しい渋滞を避ける
delay|動|遅らせる|delay the departure|出発を遅らせる
extend|動|延長する|extend the deadline|締め切りを延長する
renew|動|更新する|renew a contract|契約を更新する
expired|形|期限切れの|an expired coupon|期限切れのクーポン
valid|形|有効な|a valid passport|有効なパスポート
eligible|形|資格がある|be eligible for a discount|割引の対象である
qualified|形|資格のある、適任の|a qualified candidate|適任の候補者
experienced|形|経験豊富な|an experienced engineer|経験豊富な技術者
efficient|形|効率的な|an efficient system|効率的なシステム
effective|形|効果的な|an effective strategy|効果的な戦略
reliable|形|信頼できる|a reliable supplier|信頼できる供給業者
convenient|形|便利な|a convenient time|都合の良い時間
suitable|形|適した|suitable for beginners|初心者に適した
appropriate|形|適切な|appropriate attire|適切な服装
accurate|形|正確な|accurate information|正確な情報
detailed|形|詳細な|a detailed description|詳細な説明
brief|形|簡潔な、短時間の|a brief overview|簡単な概要
temporary|形|一時的な|a temporary position|一時的な職
permanent|形|恒久的な、正社員の|a permanent resident|永住者
prompt|形|迅速な|prompt delivery|迅速な配達
frequent|形|頻繁な|frequent business trips|頻繁な出張
regular|形|定期的な、通常の|regular maintenance|定期メンテナンス
strict|形|厳しい|strict security rules|厳しい保安規定
entire|形|全体の|the entire building|建物全体
approximate|形|おおよその|the approximate cost|おおよその費用
promptly|副|迅速に|reply promptly|迅速に返信する
shortly|副|まもなく|arrive shortly|まもなく到着する
approximately|副|およそ|approximately two hours|およそ2時間
frequently|副|頻繁に|frequently asked questions|よくある質問
regularly|副|定期的に|update regularly|定期的に更新する
temporarily|副|一時的に|temporarily closed|一時休業中
especially|副|特に|especially important|特に重要
      `,
      u3: `
revenue|名|収益、歳入|annual revenue|年間収益
profit|名|利益|net profit|純利益
expense|名|費用、経費|travel expenses|出張費
expenditure|名|支出|cut public expenditure|公的支出を削減する
quarter|名|四半期|the third quarter|第3四半期
fiscal|形|会計の、財政の|the fiscal year|会計年度
audit|名|監査|an internal audit|内部監査
accounting|名|会計、経理|the accounting department|経理部
transaction|名|取引|a financial transaction|金融取引
investment|名|投資|a profitable investment|利益の出る投資
shareholder|名|株主|a shareholders' meeting|株主総会
merger|名|合併|a corporate merger|企業合併
subsidiary|名|子会社|a wholly owned subsidiary|完全子会社
competitor|名|競合他社|our main competitor|当社の主要競合
strategy|名|戦略|a marketing strategy|マーケティング戦略
campaign|名|キャンペーン、運動|an advertising campaign|広告キャンペーン
promotion|名|昇進、販売促進|receive a promotion|昇進する
recruitment|名|採用、募集|staff recruitment|人員採用
candidate|名|候補者|the ideal candidate|理想的な候補者
credential|名|資格、経歴|academic credentials|学歴
compensation|名|報酬、補償|fair compensation|公正な報酬
reimbursement|名|払い戻し、経費精算|expense reimbursement|経費精算
deduction|名|控除、差し引き|a tax deduction|税額控除
obligation|名|義務|a legal obligation|法的義務
compliance|名|法令順守|in compliance with the law|法律を順守して
clause|名|条項|a contract clause|契約条項
negotiation|名|交渉|under negotiation|交渉中
agreement|名|合意、契約|reach an agreement|合意に達する
dispute|名|紛争、論争|settle a dispute|紛争を解決する
penalty|名|罰則、違約金|pay a late penalty|遅延違約金を払う
liability|名|法的責任、負債|limited liability|有限責任
permit|名|許可証|a building permit|建築許可証
patent|名|特許|apply for a patent|特許を出願する
trademark|名|商標|a registered trademark|登録商標
logistics|名|物流|global logistics|国際物流
freight|名|貨物、運賃|air freight|航空貨物
customs|名|税関|clear customs|税関を通過する
tariff|名|関税|import tariffs|輸入関税
shortage|名|不足|a labor shortage|人手不足
surplus|名|余剰、黒字|a trade surplus|貿易黒字
capacity|名|収容能力、生産能力|at full capacity|フル稼働で
productivity|名|生産性|boost productivity|生産性を高める
efficiency|名|効率|improve energy efficiency|エネルギー効率を上げる
defect|名|欠陥|a manufacturing defect|製造上の欠陥
inspection|名|検査|pass a safety inspection|安全検査に合格する
specification|名|仕様|technical specifications|技術仕様
prototype|名|試作品|test a prototype|試作品をテストする
component|名|部品、構成要素|electronic components|電子部品
ingredient|名|原料、材料|natural ingredients|天然原料
vendor|名|販売業者、ベンダー|a local vendor|地元の業者
negotiate|動|交渉する|negotiate a better deal|より良い条件を交渉する
authorize|動|権限を与える、認可する|authorize the payment|支払いを認可する
delegate|動|委任する|delegate tasks to staff|部下に業務を委任する
allocate|動|割り当てる|allocate funds wisely|資金を賢く配分する
implement|動|実施する、実行する|implement a new policy|新方針を実施する
enforce|動|施行する、徹底する|enforce safety rules|安全規則を徹底する
comply|動|従う、順守する|comply with regulations|規制に従う
violate|動|違反する|violate the agreement|契約に違反する
terminate|動|終了させる、解雇する|terminate a contract|契約を打ち切る
suspend|動|一時停止する|suspend service|サービスを一時停止する
resume|動|再開する|resume operations|操業を再開する
accelerate|動|加速させる|accelerate growth|成長を加速させる
streamline|動|効率化する、合理化する|streamline the process|工程を合理化する
optimize|動|最適化する|optimize performance|性能を最適化する
maximize|動|最大化する|maximize profits|利益を最大化する
minimize|動|最小限に抑える|minimize risks|リスクを最小限に抑える
diversify|動|多様化する|diversify our portfolio|ポートフォリオを多様化する
specialize|動|専門とする|specialize in software|ソフトウェアを専門とする
consult|動|相談する|consult a legal expert|法律の専門家に相談する
endorse|動|支持する、推奨する|endorse a product|製品を推奨する
sponsor|動|後援する、スポンサーになる|sponsor a charity event|慈善イベントを後援する
generate|動|生み出す、発生させる|generate revenue|収益を生み出す
yield|動|もたらす、産出する|yield positive results|良い結果をもたらす
exceed|動|超える|exceed expectations|期待を超える
decline|動|減少する、丁重に断る|decline an invitation|招待を断る
fluctuate|動|変動する|prices fluctuate daily|価格は日々変動する
stabilize|動|安定させる|stabilize the market|市場を安定させる
reimburse|動|払い戻す|reimburse travel costs|出張費を精算する
compensate|動|補償する|compensate for the loss|損失を補償する
fund|動|資金を提供する|fund a research project|研究計画に資金を出す
mandatory|形|義務の、必須の|mandatory training|必須研修
optional|形|任意の|an optional feature|任意機能
confidential|形|機密の|confidential information|機密情報
exclusive|形|独占的な、限定の|an exclusive offer|限定オファー
competitive|形|競争力のある|competitive pricing|競争力のある価格設定
profitable|形|利益の出る|a profitable venture|利益の出る事業
affordable|形|手頃な価格の|affordable housing|手頃な住宅
substantial|形|かなりの、実質的な|a substantial increase|大幅な増加
considerable|形|かなりの|a considerable amount|相当な量
moderate|形|適度な、穏健な|a moderate growth rate|緩やかな成長率
steady|形|着実な、安定した|steady progress|着実な進歩
rapid|形|急速な|rapid expansion|急速な拡大
preliminary|形|予備の、事前の|preliminary results|暫定結果
consecutive|形|連続した|three consecutive years|3年連続
tentative|形|仮の、暫定的な|a tentative schedule|仮のスケジュール
urgently|副|緊急に|urgently needed|早急に必要とされる
significantly|副|大幅に、著しく|increase significantly|大幅に増加する
gradually|副|徐々に|gradually improve|徐々に改善する
consistently|副|一貫して|consistently high quality|一貫して高品質
exclusively|副|専ら、独占的に|available exclusively online|オンライン限定で入手可能
      `,
      u4: `
alternative|名|代替案|consider an alternative|代替案を検討する
aspect|名|側面|every aspect of the plan|計画のあらゆる側面
assessment|名|評価、査定|a risk assessment|リスク評価
assumption|名|仮定、前提|based on the assumption|その前提に基づいて
circumstance|名|状況、事情|under the circumstances|このような状況下で
consequence|名|結果、影響|serious consequences|深刻な結果
criterion|名|基準（複: criteria）|meet the criteria|基準を満たす
dimension|名|寸法、側面|check the dimensions|寸法を確認する
discrepancy|名|不一致、食い違い|a discrepancy in the figures|数字の食い違い
distinction|名|区別、違い|a clear distinction|明確な区別
emphasis|名|強調、重点|place emphasis on quality|品質に重点を置く
exception|名|例外|without exception|例外なく
extent|名|程度、範囲|to some extent|ある程度まで
factor|名|要因|a key factor|重要な要因
feature|名|特徴、機能|a standout feature|際立った特徴
framework|名|枠組み|a legal framework|法的枠組み
impact|名|影響|a positive impact|良い影響
incentive|名|動機付け、報奨金|a financial incentive|金銭的インセンティブ
initiative|名|新たな取り組み、主導権|a green initiative|環境への取り組み
insight|名|洞察、見識|valuable insights|貴重な洞察
measure|名|対策、措置|take preventive measures|予防措置を講じる
objective|名|目標、目的|our primary objective|当社の主目的
obstacle|名|障害|overcome an obstacle|障害を乗り越える
outcome|名|結果、成果|a favorable outcome|好ましい結果
overview|名|概要|a brief overview|簡単な概要
perspective|名|視点、見方|a global perspective|国際的な視点
phenomenon|名|現象|a growing phenomenon|拡大する現象
portion|名|一部分|a large portion of the budget|予算の大部分
priority|名|優先事項|our top priority|最優先事項
prospect|名|見込み、見通し|career prospects|キャリアの見通し
reputation|名|評判|a solid reputation|確固たる評判
scope|名|範囲、領域|the scope of the project|プロジェクトの範囲
sector|名|部門、分野|the manufacturing sector|製造部門
sequence|名|連続、順序|in chronological sequence|時系列順に
shift|名|変化、交代勤務|a shift in demand|需要の変化
status|名|状況、地位|check the order status|注文状況を確認する
trend|名|傾向、トレンド|the latest market trend|最新の市場動向
transition|名|移行、移り変わり|a smooth transition|円滑な移行
acknowledge|動|認める、受領を知らせる|acknowledge receipt|受領を確認する
adapt|動|適応させる|adapt to new technology|新技術に適応する
address|動|対処する、演説する|address the concern|懸念に対処する
anticipate|動|予期する、見込む|anticipate high demand|高い需要を見込む
assess|動|評価する|assess the situation|状況を評価する
assign|動|割り当てる、任命する|assign a task|仕事を割り当てる
assume|動|引き受ける、仮定する|assume responsibility|責任を引き受ける
attribute|動|〜のせいにする、帰する|attribute success to teamwork|成功をチームワークに帰する
commence|動|開始する|commence operations|操業を開始する
comprehend|動|理解する|comprehend complex data|複雑なデータを理解する
conclude|動|結論づける、終える|conclude the meeting|会議を締めくくる
conduct|動|実施する|conduct a survey|調査を実施する
substantiate|動|裏付ける、実証する|substantiate the findings|調査結果を裏付ける
consolidate|動|統合する、強化する|consolidate two offices|2つのオフィスを統合する
convey|動|伝える|convey a clear message|明確なメッセージを伝える
demonstrate|動|実証する、実演する|demonstrate the new device|新機器を実演する
derive|動|得る、由来する|derive benefits from|〜から利益を得る
designate|動|指定する、任命する|designate a project leader|プロジェクトリーダーを指名する
determine|動|決定する、突き止める|determine the cause|原因を突き止める
diminish|動|減少する、弱める|diminish in value|価値が下がる
eliminate|動|排除する|eliminate unnecessary steps|不要な手順を省く
emerge|動|現れる、台頭する|emerge as a leader|リーダーとして台頭する
enhance|動|高める、向上させる|enhance user experience|顧客体験を高める
surpass|動|上回る、しのぐ|surpass the sales target|売上目標を上回る
facilitate|動|促進する、容易にする|facilitate communication|意思疎通を円滑にする
foster|動|育成する、促進する|foster a positive culture|前向きな文化を育む
highlight|動|強調する|highlight key achievements|主な成果を強調する
identify|動|特定する|identify potential risks|潜在的リスクを特定する
incorporate|動|組み込む、取り入れる|incorporate user feedback|利用者の声を取り入れる
initiate|動|始める|initiate a discussion|議論を開始する
integrate|動|統合する|integrate the two systems|2つのシステムを統合する
interpret|動|解釈する、通訳する|interpret the results|結果を解釈する
justify|動|正当化する|justify the high cost|高コストを正当化する
modify|動|修正する、変更する|modify the original plan|当初の計画を修正する
monitor|動|監視する、経過を見る|monitor progress closely|進捗を綿密に監視する
oversee|動|監督する|oversee daily operations|日常業務を監督する
pursue|動|追求する|pursue a new career|新しいキャリアを追求する
reflect|動|反映する|reflect market trends|市場動向を反映する
reinforce|動|強化する|reinforce the brand image|ブランドイメージを強化する
reveal|動|明らかにする|reveal surprising facts|驚くべき事実を明かす
revise|動|見直す、改訂する|revise the budget|予算を見直す
seek|動|求める、探す|seek professional advice|専門家の助言を求める
sustain|動|維持する、持続させる|sustain steady growth|着実な成長を持続する
transform|動|一変させる|transform the industry|業界を一変させる
utilize|動|活用する|utilize available resources|利用可能な資源を活用する
abundant|形|豊富な|abundant natural resources|豊富な天然資源
adequate|形|十分な、適切な|adequate funding|十分な資金
adjacent|形|隣接した|adjacent to the station|駅に隣接した
adverse|形|不利な、悪影響の|adverse weather conditions|悪天候
comprehensive|形|包括的な|a comprehensive guide|包括的なガイド
crucial|形|極めて重要な|a crucial decision|極めて重要な決定
diverse|形|多様な|a diverse workforce|多様な労働力
equivalent|形|同等の|an equivalent amount|同等の金額
feasible|形|実行可能な|a feasible solution|実行可能な解決策
inevitable|形|避けられない|an inevitable delay|避けられない遅延
innovative|形|革新的な|an innovative approach|革新的な手法
prominent|形|著名な、目立つ|a prominent figure|著名な人物
relevant|形|関連のある|relevant work experience|関連する職務経験
simultaneous|形|同時の|simultaneous translation|同時通訳
versatile|形|多目的な、多才な|a versatile tool|多目的ツール
virtually|副|事実上、ほとんど|virtually identical|事実上同一
respectively|副|それぞれ|10% and 20%, respectively|それぞれ10%と20%
      `,
      u5: `
acclaim|名|称賛|critical acclaim|批評家の称賛
affiliate|名|提携会社、関連会社|a regional affiliate|地域の関連会社
alleviate|動|軽減する、和らげる|alleviate traffic congestion|交通渋滞を緩和する
ambiguous|形|曖昧な|an ambiguous statement|曖昧な発言
amendment|名|修正、改正|a constitutional amendment|規約の改正
amicable|形|友好的な|an amicable settlement|友好的な和解
apparatus|名|装置、器具|laboratory apparatus|実験装置
arbitrary|形|恣意的な、任意の|an arbitrary decision|恣意的な決定
arduous|形|骨の折れる|an arduous task|骨の折れる作業
articulate|動|明確に述べる|articulate a clear vision|明確なビジョンを語る
ascertain|動|確かめる、突き止める|ascertain the exact cause|正確な原因を突き止める
stringent|形|厳格な|stringent quality standards|厳格な品質基準
bolster|動|強化する、支える|bolster investor confidence|投資家の信頼を強化する
breach|名|違反、不履行|a breach of contract|契約違反
candid|形|率直な|a candid opinion|率直な意見
catalyst|名|触媒、きっかけ|a catalyst for change|変革のきっかけ
cautious|形|慎重な|take a cautious approach|慎重な姿勢をとる
circumvent|動|回避する、迂回する|circumvent the problem|問題を回避する
cohesive|形|結束力のある|a cohesive team|結束力のあるチーム
coincide|動|同時に起こる、一致する|coincide with the holiday|祝日と重なる
commemorate|動|記念する|commemorate the anniversary|記念日を祝う
commend|動|称賛する|commend staff for hard work|社員の努力を称賛する
compatible|形|互換性のある|compatible with all devices|全機器と互換性がある
compelling|形|説得力のある|a compelling argument|説得力のある議論
complimentary|形|無料の、敬意を表す|complimentary breakfast|無料朝食
concede|動|認める、譲歩する|concede a point|一点を譲歩する
concise|形|簡潔な|a concise summary|簡潔な要約
conducive|形|〜に役立つ、良い影響を与える|conducive to productivity|生産性に良い影響を与える
confer|動|協議する、授与する|confer with colleagues|同僚と協議する
consensus|名|合意、総意|reach a broad consensus|幅広い合意に達する
contend|動|主張する、対処する|contend with fierce rivalry|激しい競争に対処する
contingency|名|不測の事態|a contingency plan|緊急時対応計画
corroborate|動|裏付ける|corroborate the report|報告を裏付ける
culminate|動|最高潮に達する、〜に終わる|culminate in a major deal|大型契約に結実する
curtail|動|削減する、切り詰める|curtail unnecessary spending|不要な支出を切り詰める
daunting|形|気力をくじくような、手強い|a daunting challenge|手強い課題
deem|動|みなす|deem it necessary|それが必要とみなす
defer|動|延期する、従う|defer the decision|決定を先延ばしにする
deficit|名|赤字、不足|a budget deficit|財政赤字
deplete|動|枯渇させる|deplete natural resources|天然資源を枯渇させる
detrimental|形|有害な、不利益な|detrimental to health|健康に有害な
devoid|形|〜を欠いている|devoid of detail|詳細を欠いている
diligent|形|勤勉な|a diligent worker|勤勉な労働者
disclose|動|開示する、公表する|disclose financial data|財務データを開示する
discretion|名|裁量、慎重さ|at your own discretion|ご自身の裁量で
disseminate|動|広める、普及させる|disseminate information|情報を普及させる
divert|動|そらす、転用する|divert funds to R&D|資金を研究開発に転用する
drastic|形|抜本的な、思い切った|take drastic measures|抜本的な措置を講じる
elicit|動|引き出す|elicit a positive response|前向きな反応を引き出す
embark|動|乗り出す、着手する|embark on a new venture|新事業に乗り出す
eminent|形|著名な、傑出した|an eminent scholar|著名な学者
encompass|動|包含する、取り囲む|encompass all aspects|あらゆる側面を包含する
endeavor|名|努力、試み|a collaborative endeavor|共同の取り組み
entail|動|伴う、必要とする|entail significant risk|大きなリスクを伴う
ephemeral|形|短命な、一時的な|ephemeral market trends|一時的な市場動向
erratic|形|不規則な、不安定な|erratic price movements|不安定な価格変動
escalate|動|段階的に拡大する|escalate rapidly|急速にエスカレートする
exemplary|形|模範的な|exemplary customer service|模範的な顧客対応
exempt|形|免除された|be exempt from tax|税を免除される
exhaustive|形|徹底的な、網羅的な|an exhaustive investigation|徹底的な調査
expedite|動|促進する、早める|expedite the approval process|承認手続きを早める
explicit|形|明確な、明示的な|explicit instructions|明確な指示
extravagant|形|浪費的な、法外な|extravagant spending|法外な支出
flaw|名|欠陥、不備|a minor flaw in the design|設計の小さな欠陥
forfeit|動|没収される、失う|forfeit the deposit|保証金を失う
formidable|形|手強い、恐るべき|a formidable competitor|手強い競合相手
forthcoming|形|今度の、率直な|the forthcoming release|今度のリリース
frugal|形|質素な、倹約的な|frugal management|堅実な経営
futile|形|無駄な、無益な|a futile attempt|無駄な試み
hamper|動|妨げる|hamper economic recovery|景気回復を妨げる
hinder|動|妨げる、遅らせる|hinder progress|進歩を妨げる
imminent|形|差し迫った|an imminent launch|間近に迫った発売
impartial|形|公平な、偏らない|an impartial review|公平な審査
impede|動|妨害する|impede the workflow|業務の流れを妨げる
imperative|形|不可欠な、緊急の|it is imperative to act|行動することが不可欠だ
implicit|形|暗黙の|an implicit agreement|暗黙の了解
incur|動|（費用・損失を）被る|incur additional charges|追加料金が発生する
indispensable|形|不可欠な|an indispensable asset|不可欠な資産
induce|動|誘発する、促す|induce customers to buy|顧客の購買を促す
inflict|動|（損害を）与える|inflict heavy losses|多大な損失を与える
ingenious|形|独創的な、巧妙な|an ingenious solution|巧妙な解決策
inherent|形|固有の、本来の|inherent risks|固有のリスク
intact|形|無傷の、そのままの|remain completely intact|完全に無傷のままである
intricate|形|複雑な、入り組んだ|an intricate design|精巧なデザイン
jeopardize|動|危険にさらす|jeopardize the deal|取引を危険にさらす
lucrative|形|儲かる、有利な|a lucrative market|収益性の高い市場
meticulous|形|細心の、几帳面な|meticulous attention to detail|細部への細心の注意
mitigate|動|緩和する、軽減する|mitigate financial risk|財務リスクを軽減する
obsolete|形|時代遅れの、廃れた|obsolete technology|時代遅れの技術
perpetual|形|永続的な|a perpetual license|永続ライセンス
plausible|形|もっともらしい|a plausible explanation|もっともらしい説明
pragmatic|形|実用的な、現実的な|a pragmatic approach|現実的なアプローチ
preclude|動|妨げる、排除する|preclude any possibility|あらゆる可能性を排除する
prevail|動|普及している、打ち勝つ|prevail over competitors|競合に打ち勝つ
proficient|形|熟達した|proficient in English|英語に堪能な
prohibit|動|禁止する|prohibit unauthorized access|不正アクセスを禁止する
proliferate|動|急増する|startups proliferate|スタートアップが急増する
prudent|形|慎重な、賢明な|a prudent investment|賢明な投資
redundant|形|余分な、重複した|eliminate redundant tasks|重複業務を排除する
resilient|形|回復力のある、強靭な|a resilient economy|強靭な経済
      `
    };

    // 内蔵単語データをパースして配列化
    function buildBuiltinWords() {
      const words = [];
      let globalIdx = 1;
      for (const unitId of Object.keys(RAW_WORD_DATA)) {
        const lines = RAW_WORD_DATA[unitId].trim().split('\n').map(l => l.trim()).filter(Boolean);
        lines.forEach((line, idx) => {
          const [word, pos, meaning, phraseEn, phraseJa] = line.split('|');
          words.push({
            id: `${unitId}_${idx + 1}`,
            unitId,
            word: (word || '').trim(),
            pos: (pos || '他').trim(),
            meaning: (meaning || '').trim(),
            phraseEn: (phraseEn || '').trim(),
            phraseJa: (phraseJa || '').trim(),
            isCustom: false,
          });
          globalIdx++;
        });
      }
      return words;
    }

    const BUILTIN_WORDS = buildBuiltinWords();

    // =========================================================================
    // 2. アプリ状態管理 & localStorage 永続化
    // =========================================================================
    const STORAGE_KEY = 'toeic_selfjudge_v1';

    const DEFAULT_STATE = {
      theme: 'light', // 'light' | 'dark'
      // progress[wordId] = { status: 'unseen'|'x'|'tri'|'maru', streak: 0, lastReviewedAt: ms, nextReviewAt: ms }
      progress: {},
      customUnits: [], // [{ id: 'cu_1', name: 'マイ単語帳', level: 'カスタム', desc: '' }]
      customWords: [], // [{ id: 'cw_1', unitId: 'u1'|'cu_1', word, pos, meaning, phraseEn, phraseJa, isCustom: true }]
      editedBuiltins: {}, // { [wordId]: { word, pos, meaning, phraseEn, phraseJa } }
      deletedBuiltins: [], // [wordId]
      settings: {
        quizCount: 10,
        showFrontPhrase: false,
      },
      stats: {
        dailyCounts: {}, // { 'YYYY-MM-DD': count }
      },
    };

    let state = loadState();

    function loadState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (!raw) return structuredClone(DEFAULT_STATE);
        const parsed = JSON.parse(raw);
        return {
          ...structuredClone(DEFAULT_STATE),
          ...parsed,
          settings: { ...DEFAULT_STATE.settings, ...(parsed.settings || {}) },
          stats: { ...DEFAULT_STATE.stats, ...(parsed.stats || {}) },
        };
      } catch (e) {
        console.error('Failed to load state:', e);
        return structuredClone(DEFAULT_STATE);
      }
    }

    function saveState() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
      } catch (e) {
        showToast('保存に失敗しました（ストレージ容量を確認してください）');
      }
    }

    // 全ユニット取得
    function getAllUnits() {
      return [...BUILTIN_UNITS, ...state.customUnits];
    }

    // 全単語取得（編集・削除を反映）
    function getAllWords() {
      const deletedSet = new Set(state.deletedBuiltins || []);
      const builtins = BUILTIN_WORDS
        .filter(w => !deletedSet.has(w.id))
        .map(w => state.editedBuiltins[w.id] ? { ...w, ...state.editedBuiltins[w.id] } : w);
      return [...builtins, ...(state.customWords || [])];
    }

    function getWordProgress(wordId) {
      return state.progress[wordId] || { status: 'unseen', streak: 0, lastReviewedAt: null, nextReviewAt: null };
    }

    // 今日の日付キー (YYYY-MM-DD)
    function getTodayKey(offsetDays = 0) {
      const d = new Date();
      d.setDate(d.getDate() + offsetDays);
      const y = d.getFullYear();
      const m = String(d.getMonth() + 1).padStart(2, '0');
      const day = String(d.getDate()).padStart(2, '0');
      return `${y}-${m}-${day}`;
    }

    function incrementTodayCount() {
      const key = getTodayKey();
      state.stats.dailyCounts[key] = (state.stats.dailyCounts[key] || 0) + 1;
    }

    function getStreakDays() {
      let streak = 0;
      const counts = state.stats.dailyCounts || {};
      const todayKey = getTodayKey(0);
      let offset = counts[todayKey] > 0 ? 0 : -1;
      while (true) {
        const key = getTodayKey(offset);
        if (counts[key] > 0) {
          streak++;
          offset--;
        } else {
          break;
        }
      }
      return streak;
    }

    // 忘却曲線ベースの評価更新
    const MARU_INTERVAL_DAYS = [1, 3, 7, 14, 30];

    function updateWordStatus(wordId, newStatus, recordActivity = true) {
      const prev = getWordProgress(wordId);
      const now = Date.now();
      let next = { ...prev, status: newStatus, lastReviewedAt: now };

      if (newStatus === 'maru') {
        const nextStreak = prev.status === 'maru' ? prev.streak + 1 : 1;
        const intervalDays = MARU_INTERVAL_DAYS[Math.min(nextStreak - 1, MARU_INTERVAL_DAYS.length - 1)];
        next.streak = nextStreak;
        next.nextReviewAt = now + intervalDays * 24 * 60 * 60 * 1000;
      } else if (newStatus === 'tri' || newStatus === 'x') {
        next.streak = 0;
        next.nextReviewAt = null;
      } else {
        // unseen
        next = { status: 'unseen', streak: 0, lastReviewedAt: null, nextReviewAt: null };
      }

      state.progress[wordId] = next;
      if (recordActivity && newStatus !== 'unseen') {
        incrementTodayCount();
      }
      saveState();
      return prev;
    }

    // =========================================================================
    // 3. UI ヘルパー（テーマ・トースト・品詞バッジ・確認モーダル）
    // =========================================================================
    function applyTheme() {
      const isDark = state.theme === 'dark';
      document.documentElement.classList.toggle('dark', isDark);
      document.getElementById('themeIcon').textContent = isDark ? '☀️' : '🌙';
    }

    document.getElementById('themeToggleBtn').addEventListener('click', () => {
      state.theme = state.theme === 'dark' ? 'light' : 'dark';
      saveState();
      applyTheme();
    });

    let toastTimer = null;
    function showToast(msg) {
      const el = document.getElementById('toast');
      el.textContent = msg;
      el.classList.remove('opacity-0');
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => el.classList.add('opacity-0'), 2400);
    }

    function showConfirm(title, message, onOk) {
      const modal = document.getElementById('confirmModal');
      document.getElementById('confirmModalTitle').textContent = title;
      document.getElementById('confirmModalMessage').textContent = message;
      modal.classList.remove('hidden');
      modal.classList.add('flex');

      const cleanup = () => {
        modal.classList.add('hidden');
        modal.classList.remove('flex');
      };
      document.getElementById('confirmCancelBtn').onclick = cleanup;
      document.getElementById('confirmOkBtn').onclick = () => {
        cleanup();
        onOk();
      };
    }

    function escapeHtml(str) {
      return String(str || '')
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;')
        .replace(/'/g, '&#39;');
    }

    function posBadgeHtml(pos) {
      const styles = {
        '名': 'bg-sky-100 text-sky-700 dark:bg-sky-950/70 dark:text-sky-300',
        '動': 'bg-indigo-100 text-indigo-700 dark:bg-indigo-950/70 dark:text-indigo-300',
        '形': 'bg-purple-100 text-purple-700 dark:bg-purple-950/70 dark:text-purple-300',
        '副': 'bg-teal-100 text-teal-700 dark:bg-teal-950/70 dark:text-teal-300',
        '他': 'bg-slate-200 text-slate-700 dark:bg-slate-800 dark:text-slate-300',
      };
      const cls = styles[pos] || styles['他'];
      return `<span class="inline-flex items-center px-2 py-0.5 rounded-md text-[11px] font-bold ${cls}">${escapeHtml(pos)}</span>`;
    }

    function statusBadgeHtml(status) {
      if (status === 'maru') return `<span class="inline-flex items-center justify-center w-7 h-7 rounded-full bg-emerald-100 dark:bg-emerald-950/70 text-emerald-700 dark:text-emerald-300 font-bold text-xs">〇</span>`;
      if (status === 'tri') return `<span class="inline-flex items-center justify-center w-7 h-7 rounded-full bg-amber-100 dark:bg-amber-950/70 text-amber-700 dark:text-amber-300 font-bold text-xs">△</span>`;
      if (status === 'x') return `<span class="inline-flex items-center justify-center w-7 h-7 rounded-full bg-rose-100 dark:bg-rose-950/70 text-rose-700 dark:text-rose-300 font-bold text-xs">×</span>`;
      return `<span class="inline-flex items-center justify-center w-7 h-7 rounded-full bg-slate-100 dark:bg-slate-800 text-slate-400 font-bold text-[10px]">未</span>`;
    }

    function calcStats(words) {
      let maru = 0, tri = 0, x = 0, unseen = 0;
      for (const w of words) {
        const s = getWordProgress(w.id).status;
        if (s === 'maru') maru++;
        else if (s === 'tri') tri++;
        else if (s === 'x') x++;
        else unseen++;
      }
      return { total: words.length, maru, tri, x, unseen };
    }

    function progressBarHtml(st) {
      if (st.total === 0) return `<div class="h-2.5 w-full rounded-full bg-slate-200 dark:bg-slate-800 overflow-hidden"></div>`;
      const pMaru = (st.maru / st.total) * 100;
      const pTri = (st.tri / st.total) * 100;
      const pX = (st.x / st.total) * 100;
      return `
        <div class="h-2.5 w-full rounded-full bg-slate-200 dark:bg-slate-800 overflow-hidden flex">
          <div style="width:${pMaru}%" class="bg-emerald-500 transition-all duration-300"></div>
          <div style="width:${pTri}%" class="bg-amber-400 transition-all duration-300"></div>
          <div style="width:${pX}%" class="bg-rose-500 transition-all duration-300"></div>
        </div>
      `;
    }

    // =========================================================================
    // 4. ルーティング & 画面描画
    // =========================================================================
    let currentView = 'home'; // 'home' | 'input' | 'quiz' | 'result' | 'manage'

    // インプット画面の状態
    let inputState = {
      unitId: 'all',
      statuses: new Set(['all']),
      search: '',
      redSheet: false,
      revealedIds: new Set(),
    };

    // クイズ画面の状態
    let quizState = {
      unitId: 'all',
      queue: [],
      index: 0,
      revealed: false,
      history: [], // [{ word, prevProgress, chosenStatus }]
      filterMode: 'smart',
      selectedStatuses: ['unseen', 'x', 'tri'],
      count: 10,
    };

    document.getElementById('headerHomeBtn').addEventListener('click', () => renderHome());
    document.getElementById('openManageBtn').addEventListener('click', () => renderManage());

    // -------------------------------------------------------------------------
    // 4-1. ホーム画面
    // -------------------------------------------------------------------------
    function renderHome() {
      currentView = 'home';
      const allWords = getAllWords();
      const totalSt = calcStats(allWords);
      const todayCount = state.stats.dailyCounts[getTodayKey()] || 0;
      const streakDays = getStreakDays();
      const units = getAllUnits();

      const unitCardsHtml = units.map(u => {
        const uWords = allWords.filter(w => w.unitId === u.id);
        const st = calcStats(uWords);
        return `
          <div class="bg-white dark:bg-slate-900 rounded-2xl p-4 border border-slate-200 dark:border-slate-800 shadow-xs">
            <div class="flex items-start justify-between gap-2 mb-2">
              <div>
                <div class="flex items-center gap-2 mb-0.5">
                  <span class="px-2 py-0.5 rounded-md text-[11px] font-bold bg-indigo-50 text-indigo-700 dark:bg-indigo-950/70 dark:text-indigo-300">${escapeHtml(u.level)}</span>
                  <span class="text-xs text-slate-400 font-medium">${st.total}語</span>
                </div>
                <h3 class="text-sm sm:text-base font-bold">${escapeHtml(u.name)}</h3>
                ${u.desc ? `<p class="text-xs text-slate-500 dark:text-slate-400 mt-0.5">${escapeHtml(u.desc)}</p>` : ''}
              </div>
            </div>
            ${progressBarHtml(st)}
            <div class="flex items-center justify-between text-[11px] font-semibold mt-2 mb-3 text-slate-500 dark:text-slate-400">
              <span class="text-emerald-600 dark:text-emerald-400">〇 ${st.maru}</span>
              <span class="text-amber-600 dark:text-amber-400">△ ${st.tri}</span>
              <span class="text-rose-600 dark:text-rose-400">× ${st.x}</span>
              <span>未 ${st.unseen}</span>
            </div>
            <div class="grid grid-cols-2 gap-2">
              <button onclick="openInputMode('${u.id}')" class="py-2.5 rounded-xl text-xs sm:text-sm font-bold bg-slate-100 hover:bg-slate-200 dark:bg-slate-800 dark:hover:bg-slate-700 text-slate-700 dark:text-slate-200 transition">
                インプット
              </button>
              <button onclick="openQuizConfig('${u.id}')" class="py-2.5 rounded-xl text-xs sm:text-sm font-bold bg-indigo-600 hover:bg-indigo-500 text-white shadow-xs transition">
                クイズ
              </button>
            </div>
          </div>
        `;
      }).join('');

      document.getElementById('mainView').innerHTML = `
        <div class="space-y-4 fade-in">
          <!-- 全体サマリー -->
          <section class="bg-white dark:bg-slate-900 rounded-3xl p-5 border border-slate-200 dark:border-slate-800 shadow-xs">
            <div class="flex items-center justify-between mb-3">
              <div>
                <div class="text-xs font-semibold text-slate-500 dark:text-slate-400">全体の習得状況</div>
                <div class="text-2xl font-extrabold tracking-tight mt-0.5">
                  ${totalSt.maru} <span class="text-sm font-semibold text-slate-400">/ ${totalSt.total} 語習得</span>
                </div>
              </div>
              <div class="flex gap-2 text-center">
                <div class="px-3 py-1.5 rounded-2xl bg-indigo-50 dark:bg-indigo-950/50">
                  <div class="text-[10px] font-semibold text-indigo-600 dark:text-indigo-300">今日</div>
                  <div class="text-base font-extrabold text-indigo-700 dark:text-indigo-200">${todayCount}</div>
                </div>
                <div class="px-3 py-1.5 rounded-2xl bg-amber-50 dark:bg-amber-950/50">
                  <div class="text-[10px] font-semibold text-amber-600 dark:text-amber-300">連続</div>
                  <div class="text-base font-extrabold text-amber-700 dark:text-amber-200">${streakDays}日</div>
                </div>
              </div>
            </div>
            ${progressBarHtml(totalSt)}
            <div class="grid grid-cols-4 gap-2 mt-3 text-center">
              <div class="p-2 rounded-xl bg-emerald-50 dark:bg-emerald-950/40">
                <div class="text-[11px] font-bold text-emerald-700 dark:text-emerald-300">〇 完璧</div>
                <div class="text-sm font-extrabold text-emerald-800 dark:text-emerald-200">${totalSt.maru}</div>
              </div>
              <div class="p-2 rounded-xl bg-amber-50 dark:bg-amber-950/40">
                <div class="text-[11px] font-bold text-amber-700 dark:text-amber-300">△ 惜しい</div>
                <div class="text-sm font-extrabold text-amber-800 dark:text-amber-200">${totalSt.tri}</div>
              </div>
              <div class="p-2 rounded-xl bg-rose-50 dark:bg-rose-950/40">
                <div class="text-[11px] font-bold text-rose-700 dark:text-rose-300">× 不明</div>
                <div class="text-sm font-extrabold text-rose-800 dark:text-rose-200">${totalSt.x}</div>
              </div>
              <div class="p-2 rounded-xl bg-slate-100 dark:bg-slate-800">
                <div class="text-[11px] font-bold text-slate-500 dark:text-slate-400">未学習</div>
                <div class="text-sm font-extrabold text-slate-700 dark:text-slate-200">${totalSt.unseen}</div>
              </div>
            </div>
          </section>

          <!-- 全ユニット横断（全体モード） -->
          <section class="bg-gradient-to-br from-indigo-600 to-violet-600 rounded-3xl p-5 text-white shadow-md">
            <div class="flex items-center justify-between mb-3">
              <div>
                <span class="inline-block px-2 py-0.5 rounded-md bg-white/20 text-[11px] font-bold mb-1">全範囲</span>
                <h2 class="text-lg font-extrabold">全ユニット横断モード</h2>
                <p class="text-xs text-indigo-100">全${totalSt.total}語からまとめてインプット・弱点克服クイズ</p>
              </div>
            </div>
            <div class="grid grid-cols-2 gap-2.5">
              <button onclick="openInputMode('all')" class="py-3 rounded-2xl bg-white/15 hover:bg-white/25 font-bold text-sm backdrop-blur-xs transition">
                全体インプット
              </button>
              <button onclick="openQuizConfig('all')" class="py-3 rounded-2xl bg-white text-indigo-700 hover:bg-indigo-50 font-extrabold text-sm shadow-sm transition">
                全体クイズ
              </button>
            </div>
          </section>

          <!-- ユニット一覧 -->
          <section>
            <h2 class="text-xs font-bold uppercase tracking-wider text-slate-500 dark:text-slate-400 mb-2.5 px-1">ユニット別学習</h2>
            <div class="space-y-3">
              ${unitCardsHtml}
            </div>
          </section>
        </div>
      `;
    }

    // -------------------------------------------------------------------------
    // 4-2. インプットモード（一覧閲覧・赤シート・直接判定変更）
    // -------------------------------------------------------------------------
    function openInputMode(unitId) {
      inputState.unitId = unitId;
      inputState.statuses = new Set(['all']);
      inputState.search = '';
      inputState.revealedIds = new Set();
      renderInputMode();
    }

    function toggleInputStatusFilter(st) {
      if (st === 'all') {
        inputState.statuses = new Set(['all']);
      } else {
        inputState.statuses.delete('all');
        if (inputState.statuses.has(st)) inputState.statuses.delete(st);
        else inputState.statuses.add(st);
        if (inputState.statuses.size === 0) inputState.statuses.add('all');
      }
      renderInputMode();
    }

    function renderInputMode() {
      currentView = 'input';
      const allWords = getAllWords();
      const unitObj = inputState.unitId === 'all' ? null : getAllUnits().find(u => u.id === inputState.unitId);
      const title = unitObj ? unitObj.name : '全ユニット横断（全体）';

      let words = inputState.unitId === 'all' ? allWords : allWords.filter(w => w.unitId === inputState.unitId);

      // ステータス絞り込み
      if (!inputState.statuses.has('all')) {
        words = words.filter(w => inputState.statuses.has(getWordProgress(w.id).status));
      }

      // 検索絞り込み
      const q = inputState.search.trim().toLowerCase();
      if (q) {
        words = words.filter(w =>
          w.word.toLowerCase().includes(q) ||
          w.meaning.toLowerCase().includes(q) ||
          (w.phraseEn || '').toLowerCase().includes(q)
        );
      }

      const chip = (key, label) => {
        const active = inputState.statuses.has(key);
        const cls = active
          ? 'bg-indigo-600 text-white border-indigo-600'
          : 'bg-white dark:bg-slate-900 text-slate-600 dark:text-slate-300 border-slate-200 dark:border-slate-700';
        return `<button onclick="toggleInputStatusFilter('${key}')" class="px-3 py-1.5 rounded-xl text-xs font-bold border transition ${cls}">${label}</button>`;
      };

      const listHtml = words.length === 0
        ? `<div class="text-center py-12 text-slate-400 text-sm">該当する単語がありません</div>`
        : words.map(w => {
            const p = getWordProgress(w.id);
            const isHidden = inputState.redSheet && !inputState.revealedIds.has(w.id);
            const hideCls = isHidden ? 'red-sheet-hidden' : '';
            const btnCls = (s, activeColor) => p.status === s
              ? `${activeColor} text-white shadow-xs`
              : 'bg-slate-100 dark:bg-slate-800 text-slate-400 hover:text-slate-600 dark:hover:text-slate-200';
            return `
              <div class="bg-white dark:bg-slate-900 rounded-2xl p-4 border border-slate-200 dark:border-slate-800 shadow-xs">
                <div class="flex items-start justify-between gap-2">
                  <div class="flex-1 cursor-pointer" onclick="toggleRevealWord('${w.id}')">
                    <div class="flex items-center gap-2 flex-wrap">
                      <span class="text-lg font-extrabold tracking-tight">${escapeHtml(w.word)}</span>
                      ${posBadgeHtml(w.pos)}
                    </div>
                    <div class="mt-1.5 text-sm font-bold text-slate-800 dark:text-slate-100 inline-block px-1 ${hideCls}">
                      ${escapeHtml(w.meaning)}
                    </div>
                    ${w.phraseEn ? `
                      <div class="mt-2 pt-2 border-t border-slate-100 dark:border-slate-800">
                        <div class="text-xs font-semibold text-indigo-600 dark:text-indigo-400">${escapeHtml(w.phraseEn)}</div>
                        ${w.phraseJa ? `<div class="text-xs text-slate-500 dark:text-slate-400 mt-0.5 inline-block px-1 ${hideCls}">${escapeHtml(w.phraseJa)}</div>` : ''}
                      </div>
                    ` : ''}
                  </div>
                  <div class="flex flex-col items-end gap-1.5 shrink-0">
                    <div class="flex gap-1">
                      <button onclick="setInputWordStatus('${w.id}','x')" class="w-8 h-8 rounded-xl text-xs font-extrabold transition ${btnCls('x','bg-rose-500')}">×</button>
                      <button onclick="setInputWordStatus('${w.id}','tri')" class="w-8 h-8 rounded-xl text-xs font-extrabold transition ${btnCls('tri','bg-amber-500')}">△</button>
                      <button onclick="setInputWordStatus('${w.id}','maru')" class="w-8 h-8 rounded-xl text-xs font-extrabold transition ${btnCls('maru','bg-emerald-500')}">〇</button>
                    </div>
                    <button onclick="openEditWordModal('${w.id}')" class="text-[11px] text-slate-400 hover:text-indigo-500 px-1">編集</button>
                  </div>
                </div>
              </div>
            `;
          }).join('');

      document.getElementById('mainView').innerHTML = `
        <div class="space-y-3 fade-in">
          <div class="flex items-center justify-between gap-2">
            <button onclick="renderHome()" class="px-3 py-1.5 rounded-xl bg-slate-200/70 dark:bg-slate-800 text-xs font-bold">← ホーム</button>
            <button onclick="openQuizConfig('${inputState.unitId}')" class="px-3.5 py-1.5 rounded-xl bg-indigo-600 text-white text-xs font-bold shadow-xs">この範囲でクイズ</button>
          </div>

          <div class="bg-white dark:bg-slate-900 rounded-2xl p-4 border border-slate-200 dark:border-slate-800 space-y-3">
            <div class="flex items-center justify-between">
              <h2 class="text-base font-extrabold">${escapeHtml(title)}</h2>
              <span class="text-xs font-bold text-slate-400">${words.length}語</span>
            </div>

            <input id="inputSearchBox" type="text" value="${escapeHtml(inputState.search)}" placeholder="英単語・意味で検索..." class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500" />

            <div class="flex flex-wrap gap-1.5">
              ${chip('all', 'すべて')}
              ${chip('unseen', '未学習')}
              ${chip('x', '× 不明')}
              ${chip('tri', '△ 惜しい')}
              ${chip('maru', '〇 完璧')}
            </div>

            <div class="flex items-center justify-between pt-2 border-t border-slate-100 dark:border-slate-800">
              <div class="text-xs font-semibold text-slate-600 dark:text-slate-300">訳を隠す（赤シート風・タップで表示）</div>
              <button onclick="toggleRedSheet()" class="px-3 py-1 rounded-xl text-xs font-bold transition ${inputState.redSheet ? 'bg-rose-600 text-white' : 'bg-slate-100 dark:bg-slate-800 text-slate-600 dark:text-slate-300'}">
                ${inputState.redSheet ? 'ON（隠す）' : 'OFF'}
              </button>
            </div>
          </div>

          <div class="space-y-2.5">
            ${listHtml}
          </div>
        </div>
      `;

      const searchEl = document.getElementById('inputSearchBox');
      searchEl.addEventListener('input', (e) => {
        inputState.search = e.target.value;
        const pos = e.target.selectionStart;
        renderInputMode();
        const nextEl = document.getElementById('inputSearchBox');
        nextEl.focus();
        nextEl.setSelectionRange(pos, pos);
      });
    }

    function toggleRedSheet() {
      inputState.redSheet = !inputState.redSheet;
      inputState.revealedIds.clear();
      renderInputMode();
    }

    function toggleRevealWord(wordId) {
      if (!inputState.redSheet) return;
      if (inputState.revealedIds.has(wordId)) inputState.revealedIds.delete(wordId);
      else inputState.revealedIds.add(wordId);
      renderInputMode();
    }

    function setInputWordStatus(wordId, status) {
      const prev = getWordProgress(wordId).status;
      updateWordStatus(wordId, prev === status ? 'unseen' : status, prev !== status);
      renderInputMode();
    }

    // -------------------------------------------------------------------------
    // 4-3. クイズ設定モーダル & 忘却曲線・重み付け抽選
    // -------------------------------------------------------------------------
    let pendingQuizUnitId = 'all';

    function openQuizConfig(unitId) {
      pendingQuizUnitId = unitId;
      const u = unitId === 'all' ? null : getAllUnits().find(x => x.id === unitId);
      document.getElementById('quizConfigTargetLabel').textContent = u ? u.name : '全ユニット横断（全体）';

      const countInput = document.getElementById('quizCustomCount');
      countInput.value = state.settings.quizCount || 10;
      syncQuizCountButtons(Number(countInput.value));

      document.getElementById('showFrontPhraseToggle').checked = !!state.settings.showFrontPhrase;

      const modal = document.getElementById('quizConfigModal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeQuizConfig() {
      const modal = document.getElementById('quizConfigModal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function syncQuizCountButtons(val) {
      document.querySelectorAll('.quiz-count-btn').forEach(btn => {
        const isMatch = Number(btn.dataset.count) === val;
        btn.className = `quiz-count-btn py-2 rounded-xl text-sm font-bold border transition ${
          isMatch
            ? 'bg-indigo-600 text-white border-indigo-600'
            : 'bg-slate-50 dark:bg-slate-800 text-slate-700 dark:text-slate-200 border-slate-200 dark:border-slate-700'
        }`;
      });
    }

    document.querySelectorAll('.quiz-count-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        const c = Number(btn.dataset.count);
        document.getElementById('quizCustomCount').value = c;
        syncQuizCountButtons(c);
      });
    });

    document.getElementById('quizCustomCount').addEventListener('input', (e) => {
      syncQuizCountButtons(Number(e.target.value));
    });

    document.getElementById('startQuizConfirmBtn').addEventListener('click', () => {
      const count = Math.max(1, Math.min(500, Number(document.getElementById('quizCustomCount').value) || 10));
      const filterMode = document.querySelector('input[name="quizFilterMode"]:checked').value;
      const selectedStatuses = Array.from(document.querySelectorAll('.quiz-status-cb:checked')).map(cb => cb.value);
      const showFrontPhrase = document.getElementById('showFrontPhraseToggle').checked;

      if (filterMode === 'custom' && selectedStatuses.length === 0) {
        showToast('出題するステータスを1つ以上選んでください');
        return;
      }

      state.settings.quizCount = count;
      state.settings.showFrontPhrase = showFrontPhrase;
      saveState();

      closeQuizConfig();
      startQuizSession({
        unitId: pendingQuizUnitId,
        count,
        filterMode,
        selectedStatuses,
      });
    });

    // 重み付き非復元ランダム抽選
    function weightedSample(items, count) {
      const pool = items.map(it => ({ ...it }));
      const selected = [];
      while (selected.length < count && pool.length > 0) {
        const totalWeight = pool.reduce((sum, x) => sum + x.weight, 0);
        let r = Math.random() * totalWeight;
        let pickIdx = 0;
        for (let i = 0; i < pool.length; i++) {
          r -= pool[i].weight;
          if (r <= 0) {
            pickIdx = i;
            break;
          }
        }
        selected.push(pool[pickIdx].word);
        pool.splice(pickIdx, 1);
      }
      // 最後にシャッフル
      for (let i = selected.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [selected[i], selected[j]] = [selected[j], selected[i]];
      }
      return selected;
    }

    function startQuizSession({ unitId, count, filterMode, selectedStatuses, explicitWords = null }) {
      let queue = [];
      if (explicitWords) {
        queue = [...explicitWords];
        for (let i = queue.length - 1; i > 0; i--) {
          const j = Math.floor(Math.random() * (i + 1));
          [queue[i], queue[j]] = [queue[j], queue[i]];
        }
      } else {
        const allWords = getAllWords();
        const scoped = unitId === 'all' ? allWords : allWords.filter(w => w.unitId === unitId);
        if (scoped.length === 0) {
          showToast('このユニットに単語がありません');
          return;
        }

        if (filterMode === 'custom') {
          const allowed = new Set(selectedStatuses);
          const candidates = scoped.filter(w => allowed.has(getWordProgress(w.id).status));
          if (candidates.length === 0) {
            showToast('指定されたステータスの単語がありません');
            return;
          }
          queue = weightedSample(candidates.map(w => ({ word: w, weight: 10 })), Math.min(count, candidates.length));
        } else {
          // おまかせ（忘却曲線＆重み付け）
          const now = Date.now();
          const primaryPool = [];
          const fallbackMaruPool = [];

          for (const w of scoped) {
            const p = getWordProgress(w.id);
            if (p.status === 'x') {
              primaryPool.push({ word: w, weight: 50 });
            } else if (p.status === 'tri') {
              primaryPool.push({ word: w, weight: 25 });
            } else if (p.status === 'unseen') {
              primaryPool.push({ word: w, weight: 12 });
            } else if (p.status === 'maru') {
              if (!p.nextReviewAt || p.nextReviewAt <= now) {
                primaryPool.push({ word: w, weight: 15 });
              } else {
                fallbackMaruPool.push({ word: w, weight: 1 });
              }
            }
          }

          queue = weightedSample(primaryPool, Math.min(count, primaryPool.length));
          if (queue.length < count && fallbackMaruPool.length > 0) {
            const extra = weightedSample(fallbackMaruPool, Math.min(count - queue.length, fallbackMaruPool.length));
            queue = [...queue, ...extra];
          }
        }
      }

      quizState = {
        unitId,
        queue,
        index: 0,
        revealed: false,
        history: [],
        filterMode,
        selectedStatuses,
        count,
      };
      renderQuiz();
    }

    // -------------------------------------------------------------------------
    // 4-4. セルフジャッジ式クイズ画面
    // -------------------------------------------------------------------------
    function renderQuiz() {
      currentView = 'quiz';
      if (quizState.index >= quizState.queue.length) {
        renderQuizResult();
        return;
      }

      const word = quizState.queue[quizState.index];
      const total = quizState.queue.length;
      const currentNum = quizState.index + 1;
      const pct = ((currentNum - 1) / total) * 100;
      const showFrontPhrase = state.settings.showFrontPhrase;

      document.getElementById('mainView').innerHTML = `
        <div class="flex flex-col min-h-[calc(100vh-110px)] fade-in">
          <!-- 上部進捗バー＆コントロール -->
          <div class="mb-3">
            <div class="flex items-center justify-between mb-2">
              <button onclick="renderHome()" class="px-2.5 py-1 rounded-lg text-xs font-bold text-slate-500 hover:bg-slate-200/70 dark:hover:bg-slate-800">✕ 終了</button>
              <div class="text-xs font-extrabold text-slate-600 dark:text-slate-300">${currentNum} / ${total}</div>
              <button onclick="undoLastQuizAnswer()" ${quizState.history.length === 0 ? 'disabled' : ''} class="px-2.5 py-1 rounded-lg text-xs font-bold transition ${quizState.history.length === 0 ? 'text-slate-300 dark:text-slate-700 cursor-not-allowed' : 'text-indigo-600 dark:text-indigo-400 hover:bg-indigo-50 dark:hover:bg-indigo-950/50'}">
                ↩ 1つ戻す
              </button>
            </div>
            <div class="h-2 w-full rounded-full bg-slate-200 dark:bg-slate-800 overflow-hidden">
              <div style="width:${pct}%" class="h-full bg-indigo-600 transition-all duration-200"></div>
            </div>
          </div>

          <!-- フラッシュカード本体（表面タップで解答表示） -->
          <div onclick="if(!quizState.revealed) revealQuizAnswer()" class="flex-1 bg-white dark:bg-slate-900 rounded-3xl p-6 sm:p-8 border border-slate-200 dark:border-slate-800 shadow-sm flex flex-col justify-between ${!quizState.revealed ? 'cursor-pointer active:scale-[0.995] transition' : ''}">
            <!-- 表：英単語・品詞 -->
            <div class="text-center my-auto py-4">
              <div class="mb-3">${posBadgeHtml(word.pos)}</div>
              <div class="text-3xl sm:text-5xl font-extrabold tracking-tight text-slate-900 dark:text-white break-words">
                ${escapeHtml(word.word)}
              </div>
              ${showFrontPhrase && word.phraseEn ? `
                <div class="mt-4 text-sm sm:text-base font-medium text-indigo-600 dark:text-indigo-400">
                  ${escapeHtml(word.phraseEn)}
                </div>
              ` : ''}

              ${quizState.revealed ? `
                <!-- 裏：日本語訳＆フレーズ -->
                <div class="mt-6 pt-6 border-t border-slate-200 dark:border-slate-800 fade-in">
                  <div class="text-2xl sm:text-3xl font-extrabold text-slate-900 dark:text-white">
                    ${escapeHtml(word.meaning)}
                  </div>
                  ${word.phraseEn ? `
                    <div class="mt-4 p-4 rounded-2xl bg-slate-50 dark:bg-slate-800/70 text-left">
                      <div class="text-sm sm:text-base font-bold text-indigo-700 dark:text-indigo-300">${escapeHtml(word.phraseEn)}</div>
                      ${word.phraseJa ? `<div class="text-xs sm:text-sm text-slate-600 dark:text-slate-300 mt-1">${escapeHtml(word.phraseJa)}</div>` : ''}
                    </div>
                  ` : ''}
                </div>
              ` : `
                <div class="mt-10 text-xs font-medium text-slate-400">
                  カードをタップして答えを表示
                </div>
              `}
            </div>
          </div>

          <!-- 下部アクションエリア（片手操作最適化） -->
          <div class="mt-4">
            ${!quizState.revealed ? `
              <div class="flex justify-end">
                <button onclick="revealQuizAnswer()" class="w-full sm:w-auto sm:min-w-[220px] py-4 px-6 rounded-2xl bg-indigo-600 hover:bg-indigo-500 active:scale-[0.98] text-white font-extrabold text-base shadow-md transition">
                  答えを見る
                </button>
              </div>
              <div class="hidden sm:block text-center text-[11px] text-slate-400 mt-2">
                ショートカット: Space / Enter で答えを見る
              </div>
            ` : `
              <div class="grid grid-cols-3 gap-2.5">
                <button onclick="judgeQuizAnswer('x')" class="py-3.5 px-2 rounded-2xl bg-rose-500 hover:bg-rose-600 active:scale-[0.97] text-white shadow-md transition flex flex-col items-center">
                  <span class="text-2xl font-extrabold leading-none">×</span>
                  <span class="text-[11px] font-bold mt-1 opacity-95">分からない</span>
                </button>
                <button onclick="judgeQuizAnswer('tri')" class="py-3.5 px-2 rounded-2xl bg-amber-500 hover:bg-amber-600 active:scale-[0.97] text-white shadow-md transition flex flex-col items-center">
                  <span class="text-2xl font-extrabold leading-none">△</span>
                  <span class="text-[11px] font-bold mt-1 opacity-95">惜しい</span>
                </button>
                <button onclick="judgeQuizAnswer('maru')" class="py-3.5 px-2 rounded-2xl bg-emerald-500 hover:bg-emerald-600 active:scale-[0.97] text-white shadow-md transition flex flex-col items-center">
                  <span class="text-2xl font-extrabold leading-none">〇</span>
                  <span class="text-[11px] font-bold mt-1 opacity-95">完璧(2秒以内)</span>
                </button>
              </div>
              <div class="hidden sm:block text-center text-[11px] text-slate-400 mt-2">
                ショートカット: 1 / ← (×)　・　2 / ↓ (△)　・　3 / → (〇)
              </div>
            `}
          </div>
        </div>
      `;
    }

    function revealQuizAnswer() {
      if (currentView !== 'quiz' || quizState.revealed) return;
      quizState.revealed = true;
      renderQuiz();
    }

    function judgeQuizAnswer(status) {
      if (currentView !== 'quiz' || !quizState.revealed) return;
      const word = quizState.queue[quizState.index];
      const prevProgress = updateWordStatus(word.id, status, true);
      quizState.history.push({ word, prevProgress, chosenStatus: status });
      quizState.index++;
      quizState.revealed = false;
      renderQuiz();
    }

    function undoLastQuizAnswer() {
      if (currentView !== 'quiz' || quizState.history.length === 0) return;
      const last = quizState.history.pop();
      // 進捗を直前に復元
      state.progress[last.word.id] = last.prevProgress;
      const todayKey = getTodayKey();
      if (state.stats.dailyCounts[todayKey] > 0) {
        state.stats.dailyCounts[todayKey]--;
      }
      saveState();
      quizState.index = Math.max(0, quizState.index - 1);
      quizState.revealed = false;
      renderQuiz();
      showToast('1問前に戻しました');
    }

    // PCキーボードショートカット
    document.addEventListener('keydown', (e) => {
      if (currentView !== 'quiz') return;
      if (['INPUT', 'TEXTAREA', 'SELECT'].includes(document.activeElement.tagName)) return;

      if (!quizState.revealed) {
        if (e.code === 'Space' || e.code === 'Enter') {
          e.preventDefault();
          revealQuizAnswer();
        }
      } else {
        if (e.key === '1' || e.code === 'ArrowLeft') {
          e.preventDefault();
          judgeQuizAnswer('x');
        } else if (e.key === '2' || e.code === 'ArrowDown') {
          e.preventDefault();
          judgeQuizAnswer('tri');
        } else if (e.key === '3' || e.code === 'ArrowRight') {
          e.preventDefault();
          judgeQuizAnswer('maru');
        }
      }
    });

    // -------------------------------------------------------------------------
    // 4-5. クイズ結果画面
    // -------------------------------------------------------------------------
    function renderQuizResult() {
      currentView = 'result';
      const maruCount = quizState.history.filter(h => h.chosenStatus === 'maru').length;
      const triCount = quizState.history.filter(h => h.chosenStatus === 'tri').length;
      const xCount = quizState.history.filter(h => h.chosenStatus === 'x').length;
      const weakWords = quizState.history.filter(h => h.chosenStatus === 'x' || h.chosenStatus === 'tri').map(h => h.word);

      const listHtml = quizState.history.map(h => `
        <div class="flex items-center justify-between gap-3 py-3 border-b border-slate-100 dark:border-slate-800 last:border-none">
          <div class="min-w-0">
            <div class="flex items-center gap-2">
              <span class="font-extrabold text-sm sm:text-base">${escapeHtml(h.word.word)}</span>
              ${posBadgeHtml(h.word.pos)}
            </div>
            <div class="text-xs sm:text-sm text-slate-600 dark:text-slate-300 mt-0.5">${escapeHtml(h.word.meaning)}</div>
          </div>
          <div class="shrink-0">${statusBadgeHtml(h.chosenStatus)}</div>
        </div>
      `).join('');

      document.getElementById('mainView').innerHTML = `
        <div class="space-y-4 fade-in">
          <section class="bg-white dark:bg-slate-900 rounded-3xl p-5 border border-slate-200 dark:border-slate-800 text-center shadow-xs">
            <div class="text-xs font-bold text-indigo-600 dark:text-indigo-400 mb-1">セット完了！</div>
            <h2 class="text-2xl font-extrabold mb-4">${quizState.history.length}問の学習を終えました</h2>

            <div class="grid grid-cols-3 gap-2.5 mb-5">
              <div class="p-3 rounded-2xl bg-emerald-50 dark:bg-emerald-950/50">
                <div class="text-xs font-bold text-emerald-700 dark:text-emerald-300">〇 完璧</div>
                <div class="text-2xl font-extrabold text-emerald-700 dark:text-emerald-200 mt-0.5">${maruCount}</div>
              </div>
              <div class="p-3 rounded-2xl bg-amber-50 dark:bg-amber-950/50">
                <div class="text-xs font-bold text-amber-700 dark:text-amber-300">△ 惜しい</div>
                <div class="text-2xl font-extrabold text-amber-700 dark:text-amber-200 mt-0.5">${triCount}</div>
              </div>
              <div class="p-3 rounded-2xl bg-rose-50 dark:bg-rose-950/50">
                <div class="text-xs font-bold text-rose-700 dark:text-rose-300">× 不明</div>
                <div class="text-2xl font-extrabold text-rose-700 dark:text-rose-200 mt-0.5">${xCount}</div>
              </div>
            </div>

            <div class="space-y-2.5">
              ${weakWords.length > 0 ? `
                <button id="retryWeakBtn" class="w-full py-3.5 rounded-2xl bg-rose-600 hover:bg-rose-500 text-white font-extrabold text-sm shadow-sm transition">
                  今回の×・△（${weakWords.length}語）だけすぐ復習する
                </button>
              ` : ''}
              <div class="grid grid-cols-2 gap-2.5">
                <button id="anotherSetBtn" class="py-3 rounded-2xl bg-indigo-600 hover:bg-indigo-500 text-white font-bold text-sm transition">
                  もう1セット解く
                </button>
                <button onclick="renderHome()" class="py-3 rounded-2xl bg-slate-100 hover:bg-slate-200 dark:bg-slate-800 dark:hover:bg-slate-700 font-bold text-sm transition">
                  ホームへ戻る
                </button>
              </div>
            </div>
          </section>

          <section class="bg-white dark:bg-slate-900 rounded-3xl p-5 border border-slate-200 dark:border-slate-800 shadow-xs">
            <h3 class="text-xs font-bold text-slate-500 dark:text-slate-400 mb-2">今回解いた単語一覧</h3>
            <div>${listHtml}</div>
          </section>
        </div>
      `;

      const retryBtn = document.getElementById('retryWeakBtn');
      if (retryBtn) {
        retryBtn.addEventListener('click', () => {
          startQuizSession({
            unitId: quizState.unitId,
            count: weakWords.length,
            filterMode: quizState.filterMode,
            selectedStatuses: quizState.selectedStatuses,
            explicitWords: weakWords,
          });
        });
      }

      document.getElementById('anotherSetBtn').addEventListener('click', () => {
        startQuizSession({
          unitId: quizState.unitId,
          count: quizState.count,
          filterMode: quizState.filterMode,
          selectedStatuses: quizState.selectedStatuses,
        });
      });
    }

    // -------------------------------------------------------------------------
    // 4-6. 単語追加・CSV読み込み・データ管理画面
    // -------------------------------------------------------------------------
    let manageTab = 'add'; // 'add' | 'csv' | 'list' | 'backup'
    let parsedCsvRows = [];

    function renderManage(tab = manageTab) {
      currentView = 'manage';
      manageTab = tab;
      const units = getAllUnits();
      const unitOptions = units.map(u => `<option value="${u.id}">${escapeHtml(u.name)}</option>`).join('');

      const tabBtn = (id, label) => `
        <button onclick="renderManage('${id}')" class="flex-1 py-2 rounded-xl text-xs font-bold transition ${
          manageTab === id
            ? 'bg-indigo-600 text-white shadow-xs'
            : 'text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800'
        }">${label}</button>
      `;

      let bodyHtml = '';

      if (manageTab === 'add') {
        bodyHtml = `
          <form id="manualAddForm" class="bg-white dark:bg-slate-900 rounded-3xl p-5 border border-slate-200 dark:border-slate-800 space-y-3.5">
            <h3 class="text-sm font-extrabold">単語を1語追加</h3>
            <div>
              <label class="block text-xs font-semibold text-slate-500 mb-1">追加先ユニット</label>
              <div class="flex gap-2">
                <select id="addUnitSelect" class="flex-1 px-3 py-2.5 rounded-xl border border-slate-300 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 text-sm">
                  ${unitOptions}
                </select>
                <button type="button" onclick="createCustomUnitPrompt()" class="px-3 py-2 rounded-xl bg-slate-100 dark:bg-slate-800 text-xs font-bold shrink-0">＋新ユニット</button>
              </div>
              <div id="newUnitInlineBox" class="hidden mt-2 flex gap-2">
                <input id="newUnitNameInput" type="text" placeholder="例：マイ苦手単語帳" class="flex-1 px-3 py-2 rounded-xl border border-indigo-400 bg-white dark:bg-slate-800 text-sm" />
                <button type="button" onclick="saveNewCustomUnit()" class="px-3 py-2 rounded-xl bg-indigo-600 text-white text-xs font-bold">作成</button>
              </div>
            </div>
            <div class="grid grid-cols-3 gap-2">
              <div class="col-span-2">
                <label class="block text-xs font-semibold text-slate-500 mb-1">英単語 *</label>
                <input id="addWordEn" type="text" required placeholder="例: reimburse" class="w-full px-3 py-2.5 rounded-xl border border-slate-300 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 text-sm" />
              </div>
              <div>
                <label class="block text-xs font-semibold text-slate-500 mb-1">品詞</label>
                <select id="addWordPos" class="w-full px-3 py-2.5 rounded-xl border border-slate-300 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 text-sm">
                  <option value="名">名</option>
                  <option value="動">動</option>
                  <option value="形">形</option>
                  <option value="副">副</option>
                  <option value="他">他</option>
                </select>
              </div>
            </div>
            <div>
              <label class="block text-xs font-semibold text-slate-500 mb-1">日本語訳 *</label>
              <input id="addWordJa" type="text" required placeholder="例: 払い戻す、精算する" class="w-full px-3 py-2.5 rounded-xl border border-slate-300 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 text-sm" />
            </div>
            <div>
              <label class="block text-xs font-semibold text-slate-500 mb-1">TOEIC風 英語フレーズ（任意）</label>
              <input id="addPhraseEn" type="text" placeholder="例: reimburse travel expenses" class="w-full px-3 py-2.5 rounded-xl border border-slate-300 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 text-sm" />
            </div>
            <div>
              <label class="block text-xs font-semibold text-slate-500 mb-1">フレーズ日本語訳（任意）</label>
              <input id="addPhraseJa" type="text" placeholder="例: 出張費を精算する" class="w-full px-3 py-2.5 rounded-xl border border-slate-300 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 text-sm" />
            </div>
            <button type="submit" class="w-full py-3 rounded-2xl bg-indigo-600 hover:bg-indigo-500 text-white font-bold text-sm shadow-sm transition">
              この単語を追加する
            </button>
          </form>
        `;
      } else if (manageTab === 'csv') {
        bodyHtml = `
          <div class="bg-white dark:bg-slate-900 rounded-3xl p-5 border border-slate-200 dark:border-slate-800 space-y-4">
            <div>
              <h3 class="text-sm font-extrabold mb-1">CSV / テキスト一括読み込み</h3>
              <p class="text-xs text-slate-500 dark:text-slate-400">
                形式: <code class="px-1 py-0.5 rounded bg-slate-100 dark:bg-slate-800">単語,品詞,意味,英語フレーズ,フレーズ訳</code><br/>
                ※ <code class="px-1 py-0.5 rounded bg-slate-100 dark:bg-slate-800">単語,意味</code> だけの2列CSVも自動で取り込めます。
              </p>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
              <div>
                <label class="block text-xs font-semibold text-slate-500 mb-1">取り込み先ユニット</label>
                <select id="csvUnitSelect" class="w-full px-3 py-2 rounded-xl border border-slate-300 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 text-sm">
                  ${unitOptions}
                </select>
              </div>
              <div>
                <label class="block text-xs font-semibold text-slate-500 mb-1">重複単語の扱い</label>
                <select id="csvDupMode" class="w-full px-3 py-2 rounded-xl border border-slate-300 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 text-sm">
                  <option value="skip">スキップ（既存を優先）</option>
                  <option value="overwrite">上書き更新する</option>
                </select>
              </div>
            </div>

            <div>
              <label class="block text-xs font-semibold text-slate-500 mb-1">CSVファイルを選択</label>
              <input id="csvFileInput" type="file" accept=".csv,.txt" class="block w-full text-xs text-slate-500 file:mr-3 file:py-2 file:px-3 file:rounded-xl file:border-0 file:text-xs file:font-bold file:bg-indigo-50 file:text-indigo-700 dark:file:bg-indigo-950/60 dark:file:text-indigo-300" />
            </div>

            <div>
              <label class="block text-xs font-semibold text-slate-500 mb-1">または直接ペースト</label>
              <textarea id="csvTextArea" rows="5" placeholder="negotiate,動,交渉する,negotiate a contract,契約を交渉する&#10;itinerary,旅程表" class="w-full p-3 rounded-xl border border-slate-300 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 text-xs font-mono focus:outline-none focus:ring-2 focus:ring-indigo-500"></textarea>
            </div>

            <button type="button" onclick="previewCsvImport()" class="w-full py-2.5 rounded-xl bg-slate-200 dark:bg-slate-800 font-bold text-xs">
              プレビューを確認する
            </button>

            <div id="csvPreviewBox" class="hidden space-y-3 pt-2 border-t border-slate-200 dark:border-slate-800"></div>
          </div>
        `;
      } else if (manageTab === 'list') {
        const customWords = state.customWords || [];
        bodyHtml = `
          <div class="bg-white dark:bg-slate-900 rounded-3xl p-5 border border-slate-200 dark:border-slate-800 space-y-3">
            <div class="flex items-center justify-between">
              <h3 class="text-sm font-extrabold">追加したカスタム単語（${customWords.length}語）</h3>
            </div>
            ${customWords.length === 0
              ? `<p class="text-xs text-slate-400 py-6 text-center">まだカスタム単語は追加されていません。</p>`
              : `<div class="divide-y divide-slate-100 dark:divide-slate-800">
                  ${customWords.map(w => `
                    <div class="py-2.5 flex items-center justify-between gap-2">
                      <div class="min-w-0">
                        <div class="flex items-center gap-1.5">
                          <span class="font-bold text-sm">${escapeHtml(w.word)}</span>
                          ${posBadgeHtml(w.pos)}
                        </div>
                        <div class="text-xs text-slate-500 dark:text-slate-400 truncate">${escapeHtml(w.meaning)}</div>
                      </div>
                      <div class="flex gap-1.5 shrink-0">
                        <button onclick="openEditWordModal('${w.id}')" class="px-2.5 py-1 rounded-lg bg-slate-100 dark:bg-slate-800 text-xs font-semibold">編集</button>
                        <button onclick="deleteCustomWord('${w.id}')" class="px-2.5 py-1 rounded-lg bg-rose-50 dark:bg-rose-950/50 text-rose-600 dark:text-rose-400 text-xs font-semibold">削除</button>
                      </div>
                    </div>
                  `).join('')}
                </div>`
            }
          </div>
        `;
      } else if (manageTab === 'backup') {
        bodyHtml = `
          <div class="bg-white dark:bg-slate-900 rounded-3xl p-5 border border-slate-200 dark:border-slate-800 space-y-4">
            <div>
              <h3 class="text-sm font-extrabold mb-1">バックアップ（JSON）</h3>
              <p class="text-xs text-slate-500 dark:text-slate-400 mb-3">学習履歴・カスタム単語・設定をJSONファイルで保存・復元できます。</p>
              <div class="grid grid-cols-2 gap-2.5">
                <button onclick="exportBackupJson()" class="py-2.5 rounded-xl bg-indigo-600 text-white text-xs font-bold">⬇ バックアップ保存</button>
                <label class="py-2.5 rounded-xl bg-slate-100 dark:bg-slate-800 text-center text-xs font-bold cursor-pointer">
                  ⬆ バックアップ復元
                  <input type="file" accept=".json" onchange="importBackupJson(event)" class="hidden" />
                </label>
              </div>
            </div>
            <div class="pt-4 border-t border-slate-200 dark:border-slate-800">
              <h3 class="text-sm font-extrabold text-rose-600 mb-1">学習履歴のリセット</h3>
              <p class="text-xs text-slate-500 dark:text-slate-400 mb-3">すべての〇/△/×判定と学習日数を初期化します（追加したカスタム単語は残ります）。</p>
              <button onclick="confirmResetProgress()" class="px-4 py-2.5 rounded-xl bg-rose-50 dark:bg-rose-950/50 text-rose-600 dark:text-rose-400 text-xs font-bold">
                学習履歴をすべてリセット
              </button>
            </div>
          </div>
        `;
      }

      document.getElementById('mainView').innerHTML = `
        <div class="space-y-4 fade-in">
          <div class="flex items-center justify-between">
            <button onclick="renderHome()" class="px-3 py-1.5 rounded-xl bg-slate-200/70 dark:bg-slate-800 text-xs font-bold">← ホーム</button>
            <h2 class="text-sm font-extrabold">単語追加・データ管理</h2>
            <div class="w-14"></div>
          </div>

          <div class="bg-white dark:bg-slate-900 p-1.5 rounded-2xl border border-slate-200 dark:border-slate-800 flex gap-1">
            ${tabBtn('add', '手動追加')}
            ${tabBtn('csv', 'CSV読込')}
            ${tabBtn('list', '追加済一覧')}
            ${tabBtn('backup', 'バックアップ')}
          </div>

          ${bodyHtml}
        </div>
      `;

      // イベントバインド
      const manualForm = document.getElementById('manualAddForm');
      if (manualForm) {
        manualForm.addEventListener('submit', (e) => {
          e.preventDefault();
          const unitId = document.getElementById('addUnitSelect').value;
          const word = document.getElementById('addWordEn').value.trim();
          const pos = document.getElementById('addWordPos').value;
          const meaning = document.getElementById('addWordJa').value.trim();
          const phraseEn = document.getElementById('addPhraseEn').value.trim();
          const phraseJa = document.getElementById('addPhraseJa').value.trim();
          if (!word || !meaning) return;

          state.customWords.push({
            id: 'cw_' + Date.now() + '_' + Math.random().toString(36).slice(2, 6),
            unitId, word, pos, meaning, phraseEn, phraseJa, isCustom: true,
          });
          saveState();
          showToast(`「${word}」を追加しました`);
          manualForm.reset();
        });
      }

      const csvFileInput = document.getElementById('csvFileInput');
      if (csvFileInput) {
        csvFileInput.addEventListener('change', (e) => {
          const file = e.target.files[0];
          if (!file) return;
          const reader = new FileReader();
          reader.onload = (ev) => {
            document.getElementById('csvTextArea').value = ev.target.result || '';
            previewCsvImport();
          };
          reader.readAsText(file);
        });
      }
    }

    function createCustomUnitPrompt() {
      document.getElementById('newUnitInlineBox').classList.toggle('hidden');
      document.getElementById('newUnitNameInput').focus();
    }

    function saveNewCustomUnit() {
      const name = document.getElementById('newUnitNameInput').value.trim();
      if (!name) return;
      const newUnit = {
        id: 'cu_' + Date.now(),
        name,
        level: 'カスタム',
        desc: '自分で作成した単語ユニット',
      };
      state.customUnits.push(newUnit);
      saveState();
      showToast(`ユニット「${name}」を作成しました`);
      renderManage('add');
      document.getElementById('addUnitSelect').value = newUnit.id;
    }

    // CSVパース（クォート対応＆2列〜5列自動判定）
    function parseCsvLine(line) {
      const result = [];
      let cur = '', inQuotes = false;
      for (let i = 0; i < line.length; i++) {
        const ch = line[i];
        if (ch === '"') {
          if (inQuotes && line[i + 1] === '"') { cur += '"'; i++; }
          else inQuotes = !inQuotes;
        } else if (ch === ',' && !inQuotes) {
          result.push(cur.trim());
          cur = '';
        } else {
          cur += ch;
        }
      }
      result.push(cur.trim());
      return result;
    }

    function previewCsvImport() {
      const raw = (document.getElementById('csvTextArea').value || '').trim();
      if (!raw) {
        showToast('CSVテキストを入力してください');
        return;
      }
      const lines = raw.split(/\r?\n/).map(l => l.trim()).filter(Boolean);
      const rows = [];
      const validPos = new Set(['名', '動', '形', '副', '前', '接', '他']);

      for (let i = 0; i < lines.length; i++) {
        const cols = parseCsvLine(lines[i]);
        if (cols.length < 2) continue;
        // ヘッダー行らしきものをスキップ
        if (i === 0 && /^(word|英単語|単語)$/i.test(cols[0])) continue;

        let word = cols[0], pos = '他', meaning = '', phraseEn = '', phraseJa = '';
        if (cols.length === 2) {
          meaning = cols[1];
        } else if (validPos.has(cols[1])) {
          pos = cols[1];
          meaning = cols[2] || '';
          phraseEn = cols[3] || '';
          phraseJa = cols[4] || '';
        } else {
          meaning = cols[1];
          phraseEn = cols[2] || '';
          phraseJa = cols[3] || '';
        }
        if (word && meaning) {
          rows.push({ word, pos, meaning, phraseEn, phraseJa });
        }
      }

      parsedCsvRows = rows;
      const box = document.getElementById('csvPreviewBox');
      box.classList.remove('hidden');

      if (rows.length === 0) {
        box.innerHTML = `<p class="text-xs text-rose-500 font-semibold">取り込める行が見つかりませんでした。形式を確認してください。</p>`;
        return;
      }

      const previewHtml = rows.slice(0, 5).map(r => `
        <div class="text-xs py-1 border-b border-slate-100 dark:border-slate-800 last:border-none">
          <span class="font-bold">${escapeHtml(r.word)}</span> [${escapeHtml(r.pos)}] — ${escapeHtml(r.meaning)}
          ${r.phraseEn ? `<div class="text-[11px] text-slate-400">${escapeHtml(r.phraseEn)} / ${escapeHtml(r.phraseJa)}</div>` : ''}
        </div>
      `).join('');

      box.innerHTML = `
        <div class="text-xs font-bold text-indigo-600 dark:text-indigo-400">プレビュー：全 ${rows.length} 語（先頭最大5件を表示）</div>
        <div class="p-3 rounded-xl bg-slate-50 dark:bg-slate-800/70">${previewHtml}</div>
        <button type="button" onclick="executeCsvImport()" class="w-full py-3 rounded-2xl bg-indigo-600 hover:bg-indigo-500 text-white font-bold text-sm shadow-sm">
          ${rows.length}語をインポートする
        </button>
      `;
    }

    function executeCsvImport() {
      const unitId = document.getElementById('csvUnitSelect').value;
      const dupMode = document.getElementById('csvDupMode').value;
      const allWords = getAllWords();
      const existingByLower = new Map(allWords.map(w => [w.word.toLowerCase(), w]));

      let added = 0, updated = 0, skipped = 0;

      for (const r of parsedCsvRows) {
        const key = r.word.toLowerCase();
        const existing = existingByLower.get(key);
        if (existing) {
          if (dupMode === 'skip') {
            skipped++;
            continue;
          } else {
            if (existing.isCustom) {
              const target = state.customWords.find(w => w.id === existing.id);
              if (target) Object.assign(target, r);
            } else {
              state.editedBuiltins[existing.id] = { ...r };
            }
            updated++;
          }
        } else {
          const newW = {
            id: 'cw_' + Date.now() + '_' + Math.random().toString(36).slice(2, 7),
            unitId,
            ...r,
            isCustom: true,
          };
          state.customWords.push(newW);
          existingByLower.set(key, newW);
          added++;
        }
      }

      saveState();
      showToast(`完了：追加${added}語 / 更新${updated}語 / スキップ${skipped}語`);
      parsedCsvRows = [];
      renderManage('list');
    }

    function deleteCustomWord(wordId) {
      showConfirm('単語を削除', 'このカスタム単語を削除しますか？', () => {
        state.customWords = state.customWords.filter(w => w.id !== wordId);
        delete state.progress[wordId];
        saveState();
        showToast('削除しました');
        renderManage('list');
      });
    }

    // 単語編集モーダル
    function openEditWordModal(wordId) {
      const w = getAllWords().find(x => x.id === wordId);
      if (!w) return;
      document.getElementById('editWordId').value = w.id;
      document.getElementById('editWordEn').value = w.word;
      document.getElementById('editWordPos').value = w.pos;
      document.getElementById('editWordJa').value = w.meaning;
      document.getElementById('editWordPhraseEn').value = w.phraseEn || '';
      document.getElementById('editWordPhraseJa').value = w.phraseJa || '';

      const modal = document.getElementById('editWordModal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeEditWordModal() {
      const modal = document.getElementById('editWordModal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    document.getElementById('editWordForm').addEventListener('submit', (e) => {
      e.preventDefault();
      const id = document.getElementById('editWordId').value;
      const updated = {
        word: document.getElementById('editWordEn').value.trim(),
        pos: document.getElementById('editWordPos').value,
        meaning: document.getElementById('editWordJa').value.trim(),
        phraseEn: document.getElementById('editWordPhraseEn').value.trim(),
        phraseJa: document.getElementById('editWordPhraseJa').value.trim(),
      };
      const customIdx = state.customWords.findIndex(w => w.id === id);
      if (customIdx >= 0) {
        state.customWords[customIdx] = { ...state.customWords[customIdx], ...updated };
      } else {
        state.editedBuiltins[id] = updated;
      }
      saveState();
      closeEditWordModal();
      showToast('単語を更新しました');
      if (currentView === 'input') renderInputMode();
      else if (currentView === 'manage') renderManage('list');
    });

    // バックアップ（JSONエクスポート／インポート）
    function exportBackupJson() {
      const blob = new Blob([JSON.stringify(state, null, 2)], { type: 'application/json' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = `toeic_vocab_backup_${getTodayKey()}.json`;
      a.click();
      URL.revokeObjectURL(url);
      showToast('バックアップを保存しました');
    }

    function importBackupJson(e) {
      const file = e.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = (ev) => {
        try {
          const imported = JSON.parse(ev.target.result);
          if (!imported || typeof imported !== 'object' || !imported.progress) {
            throw new Error('Invalid format');
          }
          state = {
            ...structuredClone(DEFAULT_STATE),
            ...imported,
            settings: { ...DEFAULT_STATE.settings, ...(imported.settings || {}) },
            stats: { ...DEFAULT_STATE.stats, ...(imported.stats || {}) },
          };
          saveState();
          applyTheme();
          showToast('バックアップを復元しました');
          renderHome();
        } catch (err) {
          showToast('無効なバックアップファイルです');
        }
      };
      reader.readAsText(file);
    }

    function confirmResetProgress() {
      showConfirm('学習履歴のリセット', 'すべての〇/△/×判定と学習記録をリセットします。よろしいですか？', () => {
        state.progress = {};
        state.stats = { dailyCounts: {} };
        saveState();
        showToast('学習履歴をリセットしました');
        renderHome();
      });
      

    // =========================================================================
    // 5. 初期化
    // =========================================================================
    window.addEventListener('DOMContentLoaded', () => {
      applyTheme();
      renderHome();
    });
  </script>
</body>
</html>
