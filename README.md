
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Food Bill Template Studio — 65 Designs</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@500;700&family=Bebas+Neue&family=Dancing+Script:wght@600&family=Poppins:wght@400;600&display=swap" rel="stylesheet">
<script src="https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
<style>
  :root{
    --app-bg:#F3F4F7;
    --app-card:#FFFFFF;
    --app-line:#E3E5EC;
    --app-ink:#1B1E27;
    --app-muted:#6B7080;
    --app-accent:#4F46E5;
    --app-accent-dim:#4038C4;
    --radius:12px;
  }
  *,*::before,*::after{box-sizing:border-box;}
  body{margin:0;background:var(--app-bg);color:var(--app-ink);font-family:'Segoe UI',Roboto,Arial,sans-serif;}
  h1,h2,h3{margin:0;}
  input,select,button,textarea{font-family:inherit;font-size:.9rem;}
  button{cursor:pointer;}

  /* ---------------- app bar ---------------- */
  .appbar{background:#14162280;background:#14162A;color:#fff;padding:18px 28px;display:flex;align-items:center;justify-content:space-between;flex-wrap:wrap;gap:8px;}
  .appbar h1{font-size:1.25rem;font-weight:700;}
  .appbar p{margin:2px 0 0;color:#A9ACC4;font-size:.82rem;}

  /* ---------------- layout ---------------- */
  .layout{display:grid;grid-template-columns:360px 1fr;gap:22px;padding:22px 28px 60px;align-items:start;}
  .layout > *{min-width:0;}
  @media (max-width:1080px){ .layout{grid-template-columns:1fr;} }

  .panel{background:var(--app-card);border:1px solid var(--app-line);border-radius:var(--radius);position:sticky;top:18px;max-height:calc(100vh - 36px);overflow-y:auto;}
  @media (max-width:1080px){ .panel{position:static;max-height:none;} }

  .pcard{border-bottom:1px solid var(--app-line);padding:18px 20px;}
  .pcard:last-child{border-bottom:none;}
  .pcard h2{font-size:.72rem;text-transform:uppercase;letter-spacing:.08em;color:var(--app-accent);margin-bottom:14px;display:flex;align-items:center;gap:8px;}
  .pcard h2 i{width:18px;height:18px;border-radius:50%;background:var(--app-accent);display:inline-flex;align-items:center;justify-content:center;font-style:normal;font-size:.65rem;color:#fff;}

  .field{margin-bottom:10px;}
  .field label{display:block;font-size:.72rem;color:var(--app-muted);margin-bottom:4px;}
  .field input, .field select, .field textarea{
    width:100%;padding:8px 10px;border:1px solid var(--app-line);border-radius:8px;background:#FAFAFC;color:var(--app-ink);
  }
  .field input:focus, .field select:focus, .field textarea:focus{outline:2px solid var(--app-accent);outline-offset:1px;background:#fff;}
  .field textarea{resize:vertical;min-height:42px;}
  .row2{display:grid;grid-template-columns:1fr 1fr;gap:10px;}

  .link-btn{background:none;border:none;color:var(--app-accent);font-size:.78rem;padding:4px 0;text-decoration:underline;}
  .btn{background:var(--app-accent);color:#fff;border:none;border-radius:8px;padding:9px 14px;font-weight:600;font-size:.82rem;transition:background .2s ease;}
  .btn:disabled{opacity:.6;cursor:wait;}
  .btn:hover{background:var(--app-accent-dim);}
  .btn-outline{background:#fff;color:var(--app-ink);border:1px solid var(--app-line);border-radius:8px;padding:9px 14px;font-size:.82rem;font-weight:600;}
  .btn-outline:hover{border-color:var(--app-accent);color:var(--app-accent);}
  .btn-sm{padding:6px 10px;font-size:.76rem;border-radius:6px;}

  #addRestaurantForm{display:none;margin-top:8px;padding:12px;background:#F6F6FC;border:1px dashed var(--app-line);border-radius:8px;}

  .add-row{display:flex;gap:8px;align-items:flex-end;margin-bottom:6px;flex-wrap:wrap;}
  .add-row .field{flex:1;min-width:120px;margin-bottom:0;}
  .qty-field{max-width:80px;}

  #customItemForm{display:none;margin-top:8px;}

  table.editor{width:100%;border-collapse:collapse;font-size:.82rem;margin-top:10px;}
  table.editor th{text-align:left;font-size:.68rem;text-transform:uppercase;color:var(--app-muted);padding:4px 6px;border-bottom:1px solid var(--app-line);}
  table.editor td{padding:5px 6px;border-bottom:1px solid #F0F0F5;vertical-align:middle;}
  table.editor input{width:100%;padding:5px 6px;border:1px solid var(--app-line);border-radius:6px;background:#FAFAFC;}
  table.editor .rmBtn{background:#FEECEC;color:#C0392B;border:none;border-radius:6px;width:26px;height:26px;font-size:.85rem;}
  .items-empty-note{font-size:.78rem;color:var(--app-muted);padding:10px 0;text-align:center;}

  .chip-row{display:flex;gap:6px;flex-wrap:wrap;margin:6px 0 10px;}
  .gst-chip{border:1px solid var(--app-line);background:#fff;border-radius:16px;padding:5px 12px;font-size:.76rem;}
  .gst-chip.active{background:var(--app-accent);border-color:var(--app-accent);color:#fff;}

  .summary{background:#F6F6FC;border-radius:8px;padding:12px 14px;font-size:.84rem;}
  .summary div{display:flex;justify-content:space-between;padding:3px 0;color:var(--app-muted);}
  .summary div span:last-child{color:var(--app-ink);font-weight:600;}
  .summary .grandline{border-top:1px solid var(--app-line);margin-top:6px;padding-top:8px;}
  .summary .grandline span{color:var(--app-ink) !important;font-size:1rem;font-weight:700;}

  /* ---------------- workspace ---------------- */
  .workspace{display:flex;flex-direction:column;gap:22px;}
  .gallery-card{background:var(--app-card);border:1px solid var(--app-line);border-radius:var(--radius);padding:20px;}
  .gallery-card h2{font-size:1rem;margin-bottom:2px;}
  .gallery-card p.hint{color:var(--app-muted);font-size:.82rem;margin:0 0 16px;}
  .font-hint{font-size:.72rem;color:var(--app-muted);margin-top:8px;line-height:1.4;}
  .cat-block{margin-bottom:16px;}
  .cat-title{
    font-size:.7rem;text-transform:uppercase;letter-spacing:.08em;color:var(--app-muted);margin-bottom:8px;
    cursor:pointer;display:flex;align-items:center;justify-content:space-between;user-select:none;
    padding:6px 2px;border-radius:6px;transition:background .15s;
  }
  .cat-title:hover{background:#F2F2F7;}
  .cat-title .cat-title-left{display:flex;align-items:center;gap:6px;}
  .cat-title .cat-count{font-weight:400;color:var(--app-muted);text-transform:none;letter-spacing:0;}
  .cat-title .cat-chevron{transition:transform .2s ease;font-size:.8rem;}
  .cat-block.collapsed .cat-title .cat-chevron{transform:rotate(-90deg);}
  .cat-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(148px,1fr));gap:10px;overflow:hidden;transition:max-height .25s ease;}
  .cat-block.collapsed .cat-grid{display:none;}
  .tpl-btn{
    border:2px solid var(--app-line);background:#fff;border-radius:10px;padding:10px;text-align:left;
    display:flex;flex-direction:column;gap:6px;transition:border-color .2s ease, transform .2s ease;
  }
  .tpl-btn:hover{transform:translateY(-2px);}
  .tpl-btn.active{border-color:var(--app-accent);box-shadow:0 0 0 3px rgba(79,70,229,.15);}
  .tpl-btn .tpl-top{display:flex;align-items:center;gap:8px;}
  .tpl-btn .tpl-icon{font-size:1.2rem;}
  .tpl-btn .tpl-name{font-size:.8rem;font-weight:600;line-height:1.2;}
  .tpl-btn .tpl-swatch{width:100%;height:6px;border-radius:4px;}

  .preview-card{background:var(--app-card);border:1px solid var(--app-line);border-radius:var(--radius);padding:20px;}
  .preview-toolbar{display:flex;align-items:center;justify-content:space-between;flex-wrap:wrap;gap:12px;margin-bottom:18px;}
  .toolbar-actions{display:flex;gap:10px;flex-wrap:wrap;}
  .side-toggle{display:inline-flex;background:#F0F0F5;border-radius:20px;padding:3px;}
  .side-toggle button{border:none;background:none;padding:7px 16px;border-radius:16px;font-size:.8rem;font-weight:600;color:var(--app-muted);}
  .side-toggle button.active{background:#fff;color:var(--app-ink);box-shadow:0 1px 3px rgba(0,0,0,.12);}
  .preview-stage{display:flex;justify-content:center;padding:30px;background:repeating-linear-gradient(45deg,#F7F7FA,#F7F7FA 10px,#F1F1F6 10px,#F1F1F6 20px);border-radius:10px;overflow-x:auto;}

  /* ---------------- bill component ---------------- */
  .bill{
    font-family:var(--fb);background:#FFFFFF;color:var(--text);position:relative;
    box-shadow:0 8px 30px rgba(0,0,0,.12);
  }
  .bill[data-shape="receipt"]{width:320px;padding:24px 20px;}
  .bill[data-shape="a5"]{width:420px;padding:30px 32px;border-radius:4px;}
  .bill[data-shape="card"]{width:380px;padding:26px 24px;border-radius:20px;}

  /* border-design system: distinctiveness lives here, never in fill color */
  .bill[data-borderstyle="thin"]{border:1px solid var(--accent);}
  .bill[data-borderstyle="thick"]{border:3px solid var(--accent);}
  .bill[data-borderstyle="double"]{border:6px double var(--accent);}
  .bill[data-borderstyle="dashed-frame"]{border:2px dashed var(--accent);}
  .bill[data-borderstyle="corners"]{border:none;}
  .corner{position:absolute;width:16px;height:16px;border:2px solid var(--accent);}
  .corner.tl{top:8px;left:8px;border-right:none;border-bottom:none;}
  .corner.tr{top:8px;right:8px;border-left:none;border-bottom:none;}
  .corner.bl{bottom:8px;left:8px;border-right:none;border-top:none;}
  .corner.br{bottom:8px;right:8px;border-left:none;border-top:none;}

  .hdr-name{font-family:var(--fh);font-size:1.35rem;font-weight:700;line-height:1.15;color:var(--text);}
  .hdr-name.script{font-family:'Dancing Script',cursive;font-size:1.9rem;font-weight:600;}
  .bill[data-side="b"] .hdr-name{text-transform:uppercase;letter-spacing:.06em;}
  .bill[data-side="b"] .hdr-name.script{text-transform:none;letter-spacing:normal;}
  .hdr-type{font-size:.72rem;color:var(--muted);text-transform:uppercase;letter-spacing:.05em;margin-top:2px;}
  .hdr-addr{font-size:.76rem;color:var(--muted);margin-top:6px;line-height:1.4;}
  .hdr-billno{font-size:.76rem;font-weight:700;margin-top:4px;color:var(--text);}
  .hdr-contact{font-size:.72rem;color:var(--muted);margin-top:3px;}

  .hdr-stack{display:flex;flex-direction:column;align-items:center;text-align:center;gap:2px;}
  .hdr-split-row{display:flex;justify-content:space-between;align-items:flex-start;gap:14px;}
  .hdr-split-left{display:flex;flex-direction:column;}
  .hdr-split-right{text-align:right;padding-top:4px;}
  .hdr-banner{text-align:center;padding:14px 0;margin-bottom:14px;border-top:3px solid var(--accent);border-bottom:3px solid var(--accent);}
  .hdr-banner .hdr-name{font-size:1.5rem;}
  .hdr-sub{text-align:center;margin-top:-4px;}

  .bill-divider{height:1px;margin:14px 0;background:var(--accent);opacity:.55;}
  .bill-divider[data-style="dashed"]{background:none;border-top:1.5px dashed var(--accent);height:0;}
  .bill-divider[data-style="dotted"]{background:none;border-top:2px dotted var(--accent);height:0;}
  .bill-divider[data-style="solid"]{height:2px;}
  .bill-divider[data-style="zigzag"]{
    height:9px;background:
      linear-gradient(135deg, var(--accent) 25%, transparent 25.5%) 0 0/9px 9px,
      linear-gradient(-135deg, var(--accent) 25%, transparent 25.5%) 0 0/9px 9px;
    background-repeat:repeat-x;opacity:1;
  }

  .bill-meta{display:grid;grid-template-columns:1fr 1fr;gap:8px 14px;font-size:.78rem;}
  .meta-item{display:flex;flex-direction:column;}
  .meta-k{font-size:.62rem;text-transform:uppercase;letter-spacing:.06em;color:var(--muted);}
  .meta-v{font-weight:600;margin-top:1px;color:var(--text);}
  .span2{grid-column:1/-1;}

  .items-lines .il-row{display:grid;grid-template-columns:2.2fr .6fr .9fr .9fr;gap:4px;padding:4px 0;font-size:.8rem;color:var(--text);}
  .items-lines .il-head{font-size:.66rem;text-transform:uppercase;letter-spacing:.04em;color:var(--muted);border-bottom:1px solid var(--accent);padding-bottom:6px;margin-bottom:2px;}
  .il-row span:nth-child(2), .il-row span:nth-child(3), .il-row span:nth-child(4){text-align:right;}

  table.items-grid-table{width:100%;border-collapse:collapse;font-size:.8rem;border-color:#000;}
  table.items-grid-table th{border-bottom:2px solid var(--accent);color:var(--text);text-align:left;padding:6px 8px;font-size:.68rem;text-transform:uppercase;letter-spacing:.06em;}
  table.items-grid-table th:nth-child(2), table.items-grid-table th:nth-child(3), table.items-grid-table th:nth-child(4){text-align:right;}
  table.items-grid-table td{padding:6px 8px;border-bottom:1px solid rgba(0,0,0,.08);color:var(--text);}
  table.items-grid-table td:nth-child(2), table.items-grid-table td:nth-child(3), table.items-grid-table td:nth-child(4){text-align:right;}

  .items-cards{display:flex;flex-wrap:wrap;gap:8px;}
  .item-card{border:1px solid var(--accent);border-radius:10px;padding:8px 10px;flex:1 1 calc(50% - 8px);min-width:120px;}
  .ic-name{font-weight:700;font-size:.8rem;margin-bottom:3px;color:var(--text);}
  .ic-row{display:flex;justify-content:space-between;font-size:.74rem;color:var(--muted);}
  .ic-amt{font-weight:700;color:var(--text);}

  .items-empty{font-size:.8rem;color:var(--muted);text-align:center;padding:14px 0;}

  .bill-totals{font-size:.82rem;}
  .tot-row{display:flex;justify-content:space-between;padding:3px 0;color:var(--muted);}
  .tot-row.grand{border-top:1.5px solid var(--accent);margin-top:6px;padding-top:8px;font-size:1.05rem;font-weight:700;color:var(--text);}
  .tot-row.grand span:last-child{color:var(--accent);}

  .tax-note{font-size:.68rem;text-transform:uppercase;letter-spacing:.05em;color:var(--muted);text-align:center;margin:8px 0 4px;}

  .bill-footer{margin-top:16px;text-align:center;}
  .paid-row{font-weight:700;margin-bottom:10px;color:var(--text);}
  .footer-note{font-size:.78rem;font-weight:700;color:var(--text);}
  .footer-time{font-size:.72rem;color:var(--muted);margin-top:4px;}

  .print-btn{display:inline-flex;align-items:center;gap:6px;}

  @media print{
    body *{visibility:hidden;}
    #billPreview, #billPreview *{visibility:visible;}
    #billPreview{position:absolute;left:0;top:0;width:100%;display:flex;justify-content:center;}
    .bill{box-shadow:none;}
  }
</style>
</head>
<body>

<div class="appbar">
  <div>
    <h1>🧾 Food Bill Template Studio</h1>
    <p>65 black &amp; white bill designs across restaurants, cafés, bars &amp; more · city-wise restaurants · auto-fill details · instant GST calculation</p>
  </div>
</div>

<div class="layout">

  <!-- ================= CONTROL PANEL ================= -->
  <aside class="panel" id="controlPanel">

    <div class="pcard">
      <h2><i>1</i>Restaurant</h2>
      <div class="field">
        <label>Filter by city</label>
        <select id="cityFilterSelect"></select>
      </div>
      <div class="field">
        <label>Select or add a restaurant</label>
        <select id="restaurantSelect"></select>
      </div>

      <div id="addRestaurantForm">
        <div class="field"><label>Name</label><input id="newName" placeholder="e.g. Sunrise Café"></div>
        <div class="field"><label>Business type</label><input id="newType" placeholder="e.g. Café"></div>
        <div class="field"><label>City</label><select id="newCity"></select></div>
        <div class="field"><label>Address</label><textarea id="newAddress" placeholder="Shop / street (city added automatically)"></textarea></div>
        <div class="row2">
          <div class="field"><label>Phone</label><input id="newPhone" placeholder="98765 43210"></div>
          <div class="field"><label>GSTIN</label><input id="newGSTIN" placeholder="23ABCDE1234F1Z5"></div>
        </div>
        <div class="field"><label>FSSAI No.</label><input id="newFSSAI" placeholder="12345678901234"></div>
        <button class="btn btn-sm" id="saveRestaurantBtn">Save &amp; use this restaurant</button>
      </div>

      <div class="field"><label>Business type</label><input id="restType"></div>
      <div class="field"><label>Address</label><textarea id="restAddress"></textarea></div>
      <div class="row2">
        <div class="field"><label>Phone</label><input id="restPhone"></div>
        <div class="field"><label>GSTIN</label><input id="restGSTIN"></div>
      </div>
      <div class="field"><label>FSSAI No.</label><input id="restFSSAI"></div>
    </div>

    <div class="pcard">
      <h2><i>2</i>Bill details</h2>
      <div class="row2">
        <div class="field"><label>Bill no.</label><input id="billNo"></div>
        <div class="field"><label>Table no.</label><input id="tableNo" placeholder="e.g. 12"></div>
      </div>
      <div class="row2">
        <div class="field"><label>Date</label><input id="billDate" type="date"></div>
        <div class="field"><label>Time</label><input id="billTime" type="time"></div>
      </div>
      <div class="row2">
        <div class="field"><label>Customer name</label><input id="customerName" placeholder="Optional"></div>
        <div class="field"><label>Paid by</label>
          <select id="paymentMode">
            <option>Cash</option><option>Card</option><option>UPI</option><option>Online</option>
          </select>
        </div>
      </div>
      <div class="field"><label>Footer / thank-you message</label><input id="footerMessage" placeholder="e.g. Thanks for your visit! Happy journey"></div>
    </div>

    <div class="pcard">
      <h2><i>3</i>Items</h2>
      <div class="add-row">
        <div class="field"><label>Choose item</label>
          <select id="menuSelect"></select>
        </div>
        <div class="field qty-field"><label>Price</label><input id="menuPrice" type="number" min="0" step="0.01"></div>
        <div class="field qty-field"><label>Qty</label><input id="menuQty" type="number" min="1" value="1"></div>
        <button class="btn btn-sm" id="addItemBtn">Add</button>
      </div>
      <button class="link-btn" id="toggleCustomItem">+ Add a custom item</button>
      <div id="customItemForm">
        <div class="add-row">
          <div class="field"><label>Item name</label><input id="customName" placeholder="e.g. Special Thali"></div>
          <div class="field qty-field"><label>Price</label><input id="customPrice" type="number" min="0" step="0.01"></div>
          <div class="field qty-field"><label>Qty</label><input id="customQty" type="number" min="1" value="1"></div>
          <button class="btn btn-sm" id="addCustomBtn">Add</button>
        </div>
      </div>

      <table class="editor" id="itemsEditorTable">
        <thead><tr><th>Item</th><th>Qty</th><th>Price</th><th>Amt</th><th></th></tr></thead>
        <tbody id="itemsEditorBody"></tbody>
      </table>
      <div class="items-empty-note" id="itemsEmptyNote">No items yet — add one above.</div>
    </div>

    <div class="pcard">
      <h2><i>4</i>Charges &amp; total</h2>
      <div class="field">
        <label>GST % (applied as CGST @ X% + SGST @ X%)</label>
        <input id="gstPercent" type="number" min="0" max="100" step="0.5" value="5">
      </div>
      <div class="chip-row" id="gstChips">
        <button class="gst-chip" data-gst="0">0%</button>
        <button class="gst-chip" data-gst="2.5">2.5%</button>
        <button class="gst-chip" data-gst="5">5%</button>
        <button class="gst-chip" data-gst="9">9%</button>
        <button class="gst-chip" data-gst="14">14%</button>
      </div>
      <div class="row2">
        <div class="field"><label>Discount %</label><input id="discountPercent" type="number" min="0" max="100" step="0.5" value="0"></div>
        <div class="field"><label>Non-taxable amount</label><input id="nonTaxable" type="number" min="0" step="0.01" value="0"></div>
      </div>

      <div class="summary">
        <div><span>Subtotal</span><span id="sumSubtotal">₹0.00</span></div>
        <div><span>Discount</span><span id="sumDiscount">₹0.00</span></div>
        <div><span>CGST</span><span id="sumCgst">₹0.00</span></div>
        <div><span>SGST</span><span id="sumSgst">₹0.00</span></div>
        <div><span>Round off</span><span id="sumRound">₹0.00</span></div>
        <div><span>Total GST</span><span id="sumTotalGst">₹0.00</span></div>
        <div><span>Non-taxable</span><span id="sumNonTax">₹0.00</span></div>
        <div class="grandline"><span>Grand total</span><span id="sumGrand">₹0.00</span></div>
      </div>
    </div>

    <div class="pcard">
      <h2><i>5</i>Font</h2>
      <div class="field">
        <label>Bill font family</label>
        <select id="fontSelect"></select>
      </div>
      <p class="font-hint">Overrides every template's default font pairing with the one you pick here. Choose "Use template's own font" to go back to each design's original look.</p>
    </div>

  </aside>

  <!-- ================= WORKSPACE ================= -->
  <main class="workspace">

    <div class="gallery-card">
      <h2>Choose a template</h2>
      <p class="hint">65 black &amp; white designs across restaurants, cafés, cloud kitchens, fine dining, bars, street food, sweets, desserts, juice bars and catering. Click any card to preview it with your live bill data.</p>
      <div id="galleryRoot"></div>
    </div>

    <div class="preview-card">
      <div class="preview-toolbar">
        <div class="side-toggle" id="sideToggle">
          <button data-side="a" class="active">Side A · Standard</button>
          <button data-side="b">Side B · Creative</button>
        </div>
        <div class="toolbar-actions">
          <button class="btn-outline print-btn" id="printBtn">🖨️ Print</button>
          <button class="btn print-btn" id="downloadBtn">⬇️ Download Bill (PDF)</button>
        </div>
      </div>
      <div class="preview-stage">
        <div id="billPreview"></div>
      </div>
    </div>

  </main>
</div>

<script>
(function(){

  /* ============ DATA: restaurants ============ */
  var restaurants = [
    {name:"Chai Point Tapri", type:"Tea Stall", address:"Shop 4, Station Road, Indore", city:"Indore", phone:"98765 43210", gstin:"23ABCDE1234F1Z5", fssai:"12345678901234"},
    {name:"Raju's Chaat Corner", type:"Street Food Stall", address:"Near City Bus Stand, MG Road, Indore", city:"Indore", phone:"98765 11223", gstin:"23PQRSX5678L1Z9", fssai:"12345698765432"},
    {name:"Highway Dhaba", type:"Dhaba", address:"NH-12, Hoshangabad Road, Bhopal", city:"Bhopal", phone:"98765 55667", gstin:"23DHABA1234M1Z2", fssai:"12398765432109"},
    {name:"Udupi Grand Mess", type:"South Indian Restaurant", address:"Napier Town Main Road, Jabalpur", city:"Jabalpur", phone:"98765 22334", gstin:"23UDUPI5678N1Z6", fssai:"12312312312312"},
    {name:"Brew & Bean Café", type:"Café", address:"Shankar Nagar, Pandri, Raipur", city:"Raipur", phone:"98765 99887", gstin:"23BREW98765P1Z3", fssai:"12345612345678"},
    {name:"Sweet Treats Bakery", type:"Bakery", address:"Nehru Nagar Square, Bhilai", city:"Bhilai", phone:"98765 33445", gstin:"23SWEET4321Q1Z8", fssai:"12309876543210"},
    {name:"Cloud Nine Kitchen", type:"Cloud Kitchen", address:"Scheme 78, Indore", city:"Indore", phone:"98765 66778", gstin:"23CLOUD1122R1Z4", fssai:"12345098765432"},
    {name:"Burger Blast", type:"Fast Food Outlet", address:"Vyapar Vihar Road, Bilaspur", city:"Bilaspur", phone:"98765 88990", gstin:"23BURGR6655S1Z1", fssai:"12376543210987"},
    {name:"Pizza Parlor", type:"Fast Food Outlet", address:"Sitabuldi Main Road, Nagpur", city:"Nagpur", phone:"98765 44556", gstin:"23PIZZA7788T1Z7", fssai:"12345678912345"},
    {name:"Spice Garden Restaurant", type:"Family Restaurant", address:"Rajapeth Main Road, Amravati", city:"Amravati", phone:"98765 77889", gstin:"23SPICE3344U1Z0", fssai:"12398712345678"},
    {name:"Dragon Wok Chinese", type:"Chinese Restaurant", address:"New Market, TT Nagar, Bhopal", city:"Bhopal", phone:"98765 12121", gstin:"23DRGN9988V1Z9", fssai:"12345611223344"},
    {name:"Sky Lounge Bar", type:"Rooftop Lounge", address:"Civil Lines, Nagpur", city:"Nagpur", phone:"98765 34343", gstin:"23SKYLG5566W1Z3", fssai:"12309911223344"},
    {name:"La Maison Fine Dine", type:"Fine Dining Restaurant", address:"VIP Road, Civil Lines, Raipur", city:"Raipur", phone:"98765 65656", gstin:"23LAMSN7788X1Z8", fssai:"12398765123456"},
    {name:"The Grand Regal Hotel", type:"Luxury Hotel", address:"Wright Town, Jabalpur", city:"Jabalpur", phone:"0731-4001234", gstin:"23GRAND1234Y1Z1", fssai:"12345678123456"}
  ];

  /* ============ DATA: menu items ============ */
  var menu = [
    {group:"Beverages", items:[
      {name:"Masala Chai", price:15},{name:"Ginger Tea", price:15},{name:"Black Coffee", price:20},
      {name:"Cold Coffee", price:60},{name:"Cappuccino", price:80},{name:"Lassi (Sweet)", price:60},
      {name:"Masala Chaas", price:30},{name:"Plain Chaas", price:25},{name:"Fresh Lime Soda", price:40},
      {name:"Mango Juice", price:70},{name:"Watermelon Juice", price:60},{name:"Sugarcane Juice", price:40},
      {name:"Mixed Fruit Juice", price:80},{name:"Mineral Water", price:20},{name:"Soft Drink", price:40}
    ]},
    {group:"Snacks & Starters", items:[
      {name:"Samosa", price:15},{name:"Kachori", price:15},{name:"Vada Pav", price:20},
      {name:"Pani Puri Plate", price:30},{name:"Paneer Tikka", price:220},{name:"Momos (Veg)", price:80},
      {name:"Momos (Chicken)", price:100},{name:"French Fries", price:90}
    ]},
    {group:"Vegetable Curries", items:[
      {name:"Paneer Butter Masala", price:240},{name:"Palak Paneer", price:220},{name:"Kadai Paneer", price:240},
      {name:"Malai Kofta", price:230},{name:"Paneer Bhurji", price:200},{name:"Mix Veg Curry", price:160},
      {name:"Aloo Gobi", price:150},{name:"Aloo Matar", price:150},{name:"Bhindi Masala", price:160},
      {name:"Baingan Bharta", price:170},{name:"Chana Masala", price:160},{name:"Rajma Masala", price:160},
      {name:"Dum Aloo", price:170},{name:"Veg Kolhapuri", price:190},{name:"Dal Makhani", price:180},
      {name:"Dal Tadka", price:140}
    ]},
    {group:"Main Course", items:[
      {name:"Veg Thali", price:120},{name:"Non-Veg Thali", price:180},{name:"Butter Chicken", price:280},
      {name:"Veg Biryani", price:150},{name:"Chicken Biryani", price:220},
      {name:"Chole Bhature", price:90},{name:"Pav Bhaji", price:80},{name:"Masala Dosa", price:70},
      {name:"Idli Sambar", price:50},{name:"Vada Sambhar", price:40}
    ]},
    {group:"Breads", items:[
      {name:"Plain Roti", price:15},{name:"Chapati", price:15},{name:"Butter Roti", price:20},
      {name:"Missi Roti", price:25},{name:"Tandoori Roti", price:20},{name:"Tandoori Naan", price:35},
      {name:"Plain Naan", price:30},{name:"Butter Naan", price:35},{name:"Garlic Naan", price:45},
      {name:"Cheese Naan", price:60},{name:"Plain Paratha", price:30},{name:"Aloo Paratha", price:45},
      {name:"Laccha Paratha", price:40},{name:"Kulcha", price:35}
    ]},
    {group:"Sides", items:[
      {name:"Papad (Roasted)", price:20},{name:"Papad (Fried)", price:25},{name:"Green Salad", price:40},
      {name:"Kachumber Salad", price:50},{name:"Raita", price:50}
    ]},
    {group:"Fast Food", items:[
      {name:"Veg Burger", price:90},{name:"Chicken Burger", price:130},
      {name:"Margherita Pizza", price:199},{name:"Farmhouse Pizza", price:299}
    ]},
    {group:"Desserts & Sweets", items:[
      {name:"Gulab Jamun", price:40},{name:"Rasmalai", price:60},{name:"Rasgulla", price:40},
      {name:"Jalebi", price:40},{name:"Kaju Katli", price:80},{name:"Gajar Halwa", price:70},
      {name:"Moong Dal Halwa", price:80},{name:"Kheer", price:50},{name:"Ice Cream Sundae", price:80}
    ]}
  ];

  /* ============ DATA: 45 billing-style font families ============ */
  var fontGroups = [
    {group:"Sans-serif", items:[
      {value:"Arial", stack:"Arial,Helvetica,sans-serif"},
      {value:"Helvetica", stack:"Helvetica,Arial,sans-serif"},
      {value:"Verdana", stack:"Verdana,Geneva,sans-serif"},
      {value:"Tahoma", stack:"Tahoma,Geneva,sans-serif"},
      {value:"Trebuchet MS", stack:"'Trebuchet MS',sans-serif"},
      {value:"Segoe UI", stack:"'Segoe UI',sans-serif"},
      {value:"Calibri", stack:"Calibri,sans-serif"},
      {value:"Century Gothic", stack:"'Century Gothic',sans-serif"},
      {value:"Roboto", stack:"'Roboto',sans-serif", google:"Roboto:wght@400;700"},
      {value:"Open Sans", stack:"'Open Sans',sans-serif", google:"Open+Sans:wght@400;700"},
      {value:"Lato", stack:"'Lato',sans-serif", google:"Lato:wght@400;700"},
      {value:"Montserrat", stack:"'Montserrat',sans-serif", google:"Montserrat:wght@400;700"},
      {value:"Inter", stack:"'Inter',sans-serif", google:"Inter:wght@400;700"},
      {value:"Source Sans Pro", stack:"'Source Sans Pro',sans-serif", google:"Source+Sans+Pro:wght@400;700"},
      {value:"IBM Plex Sans", stack:"'IBM Plex Sans',sans-serif", google:"IBM+Plex+Sans:wght@400;700"},
      {value:"Nunito", stack:"'Nunito',sans-serif", google:"Nunito:wght@400;700"},
      {value:"Rubik", stack:"'Rubik',sans-serif", google:"Rubik:wght@400;700"},
      {value:"Work Sans", stack:"'Work Sans',sans-serif", google:"Work+Sans:wght@400;700"},
      {value:"Noto Sans", stack:"'Noto Sans',sans-serif", google:"Noto+Sans:wght@400;700"},
      {value:"Poppins", stack:"'Poppins',sans-serif"}
    ]},
    {group:"Serif", items:[
      {value:"Georgia", stack:"Georgia,serif"},
      {value:"Times New Roman", stack:"'Times New Roman',serif"},
      {value:"Cambria", stack:"Cambria,serif"},
      {value:"Garamond", stack:"Garamond,serif"},
      {value:"Palatino Linotype", stack:"'Palatino Linotype',serif"},
      {value:"Playfair Display", stack:"'Playfair Display',serif"},
      {value:"Merriweather", stack:"'Merriweather',serif", google:"Merriweather:wght@400;700"},
      {value:"PT Serif", stack:"'PT Serif',serif", google:"PT+Serif:wght@400;700"},
      {value:"Roboto Slab", stack:"'Roboto Slab',serif", google:"Roboto+Slab:wght@400;700"},
      {value:"Libre Baskerville", stack:"'Libre Baskerville',serif", google:"Libre+Baskerville:wght@400;700"}
    ]},
    {group:"Monospace (receipt style)", items:[
      {value:"Courier New", stack:"'Courier New',monospace"},
      {value:"Consolas", stack:"Consolas,monospace"},
      {value:"Lucida Console", stack:"'Lucida Console',monospace"},
      {value:"Roboto Mono", stack:"'Roboto Mono',monospace", google:"Roboto+Mono:wght@400;700"},
      {value:"IBM Plex Mono", stack:"'IBM Plex Mono',monospace", google:"IBM+Plex+Mono:wght@400;700"},
      {value:"Space Mono", stack:"'Space Mono',monospace", google:"Space+Mono:wght@400;700"},
      {value:"JetBrains Mono", stack:"'JetBrains Mono',monospace", google:"JetBrains+Mono:wght@400;700"},
      {value:"Courier Prime", stack:"'Courier Prime',monospace", google:"Courier+Prime:wght@400;700"},
      {value:"Inconsolata", stack:"'Inconsolata',monospace", google:"Inconsolata:wght@400;700"},
      {value:"Fira Mono", stack:"'Fira Mono',monospace", google:"Fira+Mono:wght@400;700"}
    ]},
    {group:"Display / accent", items:[
      {value:"Oswald", stack:"'Oswald',sans-serif", google:"Oswald:wght@400;700"},
      {value:"Bebas Neue", stack:"'Bebas Neue',sans-serif"},
      {value:"Dancing Script", stack:"'Dancing Script',cursive"},
      {value:"Quicksand", stack:"'Quicksand',sans-serif", google:"Quicksand:wght@400;700"},
      {value:"Josefin Sans", stack:"'Josefin Sans',sans-serif", google:"Josefin+Sans:wght@400;700"}
    ]}
  ];
  var FONT_LOOKUP = {};
  fontGroups.forEach(function(g){ g.items.forEach(function(f){ FONT_LOOKUP[f.value] = f; }); });

  /* ============ DATA: 15 "Restaurants & Casual" bill templates ============ */
  var templates = [
    {id:"t01", name:"Family Restaurant Invoice", category:"Restaurants & Casual", icon:"🍽️", shape:"a5", divider:"solid", header:"split", items:"grid", border:"thin",
     accent:"#000000", text:"#000000", muted:"#000000", fontHead:"'Playfair Display',serif", fontBody:"Verdana,sans-serif"},
    {id:"t02", name:"Chinese Fusion Bill", category:"Restaurants & Casual", icon:"🥢", shape:"a5", divider:"solid", header:"banner", items:"cards", border:"double",
     accent:"#000000", text:"#000000", muted:"#000000", fontHead:"'Playfair Display',serif", fontBody:"Verdana,sans-serif"},
    {id:"t03", name:"Rooftop Lounge Bar Tab", category:"Restaurants & Casual", icon:"🍸", shape:"card", divider:"dashed", header:"split", items:"lines", border:"corners",
     accent:"#000000", text:"#000000", muted:"#000000", fontHead:"'Poppins',sans-serif", fontBody:"'Poppins',sans-serif"},
    {id:"t04", name:"Multi-Cuisine Diner Bill", category:"Restaurants & Casual", icon:"🍲", shape:"a5", divider:"dotted", header:"stacked", items:"grid", border:"thick",
     accent:"#000000", text:"#000000", muted:"#000000", fontHead:"Georgia,serif", fontBody:"Tahoma,sans-serif"},
    {id:"t05", name:"Casual Bistro Check", category:"Restaurants & Casual", icon:"🍷", shape:"card", divider:"solid", header:"split", items:"lines", border:"thin",
     accent:"#000000", text:"#000000", muted:"#000000", fontHead:"'Trebuchet MS',sans-serif", fontBody:"'Trebuchet MS',sans-serif"},
    {id:"t06", name:"Grill House Steak Bill", category:"Restaurants & Casual", icon:"🥩", shape:"receipt", divider:"zigzag", header:"banner", items:"cards", border:"dashed-frame",
     accent:"#000000", text:"#000000", muted:"#000000", fontHead:"'Bebas Neue',sans-serif", fontBody:"Verdana,sans-serif"},
    {id:"t07", name:"Continental Restaurant Bill", category:"Restaurants & Casual", icon:"🍝", shape:"a5", divider:"solid", header:"stacked", items:"grid", border:"double",
     accent:"#000000", text:"#000000", muted:"#000000", fontHead:"Georgia,serif", fontBody:"Georgia,serif"},
    {id:"t08", name:"Sports Bar & Grill Tab", category:"Restaurants & Casual", icon:"🍺", shape:"card", divider:"dashed", header:"banner", items:"cards", border:"thick",
     accent:"#000000", text:"#000000", muted:"#000000", fontHead:"'Poppins',sans-serif", fontBody:"Verdana,sans-serif"},
    {id:"t09", name:"Seafood Shack Bill", category:"Restaurants & Casual", icon:"🦐", shape:"receipt", divider:"dotted", header:"split", items:"lines", border:"none",
     accent:"#000000", text:"#000000", muted:"#000000", fontHead:"'Trebuchet MS',sans-serif", fontBody:"Verdana,sans-serif"},
    {id:"t10", name:"Multi-Cuisine Family Diner", category:"Restaurants & Casual", icon:"🍛", shape:"a5", divider:"solid", header:"banner", items:"grid", border:"corners",
     accent:"#000000", text:"#000000", muted:"#000000", fontHead:"Tahoma,sans-serif", fontBody:"Tahoma,sans-serif"},
    {id:"t11", name:"Garden Café Restaurant Bill", category:"Restaurants & Casual", icon:"🌿", shape:"card", divider:"dotted", header:"stacked", items:"cards", border:"thin",
     accent:"#000000", text:"#000000", muted:"#000000", fontHead:"'Dancing Script',cursive", fontBody:"Verdana,sans-serif", scriptName:true},
    {id:"t12", name:"Buffet Restaurant Invoice", category:"Restaurants & Casual", icon:"🍱", shape:"a5", divider:"dashed", header:"split", items:"grid", border:"none",
     accent:"#000000", text:"#000000", muted:"#000000", fontHead:"'Trebuchet MS',sans-serif", fontBody:"Verdana,sans-serif"},
    {id:"t13", name:"Brewery & Kitchen Bill", category:"Restaurants & Casual", icon:"🍻", shape:"card", divider:"zigzag", header:"banner", items:"lines", border:"double",
     accent:"#000000", text:"#000000", muted:"#000000", fontHead:"'Bebas Neue',sans-serif", fontBody:"'Poppins',sans-serif"},
    {id:"t14", name:"Urban Diner Receipt", category:"Restaurants & Casual", icon:"🍔", shape:"receipt", divider:"solid", header:"stacked", items:"lines", border:"none",
     accent:"#000000", text:"#000000", muted:"#000000", fontHead:"Consolas,monospace", fontBody:"Consolas,monospace"},
    {id:"t15", name:"Terrace Restaurant Bill", category:"Restaurants & Casual", icon:"🌇", shape:"a5", divider:"dotted", header:"split", items:"cards", border:"dashed-frame",
     accent:"#000000", text:"#000000", muted:"#000000", fontHead:"'Poppins',sans-serif", fontBody:"Georgia,serif"},
    {id:"t16", name:"Artisan Coffee House Bill", category:"Cafés & Bakeries", icon:"☕", shape:"card", divider:"solid", header:"banner", items:"lines", border:"corners",
     accent:"#000000", text:"#000000", muted:"#000000", fontHead:"'PT Serif',serif", fontBody:"'Source Sans Pro',sans-serif"},
    {id:"t17", name:"Patisserie & Cake Studio Invoice", category:"Cafés & Bakeries", icon:"🍰", shape:"receipt", divider:"dashed", header:"stacked", items:"grid", border:"none",
     accent:"#000000", text:"#000000", muted:"#000000", fontHead:"'Dancing Script',cursive", fontBody:"Verdana,sans-serif"},
    {id:"t18", name:"Morning Brew Café Check", category:"Cafés & Bakeries", icon:"☕", shape:"a5", divider:"dotted", header:"split", items:"cards", border:"thin",
     accent:"#000000", text:"#000000", muted:"#000000", fontHead:"Garamond,serif", fontBody:"'Century Gothic',sans-serif"},
    {id:"t19", name:"Bakery Counter Receipt", category:"Cafés & Bakeries", icon:"🥐", shape:"card", divider:"zigzag", header:"banner", items:"lines", border:"thick",
     accent:"#000000", text:"#000000", muted:"#000000", fontHead:"'Space Mono',monospace", fontBody:"'Space Mono',monospace"},
    {id:"t20", name:"Cupcake Corner Bill", category:"Cafés & Bakeries", icon:"🧁", shape:"receipt", divider:"solid", header:"stacked", items:"grid", border:"double",
     accent:"#000000", text:"#000000", muted:"#000000", fontHead:"'Playfair Display',serif", fontBody:"Verdana,sans-serif"},
    {id:"t21", name:"Espresso Bar Tab", category:"Cafés & Bakeries", icon:"☕", shape:"a5", divider:"dashed", header:"split", items:"cards", border:"dashed-frame",
     accent:"#000000", text:"#000000", muted:"#000000", fontHead:"Georgia,serif", fontBody:"Georgia,serif"},
    {id:"t22", name:"Home Chef Delivery Bill", category:"Cloud Kitchen & Delivery", icon:"🛵", shape:"card", divider:"dotted", header:"banner", items:"lines", border:"corners",
     accent:"#000000", text:"#000000", muted:"#000000", fontHead:"'Poppins',sans-serif", fontBody:"'Poppins',sans-serif"},
    {id:"t23", name:"Cloud Kitchen Order Invoice", category:"Cloud Kitchen & Delivery", icon:"📦", shape:"receipt", divider:"zigzag", header:"stacked", items:"grid", border:"none",
     accent:"#000000", text:"#000000", muted:"#000000", fontHead:"'Trebuchet MS',sans-serif", fontBody:"'Trebuchet MS',sans-serif"},
    {id:"t24", name:"Late Night Delivery Receipt", category:"Cloud Kitchen & Delivery", icon:"🌙", shape:"a5", divider:"solid", header:"split", items:"cards", border:"thin",
     accent:"#000000", text:"#000000", muted:"#000000", fontHead:"Tahoma,sans-serif", fontBody:"Tahoma,sans-serif"},
    {id:"t25", name:"Meal Box Subscription Bill", category:"Cloud Kitchen & Delivery", icon:"🍱", shape:"card", divider:"dashed", header:"banner", items:"lines", border:"thick",
     accent:"#000000", text:"#000000", muted:"#000000", fontHead:"Consolas,monospace", fontBody:"Consolas,monospace"},
    {id:"t26", name:"Express Tiffin Service Invoice", category:"Cloud Kitchen & Delivery", icon:"🍛", shape:"receipt", divider:"dotted", header:"stacked", items:"grid", border:"double",
     accent:"#000000", text:"#000000", muted:"#000000", fontHead:"'Bebas Neue',sans-serif", fontBody:"Verdana,sans-serif"},
    {id:"t27", name:"Online Order Checkout Bill", category:"Cloud Kitchen & Delivery", icon:"📱", shape:"a5", divider:"zigzag", header:"split", items:"cards", border:"dashed-frame",
     accent:"#000000", text:"#000000", muted:"#000000", fontHead:"'Merriweather',serif", fontBody:"'Open Sans',sans-serif"},
    {id:"t28", name:"Grand Banquet Hall Invoice", category:"Fine Dining & Hotels", icon:"🏛️", shape:"card", divider:"solid", header:"banner", items:"lines", border:"corners",
     accent:"#000000", text:"#000000", muted:"#000000", fontHead:"'Oswald',sans-serif", fontBody:"'Nunito',sans-serif"},
    {id:"t29", name:"Five Star Hotel Dining Bill", category:"Fine Dining & Hotels", icon:"🏨", shape:"receipt", divider:"dashed", header:"stacked", items:"grid", border:"none",
     accent:"#000000", text:"#000000", muted:"#000000", fontHead:"'Libre Baskerville',serif", fontBody:"'Lato',sans-serif"},
    {id:"t30", name:"Chef's Tasting Menu Invoice", category:"Fine Dining & Hotels", icon:"👨‍🍳", shape:"a5", divider:"dotted", header:"split", items:"cards", border:"thin",
     accent:"#000000", text:"#000000", muted:"#000000", fontHead:"'Roboto Slab',serif", fontBody:"'Roboto',sans-serif"},
    {id:"t31", name:"Private Dining Room Bill", category:"Fine Dining & Hotels", icon:"🕯️", shape:"card", divider:"zigzag", header:"banner", items:"lines", border:"thick",
     accent:"#000000", text:"#000000", muted:"#000000", fontHead:"'Josefin Sans',sans-serif", fontBody:"'Work Sans',sans-serif"},
    {id:"t32", name:"Heritage Palace Restaurant Bill", category:"Fine Dining & Hotels", icon:"🏰", shape:"receipt", divider:"solid", header:"stacked", items:"grid", border:"double",
     accent:"#000000", text:"#000000", muted:"#000000", fontHead:"'Courier New',monospace", fontBody:"'Courier New',monospace"},
    {id:"t33", name:"Executive Club Lounge Invoice", category:"Fine Dining & Hotels", icon:"🥂", shape:"a5", divider:"dashed", header:"split", items:"cards", border:"dashed-frame",
     accent:"#000000", text:"#000000", muted:"#000000", fontHead:"Cambria,serif", fontBody:"Calibri,sans-serif"},
    {id:"t34", name:"Cocktail Bar Tab", category:"Bars & Lounges", icon:"🍹", shape:"card", divider:"dotted", header:"banner", items:"lines", border:"corners",
     accent:"#000000", text:"#000000", muted:"#000000", fontHead:"'IBM Plex Mono',monospace", fontBody:"'IBM Plex Sans',sans-serif"},
    {id:"t35", name:"Whiskey Lounge Bill", category:"Bars & Lounges", icon:"🥃", shape:"receipt", divider:"zigzag", header:"stacked", items:"grid", border:"none",
     accent:"#000000", text:"#000000", muted:"#000000", fontHead:"'Quicksand',sans-serif", fontBody:"'Rubik',sans-serif"},
    {id:"t36", name:"Wine Cellar Bar Invoice", category:"Bars & Lounges", icon:"🍷", shape:"a5", divider:"solid", header:"split", items:"cards", border:"thin",
     accent:"#000000", text:"#000000", muted:"#000000", fontHead:"'PT Serif',serif", fontBody:"'Source Sans Pro',sans-serif"},
    {id:"t37", name:"Nightclub Table Service Bill", category:"Bars & Lounges", icon:"🎶", shape:"card", divider:"dashed", header:"banner", items:"lines", border:"thick",
     accent:"#000000", text:"#000000", muted:"#000000", fontHead:"'Dancing Script',cursive", fontBody:"Verdana,sans-serif"},
    {id:"t38", name:"Speakeasy Bar Tab", category:"Bars & Lounges", icon:"🕶️", shape:"receipt", divider:"dotted", header:"stacked", items:"grid", border:"double",
     accent:"#000000", text:"#000000", muted:"#000000", fontHead:"Garamond,serif", fontBody:"'Century Gothic',sans-serif"},
    {id:"t39", name:"Poolside Bar Bill", category:"Bars & Lounges", icon:"🏊", shape:"a5", divider:"zigzag", header:"split", items:"cards", border:"dashed-frame",
     accent:"#000000", text:"#000000", muted:"#000000", fontHead:"'Space Mono',monospace", fontBody:"'Space Mono',monospace"},
    {id:"t40", name:"Roadside Vada Pav Stall Bill", category:"Street Food & Quick Bites", icon:"🌭", shape:"card", divider:"solid", header:"banner", items:"lines", border:"corners",
     accent:"#000000", text:"#000000", muted:"#000000", fontHead:"'Playfair Display',serif", fontBody:"Verdana,sans-serif"},
    {id:"t41", name:"Momo Corner Receipt", category:"Street Food & Quick Bites", icon:"🥟", shape:"receipt", divider:"dashed", header:"stacked", items:"grid", border:"none",
     accent:"#000000", text:"#000000", muted:"#000000", fontHead:"Georgia,serif", fontBody:"Georgia,serif"},
    {id:"t42", name:"Chinese Food Cart Bill", category:"Street Food & Quick Bites", icon:"🥡", shape:"a5", divider:"dotted", header:"split", items:"cards", border:"thin",
     accent:"#000000", text:"#000000", muted:"#000000", fontHead:"'Poppins',sans-serif", fontBody:"'Poppins',sans-serif"},
    {id:"t43", name:"Roll & Wrap Counter Bill", category:"Street Food & Quick Bites", icon:"🌯", shape:"card", divider:"zigzag", header:"banner", items:"lines", border:"thick",
     accent:"#000000", text:"#000000", muted:"#000000", fontHead:"'Trebuchet MS',sans-serif", fontBody:"'Trebuchet MS',sans-serif"},
    {id:"t44", name:"Sandwich Stall Receipt", category:"Street Food & Quick Bites", icon:"🥪", shape:"receipt", divider:"solid", header:"stacked", items:"grid", border:"double",
     accent:"#000000", text:"#000000", muted:"#000000", fontHead:"Tahoma,sans-serif", fontBody:"Tahoma,sans-serif"},
    {id:"t45", name:"Golgappa & Chaat Bill", category:"Street Food & Quick Bites", icon:"🥘", shape:"a5", divider:"dashed", header:"split", items:"cards", border:"dashed-frame",
     accent:"#000000", text:"#000000", muted:"#000000", fontHead:"Consolas,monospace", fontBody:"Consolas,monospace"},
    {id:"t46", name:"Traditional Mithai Bill", category:"Sweet Shops & Mithai", icon:"🍬", shape:"card", divider:"dotted", header:"banner", items:"lines", border:"corners",
     accent:"#000000", text:"#000000", muted:"#000000", fontHead:"'Bebas Neue',sans-serif", fontBody:"Verdana,sans-serif"},
    {id:"t47", name:"Festival Sweets Invoice", category:"Sweet Shops & Mithai", icon:"🪔", shape:"receipt", divider:"zigzag", header:"stacked", items:"grid", border:"none",
     accent:"#000000", text:"#000000", muted:"#000000", fontHead:"'Merriweather',serif", fontBody:"'Open Sans',sans-serif"},
    {id:"t48", name:"Halwai Counter Receipt", category:"Sweet Shops & Mithai", icon:"🍡", shape:"a5", divider:"solid", header:"split", items:"cards", border:"thin",
     accent:"#000000", text:"#000000", muted:"#000000", fontHead:"'Oswald',sans-serif", fontBody:"'Nunito',sans-serif"},
    {id:"t49", name:"Dry Fruit Sweets Bill", category:"Sweet Shops & Mithai", icon:"🥜", shape:"card", divider:"dashed", header:"banner", items:"lines", border:"thick",
     accent:"#000000", text:"#000000", muted:"#000000", fontHead:"'Libre Baskerville',serif", fontBody:"'Lato',sans-serif"},
    {id:"t50", name:"Ladoo & Barfi Shop Bill", category:"Sweet Shops & Mithai", icon:"🍯", shape:"receipt", divider:"dotted", header:"stacked", items:"grid", border:"double",
     accent:"#000000", text:"#000000", muted:"#000000", fontHead:"'Roboto Slab',serif", fontBody:"'Roboto',sans-serif"},
    {id:"t51", name:"Ice Cream Parlor Bill", category:"Ice Cream & Desserts", icon:"🍨", shape:"a5", divider:"zigzag", header:"split", items:"cards", border:"dashed-frame",
     accent:"#000000", text:"#000000", muted:"#000000", fontHead:"'Josefin Sans',sans-serif", fontBody:"'Work Sans',sans-serif"},
    {id:"t52", name:"Frozen Yogurt Bar Receipt", category:"Ice Cream & Desserts", icon:"🍦", shape:"card", divider:"solid", header:"banner", items:"lines", border:"corners",
     accent:"#000000", text:"#000000", muted:"#000000", fontHead:"'Courier New',monospace", fontBody:"'Courier New',monospace"},
    {id:"t53", name:"Gelato Counter Invoice", category:"Ice Cream & Desserts", icon:"🍧", shape:"receipt", divider:"dashed", header:"stacked", items:"grid", border:"none",
     accent:"#000000", text:"#000000", muted:"#000000", fontHead:"Cambria,serif", fontBody:"Calibri,sans-serif"},
    {id:"t54", name:"Milkshake Bar Bill", category:"Ice Cream & Desserts", icon:"🥤", shape:"a5", divider:"dotted", header:"split", items:"cards", border:"thin",
     accent:"#000000", text:"#000000", muted:"#000000", fontHead:"'IBM Plex Mono',monospace", fontBody:"'IBM Plex Sans',sans-serif"},
    {id:"t55", name:"Waffle & Dessert Bill", category:"Ice Cream & Desserts", icon:"🧇", shape:"card", divider:"zigzag", header:"banner", items:"lines", border:"thick",
     accent:"#000000", text:"#000000", muted:"#000000", fontHead:"'Quicksand',sans-serif", fontBody:"'Rubik',sans-serif"},
    {id:"t56", name:"Fresh Juice Bar Bill", category:"Juice & Beverage Bars", icon:"🥤", shape:"receipt", divider:"solid", header:"stacked", items:"grid", border:"double",
     accent:"#000000", text:"#000000", muted:"#000000", fontHead:"'PT Serif',serif", fontBody:"'Source Sans Pro',sans-serif"},
    {id:"t57", name:"Smoothie Counter Receipt", category:"Juice & Beverage Bars", icon:"🍓", shape:"a5", divider:"dashed", header:"split", items:"cards", border:"dashed-frame",
     accent:"#000000", text:"#000000", muted:"#000000", fontHead:"'Dancing Script',cursive", fontBody:"Verdana,sans-serif"},
    {id:"t58", name:"Tea House Invoice", category:"Juice & Beverage Bars", icon:"🍵", shape:"card", divider:"dotted", header:"banner", items:"lines", border:"corners",
     accent:"#000000", text:"#000000", muted:"#000000", fontHead:"Garamond,serif", fontBody:"'Century Gothic',sans-serif"},
    {id:"t59", name:"Sugarcane Juice Stall Bill", category:"Juice & Beverage Bars", icon:"🎋", shape:"receipt", divider:"zigzag", header:"stacked", items:"grid", border:"none",
     accent:"#000000", text:"#000000", muted:"#000000", fontHead:"'Space Mono',monospace", fontBody:"'Space Mono',monospace"},
    {id:"t60", name:"Health Drink Bar Bill", category:"Juice & Beverage Bars", icon:"🥑", shape:"a5", divider:"solid", header:"split", items:"cards", border:"thin",
     accent:"#000000", text:"#000000", muted:"#000000", fontHead:"'Playfair Display',serif", fontBody:"Verdana,sans-serif"},
    {id:"t61", name:"Wedding Catering Invoice", category:"Catering & Events", icon:"💍", shape:"card", divider:"dashed", header:"banner", items:"lines", border:"thick",
     accent:"#000000", text:"#000000", muted:"#000000", fontHead:"Georgia,serif", fontBody:"Georgia,serif"},
    {id:"t62", name:"Corporate Event Catering Bill", category:"Catering & Events", icon:"🏢", shape:"receipt", divider:"dotted", header:"stacked", items:"grid", border:"double",
     accent:"#000000", text:"#000000", muted:"#000000", fontHead:"'Poppins',sans-serif", fontBody:"'Poppins',sans-serif"},
    {id:"t63", name:"Birthday Party Catering Bill", category:"Catering & Events", icon:"🎂", shape:"a5", divider:"zigzag", header:"split", items:"cards", border:"dashed-frame",
     accent:"#000000", text:"#000000", muted:"#000000", fontHead:"'Trebuchet MS',sans-serif", fontBody:"'Trebuchet MS',sans-serif"},
    {id:"t64", name:"Outdoor Event Food Invoice", category:"Catering & Events", icon:"🎪", shape:"card", divider:"solid", header:"banner", items:"lines", border:"corners",
     accent:"#000000", text:"#000000", muted:"#000000", fontHead:"Tahoma,sans-serif", fontBody:"Tahoma,sans-serif"},
    {id:"t65", name:"Buffet Catering Service Bill", category:"Catering & Events", icon:"🍽️", shape:"receipt", divider:"dashed", header:"stacked", items:"grid", border:"none",
     accent:"#000000", text:"#000000", muted:"#000000", fontHead:"Consolas,monospace", fontBody:"Consolas,monospace"}
  ];

  var HEADER_SHIFT = {stacked:"split", split:"banner", banner:"stacked"};
  var ITEMS_SHIFT = {lines:"grid", grid:"cards", cards:"lines"};
  var DIVIDER_SHIFT = {dashed:"solid", solid:"zigzag", zigzag:"dotted", dotted:"dashed"};
  var BORDER_SHIFT = {none:"thin", thin:"thick", thick:"double", double:"corners", corners:"dashed-frame", "dashed-frame":"none"};

  /* ============ STATE ============ */
  var state = {
    activeTemplateId: "t01",
    activeSide: "a",
    fontOverride: null,
    billData: {
      restaurant: Object.assign({}, restaurants[0]),
      meta: {
        billNo: String(1000 + Math.floor(Math.random()*9000)),
        date: new Date().toISOString().slice(0,10),
        time: new Date().toTimeString().slice(0,5),
        table: "6",
        customerName: "",
        paymentMode: "Cash"
      },
      items: [
        {name:"Masala Chai", qty:2, price:15},
        {name:"Samosa", qty:4, price:15},
        {name:"Veg Biryani", qty:1, price:150}
      ],
      gstPercent: 5,
      discountPercent: 0,
      nonTaxable: 0,
      footerMessage: "Thanks for your visit! Happy journey",
      totals: {subtotal:0, discount:0, taxable:0, cgst:0, sgst:0, totalGst:0, roundOff:0, grandTotal:0}
    }
  };

  /* ============ HELPERS ============ */
  function esc(s){
    return (s===undefined||s===null?'':String(s)).replace(/[&<>"']/g, function(c){
      return {'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c];
    });
  }
  function money(n){ n = Number(n)||0; return '₹' + (Math.round(n*100)/100).toFixed(2); }
  function $(id){ return document.getElementById(id); }

  /* ============ INIT: dropdowns ============ */
  var CITY_LIST = ["Amravati","Bhilai","Bhopal","Bilaspur","Indore","Jabalpur","Nagpur","Raipur"];

  function populateCityFilterOptions(selectedCity){
    var citySel = $('cityFilterSelect');
    var prevValue = selectedCity || citySel.value || 'All';
    citySel.innerHTML = '';
    var allOpt = document.createElement('option');
    allOpt.value = 'All'; allOpt.textContent = 'All Cities';
    citySel.appendChild(allOpt);
    CITY_LIST.forEach(function(c){
      var opt = document.createElement('option');
      opt.value = c; opt.textContent = c;
      citySel.appendChild(opt);
    });
    citySel.value = prevValue;
    if(citySel.value !== prevValue){ citySel.value = 'All'; }
  }

  function initCityFilter(){
    populateCityFilterOptions('All');
    var citySel = $('cityFilterSelect');
    citySel.addEventListener('change', function(){
      initRestaurantSelect(citySel.value);
      var sel = $('restaurantSelect');
      if(sel.value && sel.value !== '__new__'){
        var r = restaurants.filter(function(x){ return x.name === sel.value; })[0];
        if(r){ fillRestaurantFields(r); update(); }
      }
    });
    populateNewCitySelect();
  }

  function populateNewCitySelect(){
    var sel = $('newCity');
    if(!sel) return;
    sel.innerHTML = CITY_LIST.map(function(c){ return '<option value="'+c+'">'+c+'</option>'; }).join('');
  }

  function initRestaurantSelect(cityFilter){
    var sel = $('restaurantSelect');
    sel.innerHTML = '';
    var list = (cityFilter && cityFilter !== 'All') ? restaurants.filter(function(r){ return r.city === cityFilter; }) : restaurants;
    if(list.length === 0){ list = restaurants; }
    list.forEach(function(r){
      var opt = document.createElement('option');
      opt.value = r.name; opt.textContent = r.name + (r.city ? ' — ' + r.city : '');
      sel.appendChild(opt);
    });
    var addOpt = document.createElement('option');
    addOpt.value = '__new__'; addOpt.textContent = '➕ Add new restaurant…';
    sel.appendChild(addOpt);
    sel.value = list[0].name;
  }

  function initMenuSelect(){
    var sel = $('menuSelect');
    sel.innerHTML = '';
    menu.forEach(function(group){
      var og = document.createElement('optgroup');
      og.label = group.group;
      group.items.forEach(function(it){
        var opt = document.createElement('option');
        opt.value = it.name; opt.setAttribute('data-price', it.price);
        opt.textContent = it.name;
        og.appendChild(opt);
      });
      sel.appendChild(og);
    });
    sel.addEventListener('change', function(){
      var opt = sel.options[sel.selectedIndex];
      if(opt) $('menuPrice').value = opt.getAttribute('data-price');
    });
    if(sel.options.length){
      sel.selectedIndex = 0;
      $('menuPrice').value = sel.options[0].getAttribute('data-price');
    }
  }

  var loadedFonts = {};
  function ensureGoogleFont(googleParam){
    if(!googleParam || loadedFonts[googleParam]) return;
    loadedFonts[googleParam] = true;
    var link = document.createElement('link');
    link.rel = 'stylesheet';
    link.href = 'https://fonts.googleapis.com/css2?family=' + googleParam + '&display=swap';
    document.head.appendChild(link);
  }

  function initFontSelect(){
    var sel = $('fontSelect');
    sel.innerHTML = '';
    var defOpt = document.createElement('option');
    defOpt.value = ''; defOpt.textContent = "Use template's own font";
    sel.appendChild(defOpt);
    fontGroups.forEach(function(group){
      var og = document.createElement('optgroup');
      og.label = group.group;
      group.items.forEach(function(f){
        var opt = document.createElement('option');
        opt.value = f.value; opt.textContent = f.value;
        og.appendChild(opt);
      });
      sel.appendChild(og);
    });
    sel.addEventListener('change', function(){
      var val = sel.value;
      if(!val){ state.fontOverride = null; renderPreview(); return; }
      var f = FONT_LOOKUP[val];
      if(!f) return;
      if(f.google) ensureGoogleFont(f.google);
      state.fontOverride = f.stack;
      renderPreview();
    });
  }

  /* ============ RESTAURANT LOGIC ============ */
  function fillRestaurantFields(r){
    $('restType').value = r.type || '';
    $('restAddress').value = r.address || '';
    $('restPhone').value = r.phone || '';
    $('restGSTIN').value = r.gstin || '';
    $('restFSSAI').value = r.fssai || '';
    state.billData.restaurant = Object.assign({}, r, {name: r.name});
  }

  function readRestaurantFieldsIntoState(){
    var sel = $('restaurantSelect');
    state.billData.restaurant = {
      name: sel.value === '__new__' ? state.billData.restaurant.name : sel.value,
      type: $('restType').value,
      address: $('restAddress').value,
      phone: $('restPhone').value,
      gstin: $('restGSTIN').value,
      fssai: $('restFSSAI').value
    };
  }

  /* ============ ITEMS EDITOR ============ */
  function renderItemsEditor(){
    var body = $('itemsEditorBody');
    var items = state.billData.items;
    body.innerHTML = '';
    $('itemsEmptyNote').style.display = items.length ? 'none' : 'block';
    items.forEach(function(it, i){
      var tr = document.createElement('tr');
      tr.innerHTML =
        '<td>'+esc(it.name)+'</td>' +
        '<td><input type="number" min="1" class="qtyInput" data-idx="'+i+'" value="'+it.qty+'"></td>' +
        '<td><input type="number" min="0" step="0.01" class="priceInput" data-idx="'+i+'" value="'+it.price+'"></td>' +
        '<td>'+money(it.qty*it.price)+'</td>' +
        '<td><button class="rmBtn" data-idx="'+i+'" title="Remove">✕</button></td>';
      body.appendChild(tr);
    });
  }

  /* ============ TOTALS ============ */
  function recalcTotals(){
    var items = state.billData.items;
    var subtotal = items.reduce(function(s,it){ return s + (Number(it.qty)||0)*(Number(it.price)||0); }, 0);
    var discountPercent = Number(state.billData.discountPercent)||0;
    var discount = subtotal * discountPercent/100;
    var taxable = subtotal - discount;
    var gstPercent = Number(state.billData.gstPercent)||0;
    // CGST and SGST are each charged at the full entered rate (matches "CGST @ X% / SGST @ X%" bill format)
    var cgst = taxable * gstPercent/100;
    var sgst = taxable * gstPercent/100;
    var totalGst = cgst + sgst;
    var rawTotal = taxable + totalGst;
    var grandTotal = Math.round(rawTotal);
    var roundOff = grandTotal - rawTotal;
    state.billData.totals = {subtotal:subtotal, discount:discount, taxable:taxable, cgst:cgst, sgst:sgst, totalGst:totalGst, roundOff:roundOff, grandTotal:grandTotal};
  }

  function renderSummary(){
    var t = state.billData.totals;
    $('sumSubtotal').textContent = money(t.subtotal);
    $('sumDiscount').textContent = '-' + money(t.discount);
    $('sumCgst').textContent = money(t.cgst);
    $('sumSgst').textContent = money(t.sgst);
    $('sumRound').textContent = (t.roundOff>=0?'+':'') + money(t.roundOff);
    $('sumTotalGst').textContent = money(t.totalGst);
    $('sumNonTax').textContent = money(state.billData.nonTaxable);
    $('sumGrand').textContent = money(t.grandTotal);
  }

  /* ============ BILL RENDER ENGINE ============ */
  function renderHeader(t, headerStyle){
    var r = state.billData.restaurant;
    var bits = [];
    if(r.phone) bits.push('Ph: ' + esc(r.phone));
    if(r.gstin) bits.push('GSTIN: ' + esc(r.gstin));
    if(r.fssai) bits.push('FSSAI: ' + esc(r.fssai));
    var contact = bits.join(' &nbsp;|&nbsp; ');
    var nameClass = (t.scriptName && !state.fontOverride) ? 'hdr-name script' : 'hdr-name';

    var billNoLine = '<div class="hdr-billno">Bill No: '+esc(state.billData.meta.billNo)+'</div>';

    if(headerStyle === 'banner'){
      return '' +
        '<div class="hdr-banner">' +
          '<div class="'+nameClass+'">'+esc(r.name)+'</div>' +
          '<div class="hdr-type">'+esc(r.type)+'</div>' +
        '</div>' +
        '<div class="hdr-sub">' +
          '<div class="hdr-addr">'+esc(r.address)+'</div>' +
          billNoLine +
          '<div class="hdr-contact">'+contact+'</div>' +
        '</div>';
    }
    if(headerStyle === 'split'){
      return '' +
        '<div class="hdr-split-row">' +
          '<div class="hdr-split-left">' +
            '<div class="'+nameClass+'">'+esc(r.name)+'</div><div class="hdr-type">'+esc(r.type)+'</div>' +
          '</div>' +
          '<div class="hdr-split-right">' +
            '<div class="hdr-addr">'+esc(r.address)+'</div>' +
            billNoLine +
            '<div class="hdr-contact">'+contact+'</div>' +
          '</div>' +
        '</div>';
    }
    return '' +
      '<div class="hdr-stack">' +
        '<div class="'+nameClass+'">'+esc(r.name)+'</div>' +
        '<div class="hdr-type">'+esc(r.type)+'</div>' +
        '<div class="hdr-addr">'+esc(r.address)+'</div>' +
        billNoLine +
        '<div class="hdr-contact">'+contact+'</div>' +
      '</div>';
  }

  function renderMeta(){
    var m = state.billData.meta;
    return '<div class="bill-meta">' +
      '<div class="meta-item"><span class="meta-k">Table</span><span class="meta-v">'+esc(m.table||'-')+'</span></div>' +
      '<div class="meta-item"><span class="meta-k">Date</span><span class="meta-v">'+esc(formatDate(m.date))+'</span></div>' +
      '<div class="meta-item"><span class="meta-k">Cust</span><span class="meta-v">'+esc(m.customerName||'Walk-in Customer')+'</span></div>' +
      '<div class="meta-item"><span class="meta-k">Time</span><span class="meta-v">'+esc(m.time)+'</span></div>' +
    '</div>';
  }

  function formatDate(iso){
    if(!iso) return '';
    var parts = iso.split('-');
    if(parts.length!==3) return iso;
    var months = ['JAN','FEB','MAR','APR','MAY','JUN','JUL','AUG','SEP','OCT','NOV','DEC'];
    return parts[2] + ' ' + months[Number(parts[1])-1] + ' ' + parts[0];
  }

  function renderItems(itemsStyle){
    var items = state.billData.items;
    if(!items.length) return '<div class="items-empty">No items added yet</div>';
    if(itemsStyle === 'cards'){
      return '<div class="items-cards">' + items.map(function(it){
        return '<div class="item-card">' +
          '<div class="ic-name">'+esc(it.name)+'</div>' +
          '<div class="ic-row"><span>'+it.qty+' × '+money(it.price)+'</span><span class="ic-amt">'+money(it.qty*it.price)+'</span></div>' +
        '</div>';
      }).join('') + '</div>';
    }
    if(itemsStyle === 'grid'){
      return '<table class="items-grid-table"><thead><tr><th>Description</th><th>Qty</th><th>Rate</th><th>Amount</th></tr></thead><tbody>' +
        items.map(function(it){
          return '<tr><td>'+esc(it.name)+'</td><td>'+it.qty+'</td><td>'+money(it.price)+'</td><td>'+money(it.qty*it.price)+'</td></tr>';
        }).join('') + '</tbody></table>';
    }
    return '<div class="items-lines">' +
      '<div class="il-row il-head"><span>Description</span><span>Qty</span><span>Rate</span><span>Amt</span></div>' +
      items.map(function(it){
        return '<div class="il-row"><span>'+esc(it.name)+'</span><span>'+it.qty+'</span><span>'+money(it.price)+'</span><span>'+money(it.qty*it.price)+'</span></div>';
      }).join('') + '</div>';
  }

  function renderTotalsBlock(dividerStyle){
    var t = state.billData.totals;
    var gst = Number(state.billData.gstPercent)||0;
    var pct = (gst % 1 === 0) ? gst.toFixed(0) : gst.toFixed(1);
    var discountRow = t.discount > 0 ? '<div class="tot-row"><span>Discount</span><span>-'+money(t.discount)+'</span></div>' : '';
    return '<div class="bill-totals">' +
      '<div class="tot-row"><span>Sub Total</span><span>'+money(t.subtotal)+'</span></div>' +
      discountRow +
      '<div class="tot-row"><span>CGST @ '+pct+'%</span><span>'+money(t.cgst)+'</span></div>' +
      '<div class="tot-row"><span>SGST @ '+pct+'%</span><span>'+money(t.sgst)+'</span></div>' +
      '<div class="tot-row"><span>('+(t.roundOff>=0?'+':'-')+') Round Off</span><span>'+money(Math.abs(t.roundOff))+'</span></div>' +
    '</div>' +
    '<div class="bill-divider" data-style="'+dividerStyle+'"></div>' +
    '<div class="bill-totals">' +
      '<div class="tot-row grand"><span>Total</span><span>'+money(t.grandTotal)+'</span></div>' +
    '</div>' +
    '<div class="bill-divider" data-style="'+dividerStyle+'"></div>' +
    '<div class="tax-note">Above prices include taxes</div>' +
    '<div class="bill-totals">' +
      '<div class="tot-row"><span>Total GST</span><span>'+money(t.totalGst)+'</span></div>' +
      '<div class="tot-row"><span>Non-Taxable</span><span>'+money(state.billData.nonTaxable)+'</span></div>' +
    '</div>';
  }

  function renderFooter(t){
    var m = state.billData.meta;
    return '<div class="bill-footer">' +
      '<div class="tot-row paid-row"><span>Paid By:</span><span>'+esc(m.paymentMode)+'</span></div>' +
      '<div class="footer-note">'+esc(state.billData.footerMessage || 'Thanks for your visit! Happy journey')+'</div>' +
      '<div class="footer-time">'+esc(m.time)+'</div>' +
    '</div>';
  }

  function buildBillHTML(t, side){
    var headerStyle = t.header, itemsStyle = t.items, dividerStyle = t.divider, borderStyle = t.border;
    if(side === 'b'){
      headerStyle = HEADER_SHIFT[t.header] || t.header;
      itemsStyle = ITEMS_SHIFT[t.items] || t.items;
      dividerStyle = DIVIDER_SHIFT[t.divider] || t.divider;
      borderStyle = BORDER_SHIFT[t.border] || t.border;
    }
    var fh = state.fontOverride || t.fontHead;
    var fb = state.fontOverride || t.fontBody;
    var styleVars = '--accent:'+t.accent+';--text:'+t.text+';--muted:'+t.muted+';--fh:'+fh+';--fb:'+fb+';';
    var corners = borderStyle === 'corners' ? '<span class="corner tl"></span><span class="corner tr"></span><span class="corner bl"></span><span class="corner br"></span>' : '';
    return '' +
      '<div class="bill" data-shape="'+t.shape+'" data-side="'+side+'" data-borderstyle="'+borderStyle+'" style="'+styleVars+'">' +
        corners +
        renderHeader(t, headerStyle) +
        '<div class="bill-divider" data-style="'+dividerStyle+'"></div>' +
        renderMeta() +
        '<div class="bill-divider" data-style="'+dividerStyle+'"></div>' +
        renderItems(itemsStyle) +
        '<div class="bill-divider" data-style="'+dividerStyle+'"></div>' +
        renderTotalsBlock(dividerStyle) +
        renderFooter(t) +
      '</div>';
  }

  function renderPreview(){
    var t = templates.filter(function(x){ return x.id === state.activeTemplateId; })[0] || templates[0];
    $('billPreview').innerHTML = buildBillHTML(t, state.activeSide);
  }

  /* ============ DOWNLOAD AS PDF (pixel-matches the live preview) ============ */
  function downloadBillPDF(){
    var billEl = document.querySelector('#billPreview .bill');
    if(!billEl){ return; }
    if(typeof html2canvas === 'undefined' || !window.jspdf){
      alert('PDF tools failed to load (needs an internet connection). Use "Print" and choose "Save as PDF" instead.');
      return;
    }
    var btn = $('downloadBtn');
    var originalLabel = btn.textContent;
    btn.textContent = 'Preparing PDF…';
    btn.disabled = true;

    html2canvas(billEl, {scale:3, backgroundColor:'#ffffff', useCORS:true}).then(function(canvas){
      var imgData = canvas.toDataURL('image/png');
      var pxToMm = 0.264583; // at 96dpi
      var widthMM = billEl.offsetWidth * pxToMm;
      var heightMM = billEl.offsetHeight * pxToMm;
      var jsPDFCtor = window.jspdf.jsPDF;
      var pdf = new jsPDFCtor({
        orientation: heightMM >= widthMM ? 'portrait' : 'landscape',
        unit: 'mm',
        format: [widthMM, heightMM]
      });
      pdf.addImage(imgData, 'PNG', 0, 0, widthMM, heightMM);
      var safeName = (state.billData.restaurant.name || 'bill').replace(/[^a-z0-9]+/gi, '_');
      var billNo = state.billData.meta.billNo || '';
      pdf.save(safeName + '_' + billNo + '.pdf');
    }).catch(function(err){
      console.error('PDF generation failed', err);
      alert('Could not generate the PDF. Please try the "Print" button and choose "Save as PDF" instead.');
    }).finally(function(){
      btn.textContent = originalLabel;
      btn.disabled = false;
    });
  }

  /* ============ GALLERY ============ */
  function renderGallery(){
    var root = $('galleryRoot');
    var cats = [];
    templates.forEach(function(t){ if(cats.indexOf(t.category)===-1) cats.push(t.category); });
    root.innerHTML = '';
    cats.forEach(function(cat){
      var block = document.createElement('div');
      block.className = 'cat-block';
      var catTemplates = templates.filter(function(t){ return t.category === cat; });
      var title = document.createElement('div');
      title.className = 'cat-title';
      title.innerHTML = '<span class="cat-title-left"><span class="cat-chevron">▾</span><span>' + esc(cat) + '</span></span>' +
        '<span class="cat-count">' + catTemplates.length + '</span>';
      title.addEventListener('click', function(){
        block.classList.toggle('collapsed');
      });
      block.appendChild(title);
      var grid = document.createElement('div');
      grid.className = 'cat-grid';
      catTemplates.forEach(function(t){
        var btn = document.createElement('button');
        btn.className = 'tpl-btn' + (t.id === state.activeTemplateId ? ' active' : '');
        btn.setAttribute('data-tid', t.id);
        btn.innerHTML = '<div class="tpl-top"><span class="tpl-icon">'+t.icon+'</span><span class="tpl-name">'+esc(t.name)+'</span></div>' +
          '<div class="tpl-swatch" style="background:'+t.accent+'"></div>';
        btn.addEventListener('click', function(){
          state.activeTemplateId = t.id;
          document.querySelectorAll('.tpl-btn').forEach(function(b){ b.classList.remove('active'); });
          btn.classList.add('active');
          renderPreview();
        });
        grid.appendChild(btn);
      });
      block.appendChild(grid);
      root.appendChild(block);
    });
  }

  /* ============ MASTER UPDATE ============ */
  function update(){
    recalcTotals();
    renderItemsEditor();
    renderSummary();
    renderPreview();
  }

  /* ============ EVENTS ============ */
  function wireEvents(){
    $('restaurantSelect').addEventListener('change', function(){
      if(this.value === '__new__'){
        $('addRestaurantForm').style.display = 'block';
        return;
      }
      $('addRestaurantForm').style.display = 'none';
      var r = restaurants.filter(function(x){ return x.name === this.value; }.bind(this))[0];
      if(r){ fillRestaurantFields(r); update(); }
    });

    ['restType','restAddress','restPhone','restGSTIN','restFSSAI'].forEach(function(id){
      $(id).addEventListener('input', function(){ readRestaurantFieldsIntoState(); renderPreview(); });
    });

    $('saveRestaurantBtn').addEventListener('click', function(){
      var city = $('newCity').value || CITY_LIST[0];
      var addr = $('newAddress').value.trim();
      var r = {
        name: $('newName').value.trim() || 'New Restaurant',
        type: $('newType').value.trim() || 'Restaurant',
        address: addr ? (addr + ', ' + city) : city,
        city: city,
        phone: $('newPhone').value.trim(),
        gstin: $('newGSTIN').value.trim(),
        fssai: $('newFSSAI').value.trim()
      };
      restaurants.push(r);
      var citySel = $('cityFilterSelect');
      citySel.value = city;
      initRestaurantSelect(citySel.value);
      var sel = $('restaurantSelect');
      sel.value = r.name;
      $('addRestaurantForm').style.display = 'none';
      ['newName','newType','newCity','newAddress','newPhone','newGSTIN','newFSSAI'].forEach(function(id){ $(id).value=''; });
      fillRestaurantFields(r);
      update();
    });

    ['billNo','tableNo','customerName'].forEach(function(id){
      var map = {billNo:'billNo', tableNo:'table', customerName:'customerName'};
      $(id).addEventListener('input', function(){
        state.billData.meta[map[id]] = this.value;
        renderPreview();
      });
    });
    $('billDate').addEventListener('input', function(){ state.billData.meta.date = this.value; renderPreview(); });
    $('billTime').addEventListener('input', function(){ state.billData.meta.time = this.value; renderPreview(); });
    $('paymentMode').addEventListener('change', function(){ state.billData.meta.paymentMode = this.value; renderPreview(); });

    $('addItemBtn').addEventListener('click', function(){
      var sel = $('menuSelect');
      var opt = sel.options[sel.selectedIndex];
      if(!opt) return;
      var qty = Math.max(1, Number($('menuQty').value)||1);
      var price = Math.max(0, Number($('menuPrice').value)||0);
      state.billData.items.push({name: opt.value, qty: qty, price: price});
      $('menuQty').value = 1;
      update();
    });

    $('toggleCustomItem').addEventListener('click', function(){
      var f = $('customItemForm');
      f.style.display = (f.style.display === 'block') ? 'none' : 'block';
    });
    $('addCustomBtn').addEventListener('click', function(){
      var name = $('customName').value.trim();
      var price = Number($('customPrice').value) || 0;
      var qty = Math.max(1, Number($('customQty').value)||1);
      if(!name) return;
      state.billData.items.push({name:name, qty:qty, price:price});
      $('customName').value=''; $('customPrice').value=''; $('customQty').value=1;
      update();
    });

    $('itemsEditorBody').addEventListener('input', function(e){
      var idx = e.target.getAttribute('data-idx');
      if(idx===null) return;
      idx = Number(idx);
      if(e.target.classList.contains('qtyInput')) state.billData.items[idx].qty = Math.max(0, Number(e.target.value)||0);
      if(e.target.classList.contains('priceInput')) state.billData.items[idx].price = Math.max(0, Number(e.target.value)||0);
      update();
    });
    $('itemsEditorBody').addEventListener('click', function(e){
      if(e.target.classList.contains('rmBtn')){
        var idx = Number(e.target.getAttribute('data-idx'));
        state.billData.items.splice(idx,1);
        update();
      }
    });

    $('gstPercent').addEventListener('input', function(){
      state.billData.gstPercent = Number(this.value)||0;
      document.querySelectorAll('.gst-chip').forEach(function(c){ c.classList.toggle('active', Number(c.getAttribute('data-gst'))===state.billData.gstPercent); });
      update();
    });
    document.querySelectorAll('.gst-chip').forEach(function(chip){
      chip.addEventListener('click', function(){
        var v = Number(chip.getAttribute('data-gst'));
        $('gstPercent').value = v;
        state.billData.gstPercent = v;
        document.querySelectorAll('.gst-chip').forEach(function(c){ c.classList.remove('active'); });
        chip.classList.add('active');
        update();
      });
    });
    $('discountPercent').addEventListener('input', function(){
      state.billData.discountPercent = Number(this.value)||0;
      update();
    });
    $('nonTaxable').addEventListener('input', function(){
      state.billData.nonTaxable = Number(this.value)||0;
      update();
    });
    $('footerMessage').addEventListener('input', function(){
      state.billData.footerMessage = this.value;
      renderPreview();
    });

    document.querySelectorAll('#sideToggle button').forEach(function(btn){
      btn.addEventListener('click', function(){
        document.querySelectorAll('#sideToggle button').forEach(function(b){ b.classList.remove('active'); });
        btn.classList.add('active');
        state.activeSide = btn.getAttribute('data-side');
        renderPreview();
      });
    });

    $('printBtn').addEventListener('click', function(){ window.print(); });

    $('downloadBtn').addEventListener('click', function(){ downloadBillPDF(); });
  }

  /* ============ BOOT ============ */
  function boot(){
    initCityFilter();
    initRestaurantSelect();
    initMenuSelect();
    initFontSelect();
    fillRestaurantFields(restaurants[0]);
    $('billNo').value = state.billData.meta.billNo;
    $('billDate').value = state.billData.meta.date;
    $('billTime').value = state.billData.meta.time;
    $('tableNo').value = state.billData.meta.table;
    $('paymentMode').value = state.billData.meta.paymentMode;
    $('customerName').value = state.billData.meta.customerName;
    $('gstPercent').value = state.billData.gstPercent;
    $('discountPercent').value = state.billData.discountPercent;
    $('nonTaxable').value = state.billData.nonTaxable;
    $('footerMessage').value = state.billData.footerMessage;
    document.querySelectorAll('.gst-chip').forEach(function(c){ c.classList.toggle('active', Number(c.getAttribute('data-gst'))===state.billData.gstPercent); });

    renderGallery();
    wireEvents();
    update();
  }

  document.addEventListener('DOMContentLoaded', boot);
})();
</script>
</body>
</html>
