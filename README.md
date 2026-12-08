
<!doctype html>
<html lang="ja">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<meta name="theme-color" content="#101827">
<title>LAX MENU AI</title>
<style>
:root{--bg:#f3f6fa;--ink:#172033;--muted:#64748b;--navy:#101827;--blue:#2563eb;--line:#e2e8f0;--white:#fff;--green:#15803d}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font-family:-apple-system,BlinkMacSystemFont,"Hiragino Kaku Gothic ProN","Noto Sans JP",sans-serif}
header{background:linear-gradient(135deg,#101827,#1e3a5f);color:white;padding:26px 18px 24px}
.wrap{max-width:760px;margin:auto}
.eyebrow{font-size:12px;letter-spacing:.12em;color:#bfdbfe;font-weight:700}
.brand{font-size:28px;font-weight:850;margin:5px 0}
.sub{font-size:13px;color:#dbeafe}
main{max-width:760px;margin:auto;padding:16px 14px 44px}
.panel,.menu-card{background:white;border:1px solid var(--line);border-radius:16px;padding:16px;margin-bottom:14px;box-shadow:0 3px 12px #0f172a08}
h2{font-size:17px;margin:0 0 14px}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.field{display:flex;flex-direction:column;gap:6px}
.field.full{grid-column:1/-1}
label{font-size:12px;font-weight:700;color:#475569}
input,select,textarea{font:inherit;width:100%;border:1px solid #cbd5e1;border-radius:10px;padding:11px;background:#fff;color:var(--ink);min-width:0}
input[type=number]{appearance:textfield}
.positions{display:grid;grid-template-columns:repeat(4,1fr);gap:8px}
.positions .field{min-width:0}
button{font:inherit;border:0;border-radius:11px;padding:12px 14px;font-weight:750;cursor:pointer}
.primary{background:var(--blue);color:white;width:100%;margin-top:14px}
.secondary{background:#eaf0ff;color:#1d4ed8}
.danger{background:#fee2e2;color:#991b1b}
.small{padding:8px 10px;font-size:12px}
.note{font-size:12px;color:var(--muted);line-height:1.6}
.summary{display:flex;justify-content:space-between;align-items:center;gap:10px;flex-wrap:wrap}
.total{font-size:22px;font-weight:850;color:var(--blue)}
#result{display:none}
.menu-card{padding:14px}
.card-head{display:flex;justify-content:space-between;gap:10px;align-items:center;margin-bottom:10px}
.tag{font-size:11px;background:#eff6ff;color:#1d4ed8;border-radius:30px;padding:5px 9px;font-weight:700}
.card-grid{display:grid;grid-template-columns:100px 1fr;gap:9px;margin-bottom:9px}
.card-grid label{display:block;margin-bottom:5px}
.card-actions{display:flex;justify-content:flex-end;gap:7px;margin-top:8px}
.actions{display:grid;grid-template-columns:1fr 1fr;gap:8px}
.actions button{width:100%}
.empty{color:var(--muted);text-align:center;padding:24px}
footer{text-align:center;color:#94a3b8;font-size:11px;padding:18px}
@media(max-width:420px){
.grid{grid-template-columns:1fr 1fr}
.positions{grid-template-columns:repeat(4,1fr)}
.card-grid{grid-template-columns:88px 1fr}
}
@media print{
body{background:white}
header{background:#fff;color:#111;padding:10px 0}
.eyebrow,.sub{color:#444}
main{padding:8px}
.panel.form-panel,.actions,.card-actions,.no-print,footer{display:none!important}
#result{display:block!important}
.menu-card{break-inside:avoid;box-shadow:none}
}
</style>
</head>
<body>
<header>
<div class="wrap">
<div class="eyebrow">LACROSSE PRACTICE PLANNER</div>
<div class="brand">LAX MENU AI</div>
<div class="sub">条件に合わせて練習メニューを組み立てる</div>
</div>
</header>
<main>
<section class="panel form-panel">
<h2>練習条件を入力</h2>
<div class="grid">
<div class="field">
<label for="minutes">練習時間（分）</label>
<input id="minutes" type="number" min="20" max="300" value="120">
</div>
<div class="field">
<label for="people">参加人数</label>
<input id="people" type="number" min="1" max="100" value="20">
</div>
<div class="field full">
<label>ポジション人数（合計が参加人数になるように入力）</label>
<div class="positions">
<div class="field"><label for="at">AT</label><input id="at" type="number" min="0" value="5"></div>
<div class="field"><label for="mf">MF</label><input id="mf" type="number" min="0" value="8"></div>
<div class="field"><label for="df">DF</label><input id="df" type="number" min="0" value="6"></div>
<div class="field"><label for="g">G</label><input id="g" type="number" min="0" value="1"></div>
</div>
</div>
<div class="field">
<label for="purpose">練習目的</label>
<select id="purpose">
<option value="balanced">総合・バランス</option>
<option value="basic">基礎力向上</option>
<option value="attack">攻撃力強化</option>
<option value="defense">守備力強化</option>
<option value="transition">切り替え・運動量</option>
</select>
</div>
<div class="field">
<label for="level">練習レベル</label>
<select id="level">
<option>混合</option>
<option>初心者中心</option>
<option>経験者中心</option>
</select>
</div>
</div>
<button class="primary" id="generate">練習メニューを作成</button>
<p class="note">現在はAPI不要のルールベース試作版です。入力条件に合わせて練習種目と時間配分を調整します。</p>
</section>
<section id="result">
<div class="panel">
<div class="summary">
<div>
<h2 style="margin:0">作成した練習メニュー</h2>
<div class="note" id="condition"></div>
</div>
<div class="total" id="total">120分</div>
</div>
<p class="note" id="validation"></p>
</div>
<div id="menus"></div>
<div class="panel no-print">
<div class="actions">
<button class="secondary" id="add">＋ メニュー追加</button>
<button class="secondary" id="regen">↻ 再生成</button>
<button class="secondary" id="save">保存</button>
<button class="secondary" id="load">保存データ読込</button>
<button class="secondary" id="pdf">PDF・印刷</button>
<button class="danger" id="clear">全削除</button>
</div>
<p class="note">保存データはこのブラウザ内に保存されます。端末やブラウザを変えると引き継がれない場合があります。PDF・印刷から「PDFとして保存」を選べます。</p>
</div>
</section>
<div class="panel empty" id="welcome">条件を入力して「練習メニューを作成」を押してください。</div>
</main>
<footer>LAX MENU AI · Prototype 0.1 · Local rule-based planner</footer>
<script>
const $=id=>document.getElementById(id);
let items=[];
const library={
warm:{name:"ウォーミングアップ",detail:"ジョグ、動的ストレッチ、ラクロスの動作を入れて身体を温める。"},
pass:{name:"パスキャッチ",detail:"左右両手で短いパスから始め、動きながら正確にパスをつなぐ。"},
square:{name:"スクエアパス",detail:"パス後に次の場所へ移動。視野とキャッチ前の準備を意識する。"},
gb:{name:"グラウンドボール",detail:"正面・左右のボールに反応し、低い姿勢で拾って次のプレーにつなげる。"},
keep:{name:"鳥籠",detail:"少人数でボールを保持。サポートの角度、声、素早い判断を意識する。"},
one:{name:"1on1",detail:"攻守に分かれて対人練習。オフェンスは仕掛け、ディフェンスは足を動かして対応する。"},
two:{name:"2on2",detail:"数的優位・不利の状況でサポートとコミュニケーションを確認する。"},
shot:{name:"ショット練習",detail:"左右・異なる位置からフォームとコースを意識して打つ。"},
transition:{name:"トランジション",detail:"攻守の切り替えを速くし、走りながら状況判断する。"},
six:{name:"6on6",detail:"セットオフェンスとチームディフェンスを確認。テーマを決めて実施する。"},
game:{name:"実戦形式",detail:"試合に近い状況で実施。練習テーマを意識し、終了後に短く振り返る。"},
cool:{name:"クールダウン・振り返り",detail:"軽い整理運動と振り返り。良かった点と次回の課題を共有する。"}
};
function distribute(total,weights){
let sum=weights.reduce((a,b)=>a+b,0);
let raw=weights.map(w=>total*w/sum);
let out=raw.map(Math.floor);
let left=total-out.reduce((a,b)=>a+b,0);
for(let i=0;i<left;i++)out[i%out.length]++;
return out;
}
function makePlan(){
const mins=Number($("minutes").value);
const people=Number($("people").value);
const pos=["at","mf","df","g"].reduce((s,id)=>s+Number($(id).value||0),0);
if(!Number.isInteger(mins)||mins<20||mins>300){
alert("練習時間は20〜300分で入力してください。");return;
}
if(!Number.isInteger(people)||people<1||people>100){
alert("参加人数は1〜100人で入力してください。");return;
}
if(pos!==people){
alert("AT・MF・DF・Gの合計（"+pos+"人）と参加人数（"+people+"人）が一致していません。");return;
}
let keys=["warm","pass","gb","keep","one","two","shot","six","game","cool"];
let purpose=$("purpose").value;
if(purpose==="basic")keys=["warm","pass","square","gb","keep","one","shot","game","cool"];
if(purpose==="attack")keys=["warm","pass","keep","one","two","shot","six","game","cool"];
if(purpose==="defense")keys=["warm","pass","gb","one","two","six","game","cool"];
if(purpose==="transition")keys=["warm","pass","gb","transition","two","six","game","cool"];
let weights=keys.map(k=>({warm:10,cool:5,pass:12,square:8,gb:12,keep:10,one:12,two:12,shot:12,transition:14,six:18,game:16}[k]||10));
let durations=distribute(mins,weights);
items=keys.map((k,i)=>({
id:crypto.randomUUID?crypto.randomUUID():String(Date.now()+i),
name:library[k].name,
minutes:durations[i],
people:Math.min(people,k==="six"||k==="game"?12:people),
sets:k==="one"||k==="two"||k==="shot"?"左右・複数セット":"",
detail:library[k].detail
}));
render();
$("validation").textContent="ポジション合計："+pos+"人（参加人数と一致）／人数配分は目安です。";
}
function esc(s){
return String(s).replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));
}
function render(){
$("welcome").style.display=items.length?"none":"block";
$("result").style.display=items.length?"block":"none";
$("condition").textContent=`${$("minutes").value}分・${$("people").value}人｜目的：${$("purpose").selectedOptions[0].text}`;
$("total").textContent=items.reduce((s,x)=>s+(Number(x.minutes)||0),0)+"分";
$("menus").innerHTML="";
items.forEach((it,i)=>{
const el=document.createElement("article");
el.className="menu-card";
el.innerHTML=`<div class="card-head"><strong>${i+1}. ${esc(it.name)}</strong><span class="tag">MENU ${String(i+1).padStart(2,"0")}</span></div>
<div class="card-grid"><div><label>時間（分）</label><input type="number" min="1" data-i="${i}" data-k="minutes" value="${Number(it.minutes)||1}"></div><div><label>参加人数（目安）</label><input type="number" min="1" data-i="${i}" data-k="people" value="${Number(it.people)||1}"></div></div>
<div class="field"><label>メニュー名</label><input data-i="${i}" data-k="name" value="${esc(it.name)}"></div>
<div class="field" style="margin-top:9px"><label>セット・回数</label><input data-i="${i}" data-k="sets" value="${esc(it.sets||"")}" placeholder="例：30秒×5本・2セット"></div>
<div class="field" style="margin-top:9px"><label>説明・意識すること</label><textarea rows="3" data-i="${i}" data-k="detail">${esc(it.detail)}</textarea></div>
<div class="card-actions no-print"><button class="danger small" data-delete="${i}">削除</button></div>`;
$("menus").appendChild(el);
});
$("menus").querySelectorAll("[data-i]").forEach(inp=>inp.addEventListener("change",e=>{
let i=+e.target.dataset.i,k=e.target.dataset.k;
items[i][k]=k==="minutes"||k==="people"?Number(e.target.value):e.target.value;
render();
}));
$("menus").querySelectorAll("[data-delete]").forEach(b=>b.addEventListener("click",()=>{
items.splice(+b.dataset.delete,1);
render();
}));
}
$("generate").onclick=makePlan;
$("regen").onclick=makePlan;
$("add").onclick=()=>{
items.push({id:String(Date.now()),name:"追加メニュー",minutes:5,people:Number($("people").value)||1,sets:"",detail:"内容を入力してください。"});
render();
};
$("save").onclick=()=>{
localStorage.setItem("lax-menu-ai-plan",JSON.stringify({items,inputs:{minutes:$("minutes").value,people:$("people").value,at:$("at").value,mf:$("mf").value,df:$("df").value,g:$("g").value,purpose:$("purpose").value,level:$("level").value}}));
alert("このブラウザに保存しました。");
};
$("load").onclick=()=>{
let raw=localStorage.getItem("lax-menu-ai-plan");
if(!raw){alert("保存データがありません。");return;}
try{
let d=JSON.parse(raw);
items=d.items||[];
Object.entries(d.inputs||{}).forEach(([k,v])=>$(k).value=v);
render();
}catch(e){alert("保存データを読み込めませんでした。");}
};
$("pdf").onclick=()=>window.print();
$("clear").onclick=()=>{
if(confirm("表示中のメニューをすべて削除しますか？")){
items=[];
render();
}
};
</script>
</body>
</html>
