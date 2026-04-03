<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Agriculture Industries & Career Guide — India</title>
<style>
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body { font-family: 'Segoe UI', Arial, sans-serif; background: #f5f7f0; color: #1a2e0a; line-height: 1.6; }

  /* HEADER */
  .hero { background: linear-gradient(135deg, #1b5e20 0%, #2e7d32 50%, #388e3c 100%); color: white; text-align: center; padding: 48px 24px 36px; }
  .hero h1 { font-size: 2.2em; font-weight: 700; letter-spacing: 1px; margin-bottom: 10px; }
  .hero p { font-size: 1.1em; opacity: 0.9; max-width: 700px; margin: 0 auto; }
  .hero .badge { display: inline-block; background: rgba(255,255,255,0.2); border: 1px solid rgba(255,255,255,0.4); border-radius: 20px; padding: 5px 18px; font-size: 0.85em; margin-top: 14px; }

  /* NAV TABS */
  .tab-nav { display: flex; justify-content: center; gap: 0; background: #fff; border-bottom: 3px solid #e8f5e9; flex-wrap: wrap; box-shadow: 0 2px 8px rgba(0,0,0,0.07); }
  .tab-btn { padding: 14px 28px; border: none; background: none; font-size: 0.95em; font-weight: 600; cursor: pointer; color: #555; border-bottom: 3px solid transparent; margin-bottom: -3px; transition: all 0.2s; white-space: nowrap; }
  .tab-btn:hover { background: #f1f8e9; color: #2e7d32; }
  .tab-btn.active { color: #1b5e20; border-bottom-color: #1b5e20; background: #f1f8e9; }

  /* SECTIONS */
  .section { display: none; max-width: 1100px; margin: 30px auto; padding: 0 16px 40px; }
  .section.active { display: block; }

  .section-intro { background: white; border-left: 5px solid #43a047; border-radius: 0 8px 8px 0; padding: 16px 20px; margin-bottom: 28px; font-size: 0.97em; color: #2e3a22; box-shadow: 0 1px 4px rgba(0,0,0,0.06); }
  .section-intro strong { color: #1b5e20; }

  /* STATE BLOCKS */
  .state-block { background: white; border-radius: 10px; box-shadow: 0 2px 8px rgba(0,0,0,0.07); margin-bottom: 22px; overflow: hidden; }
  .state-header { background: #e8f5e9; padding: 12px 20px; display: flex; align-items: center; gap: 10px; cursor: pointer; user-select: none; }
  .state-header h3 { font-size: 1.05em; color: #1b5e20; font-weight: 700; flex: 1; }
  .state-header .count { background: #43a047; color: white; border-radius: 20px; padding: 2px 10px; font-size: 0.8em; font-weight: 600; }
  .state-header .toggle { font-size: 1.1em; color: #388e3c; transition: transform 0.25s; }
  .state-header.collapsed .toggle { transform: rotate(-90deg); }

  .company-grid { padding: 16px 20px; display: grid; grid-template-columns: repeat(auto-fill, minmax(280px, 1fr)); gap: 12px; }
  .company-card { border: 1px solid #c8e6c9; border-radius: 8px; padding: 12px 14px; background: #fafffe; }
  .company-card .co-name { font-weight: 700; font-size: 0.95em; color: #1b5e20; margin-bottom: 4px; }
  .company-card .co-type { font-size: 0.78em; background: #e8f5e9; color: #388e3c; border-radius: 10px; padding: 2px 8px; display: inline-block; margin-bottom: 5px; }
  .company-card .co-city { font-size: 0.82em; color: #666; }
  .company-card .co-crops { font-size: 0.8em; color: #555; margin-top: 4px; font-style: italic; }

  /* TYPE BADGES */
  .badge-govt { background: #fff3e0 !important; color: #e65100 !important; }
  .badge-psu { background: #fce4ec !important; color: #c62828 !important; }
  .badge-pvt { background: #e8f5e9 !important; color: #2e7d32 !important; }
  .badge-coop { background: #e3f2fd !important; color: #1565c0 !important; }
  .badge-mnc { background: #f3e5f5 !important; color: #6a1b9a !important; }
  .badge-trade { background: #fff8e1 !important; color: #f57f17 !important; }

  /* FOOTER */
  footer { text-align: center; padding: 28px 16px; background: #1b5e20; color: rgba(255,255,255,0.8); font-size: 0.87em; }
  footer strong { color: white; }

  @media (max-width: 600px) {
    .hero h1 { font-size: 1.5em; }
    .tab-btn { padding: 10px 14px; font-size: 0.85em; }
    .company-grid { grid-template-columns: 1fr; }
  }
</style>
</head>
<body>

<div class="hero">
  <h1>🌾 Agriculture Industries & Career Guide</h1>
  <p>Comprehensive directory of agriculture-related companies in India — organized by stream and state</p>
  <div class="badge">For Agronomy · Plant Breeding · Agri-MBA Graduates</div>
</div>

<div class="tab-nav">
  <button class="tab-btn active" onclick="showTab('fert')">🌱 Agronomy & Soil Science<br><small>Fertilizer & Agrochemical</small></button>
  <button class="tab-btn" onclick="showTab('seed')">🌿 Genetics & Plant Breeding<br><small>Seed Industry</small></button>
  <button class="tab-btn" onclick="showTab('mba')">📊 Agri-MBA Graduates<br><small>Agribusiness Companies</small></button>
</div>

<!-- ===================== TAB 1: FERTILIZER & AGROCHEMICAL ===================== -->
<div id="fert" class="section active">

<div class="section-intro">
  <strong>For Agronomy & Soil Science students:</strong> These companies hire for roles in soil testing, fertilizer R&D, agronomy advisory, production, quality control, field sales, and technical marketing. Includes fertilizer manufacturers, agrochemical/pesticide companies, and soil health organizations.
</div>

<!-- ANDHRA PRADESH / TELANGANA -->
<div class="state-block">
  <div class="state-header" onclick="toggleState(this)">
    <h3>📍 Andhra Pradesh & Telangana</h3><span class="count">10 Companies</span><span class="toggle">▾</span>
  </div>
  <div class="company-grid">
    <div class="company-card"><div class="co-name">Coromandel International Ltd</div><span class="co-type badge-pvt">Private</span><div class="co-city">Secunderabad, Telangana</div><div class="co-crops">Fertilizers, Crop Protection, SSP, DAP, NPK</div></div>
    <div class="company-card"><div class="co-name">Nagarjuna Fertilizers & Chemicals Ltd (NFCL)</div><span class="co-type badge-pvt">Private</span><div class="co-city">Hyderabad, Telangana</div><div class="co-crops">Urea, Complex Fertilizers, Ammonia</div></div>
    <div class="company-card"><div class="co-name">Godavari Fertilisers & Chemicals Ltd</div><span class="co-type badge-pvt">Private</span><div class="co-city">Secunderabad, Telangana</div><div class="co-crops">Fertilizers, Chemicals</div></div>
    <div class="company-card"><div class="co-name">Bhagiradha Chemicals & Industries Ltd</div><span class="co-type badge-pvt">Private</span><div class="co-city">Hyderabad, Telangana</div><div class="co-crops">Pesticides, Agrochemicals</div></div>
    <div class="company-card"><div class="co-name">Excel Crop Care Ltd (UPL Group)</div><span class="co-type badge-pvt">Private</span><div class="co-city">Hyderabad, Telangana</div><div class="co-crops">Crop Protection, Herbicides, Insecticides</div></div>
    <div class="company-card"><div class="co-name">Ficom Organics Ltd</div><span class="co-type badge-pvt">Private</span><div class="co-city">Hyderabad, Telangana</div><div class="co-crops">Organophosphate insecticides, Technical Grade</div></div>
    <div class="company-card"><div class="co-name">Agastya Agro Industries</div><span class="co-type badge-pvt">Private</span><div class="co-city">Hyderabad, Andhra Pradesh</div><div class="co-crops">Pesticide Formulations</div></div>
    <div class="company-card"><div class="co-name">Sriram Bioseed Genetics</div><span class="co-type badge-pvt">Private</span><div class="co-city">Hyderabad, Telangana</div><div class="co-crops">Agrochemicals, Biotech</div></div>
    <div class="company-card"><div class="co-name">Paradeep Phosphates Ltd (AP Plant)</div><span class="co-type badge-pvt">Private</span><div class="co-city">Visakhapatnam, Andhra Pradesh</div><div class="co-crops">Phosphatic Fertilizers, DAP, NPK</div></div>
    <div class="company-card"><div class="co-name">FACT (Fertilisers & Chemicals Travancore) — AP Office</div><span class="co-type badge-psu">PSU</span><div class="co-city">Andhra Pradesh</div><div class="co-crops">Ammonium Sulphate, Caprolactam</div></div>
  </div>
</div>

<!-- GUJARAT -->
<div class="state-block">
  <div class="state-header" onclick="toggleState(this)">
    <h3>📍 Gujarat</h3><span class="count">14 Companies</span><span class="toggle">▾</span>
  </div>
  <div class="company-grid">
    <div class="company-card"><div class="co-name">Gujarat State Fertilizers & Chemicals Ltd (GSFC)</div><span class="co-type badge-govt">Govt / State PSU</span><div class="co-city">Fertilizer Nagar, Vadodara</div><div class="co-crops">Urea, DAP, Complex Fertilizers, Industrial Chemicals</div></div>
    <div class="company-card"><div class="co-name">Gujarat Narmada Valley Fertilizers & Chemicals Ltd (GNFC)</div><span class="co-type badge-govt">Govt / State PSU</span><div class="co-city">Bharuch (Narmadanagar)</div><div class="co-crops">Urea, Nitro Phosphate, Methanol, TDI</div></div>
    <div class="company-card"><div class="co-name">Deepak Fertilizers & Petrochemicals Corp Ltd</div><span class="co-type badge-pvt">Private</span><div class="co-city">Bharuch / Pune (HQ)</div><div class="co-crops">Nitric Acid, Ammonium Nitrate, NPK (Mahadhan brand)</div></div>
    <div class="company-card"><div class="co-name">UPL Limited</div><span class="co-type badge-pvt">Private</span><div class="co-city">Vapi, Gujarat</div><div class="co-crops">Herbicides, Fungicides, Insecticides — Global Leader</div></div>
    <div class="company-card"><div class="co-name">Meghmani Organics Ltd</div><span class="co-type badge-pvt">Private</span><div class="co-city">Ahmedabad, Gujarat</div><div class="co-crops">Pigments, Pesticides, Chlor-Alkali</div></div>
    <div class="company-card"><div class="co-name">Aarti Industries Ltd</div><span class="co-type badge-pvt">Private</span><div class="co-city">Valsad, Gujarat</div><div class="co-crops">Specialty Chemicals, Agrochemical Intermediates</div></div>
    <div class="company-card"><div class="co-name">KRIBHCO (Krishak Bharati Co-op)</div><span class="co-type badge-coop">Cooperative</span><div class="co-city">KRIBHCO Nagar, Surat</div><div class="co-crops">Urea, Ammonia, Bio-fertilizers</div></div>
    <div class="company-card"><div class="co-name">Rajena Agro Products Pvt Ltd</div><span class="co-type badge-pvt">Private</span><div class="co-city">Sedrana, Mehsana</div><div class="co-crops">SSP, Micronutrients, Fertilizer Mixtures</div></div>
    <div class="company-card"><div class="co-name">Dharamsi Morarji Chemical Co. Ltd</div><span class="co-type badge-pvt">Private</span><div class="co-city">Roha / Mumbai (HQ)</div><div class="co-crops">SSP, Sulphuric Acid, Oleochemicals</div></div>
    <div class="company-card"><div class="co-name">Gharda Chemicals Ltd</div><span class="co-type badge-pvt">Private</span><div class="co-city">Dombivli / Gujarat plants</div><div class="co-crops">Insecticides, Fungicides — Indian R&D Pioneer</div></div>
    <div class="company-card"><div class="co-name">Heranba Industries Ltd</div><span class="co-type badge-pvt">Private</span><div class="co-city">Vapi, Gujarat</div><div class="co-crops">Pyrethroid, Insecticides, Fungicides</div></div>
    <div class="company-card"><div class="co-name">Astec Life Sciences Ltd</div><span class="co-type badge-pvt">Private</span><div class="co-city">Mumbai / Gujarat plants</div><div class="co-crops">Technical Grade Herbicides, Fungicides</div></div>
    <div class="company-card"><div class="co-name">Sulphur Mills Ltd</div><span class="co-type badge-pvt">Private</span><div class="co-city">Ahmedabad, Gujarat</div><div class="co-crops">Sulphur-based Fungicides, Micronutrients</div></div>
    <div class="company-card"><div class="co-name">Shivalik Agro Poly Products</div><span class="co-type badge-pvt">Private</span><div class="co-city">Bharuch, Gujarat</div><div class="co-crops">Herbicide Formulations</div></div>
  </div>
</div>

<!-- MAHARASHTRA -->
<div class="state-block">
  <div class="state-header" onclick="toggleState(this)">
    <h3>📍 Maharashtra</h3><span class="count">16 Companies</span><span class="toggle">▾</span>
  </div>
  <div class="company-grid">
    <div class="company-card"><div class="co-name">Rashtriya Chemicals & Fertilizers Ltd (RCF)</div><span class="co-type badge-psu">Central PSU</span><div class="co-city">Sion, Mumbai</div><div class="co-crops">Urea, Suphala (Complex), Micronutrients</div></div>
    <div class="company-card"><div class="co-name">BASF India Ltd</div><span class="co-type badge-mnc">MNC</span><div class="co-city">Navi Mumbai</div><div class="co-crops">Herbicides, Fungicides, Insecticides, Specialty Chemicals</div></div>
    <div class="company-card"><div class="co-name">Bayer CropScience Ltd</div><span class="co-type badge-mnc">MNC</span><div class="co-city">Thane, Mumbai</div><div class="co-crops">Herbicides, Insecticides, Fungicides, Seeds</div></div>
    <div class="company-card"><div class="co-name">Rallis India Ltd (Tata Group)</div><span class="co-type badge-pvt">Private (Tata)</span><div class="co-city">Mumbai</div><div class="co-crops">Herbicides, Insecticides, Seeds</div></div>
    <div class="company-card"><div class="co-name">United Phosphorus Ltd (UPL) — HQ</div><span class="co-type badge-pvt">Private</span><div class="co-city">Worli, Mumbai</div><div class="co-crops">Agrochemicals, Crop Protection — Global</div></div>
    <div class="company-card"><div class="co-name">Indofil Industries Ltd</div><span class="co-type badge-pvt">Private</span><div class="co-city">Mumbai</div><div class="co-crops">Fungicides, Herbicides, Specialty Chemicals</div></div>
    <div class="company-card"><div class="co-name">Sumitomo Chemical India Ltd</div><span class="co-type badge-mnc">MNC</span><div class="co-city">Mumbai</div><div class="co-crops">Insecticides, Herbicides, Fungicides, Bio-pesticides</div></div>
    <div class="company-card"><div class="co-name">PI Industries Ltd — Sales HQ</div><span class="co-type badge-pvt">Private</span><div class="co-city">Mumbai (Udaipur HQ)</div><div class="co-crops">Custom Synthesis, Agrochemicals, CSM</div></div>
    <div class="company-card"><div class="co-name">Dhanuka Agritech Ltd — Regional</div><span class="co-type badge-pvt">Private</span><div class="co-city">Mumbai</div><div class="co-crops">Herbicides, Insecticides, Fungicides</div></div>
    <div class="company-card"><div class="co-name">SWAL Corporation Ltd (Shaw Wallace)</div><span class="co-type badge-pvt">Private</span><div class="co-city">Mumbai</div><div class="co-crops">Pesticide Formulations, Fertilizer Mixtures</div></div>
    <div class="company-card"><div class="co-name">Deepak Fertilizers — Pune HQ</div><span class="co-type badge-pvt">Private</span><div class="co-city">Pune</div><div class="co-crops">Ammonium Nitrate, NPK, Technical Ammonium Nitrate</div></div>
    <div class="company-card"><div class="co-name">EPC Industrie Ltd</div><span class="co-type badge-pvt">Private</span><div class="co-city">Nasik, Maharashtra</div><div class="co-crops">Drip Irrigation, Fertigation Systems</div></div>
    <div class="company-card"><div class="co-name">Maharashtra Agro Industrial Dev Corp (MAIDC)</div><span class="co-type badge-govt">State Govt</span><div class="co-city">Mumbai</div><div class="co-crops">Agri inputs procurement, distribution</div></div>
    <div class="company-card"><div class="co-name">Shri Amba Fertilisers (I) Pvt Ltd</div><span class="co-type badge-pvt">Private</span><div class="co-city">Amravati</div><div class="co-crops">SSP, Fertilizer Mixtures</div></div>
    <div class="company-card"><div class="co-name">Ajay Farm-Chem Pvt Ltd</div><span class="co-type badge-pvt">Private</span><div class="co-city">Pune</div><div class="co-crops">Specialty Fertilizers, Water Soluble Fertilizers</div></div>
    <div class="company-card"><div class="co-name">Samruddhi Chemicals Pvt Ltd</div><span class="co-type badge-pvt">Private</span><div class="co-city">Jalgaon</div><div class="co-crops">Agrochemical Formulations</div></div>
  </div>
</div>

<!-- UTTAR PRADESH -->
<div class="state-block">
  <div class="state-header" onclick="toggleState(this)">
    <h3>📍 Uttar Pradesh</h3><span class="count">9 Companies</span><span class="toggle">▾</span>
  </div>
  <div class="company-grid">
    <div class="company-card"><div class="co-name">National Fertilizers Ltd (NFL)</div><span class="co-type badge-psu">Central PSU</span><div class="co-city">Noida (HQ); Plants at Panipat, Bathinda, Vijaipur, Nangal</div><div class="co-crops">Urea, Bio-fertilizers (Uttam brand)</div></div>
    <div class="company-card"><div class="co-name">IFFCO — Indian Farmers Fertiliser Co-op Ltd</div><span class="co-type badge-coop">Cooperative</span><div class="co-city">New Delhi / Phulpur, Aonla, UP Plants</div><div class="co-crops">Urea, DAP, NPK, MOP — Largest Co-op in world</div></div>
    <div class="company-card"><div class="co-name">Shriram Fertilisers & Chemicals</div><span class="co-type badge-pvt">Private</span><div class="co-city">Delhi/NCR</div><div class="co-crops">Urea, SSP, Biofertilizers</div></div>
    <div class="company-card"><div class="co-name">India Pesticides Ltd (IPL)</div><span class="co-type badge-pvt">Private</span><div class="co-city">Lucknow</div><div class="co-crops">Technical Herbicides, Fungicides, APIs</div></div>
    <div class="company-card"><div class="co-name">Bharat Certis AgriScience Ltd (formerly Bharat Insecticides)</div><span class="co-type badge-pvt">Private</span><div class="co-city">Kanpur / Delhi</div><div class="co-crops">Insecticides, Fungicides, Biopesticides</div></div>
    <div class="company-card"><div class="co-name">Meerut Agro Chemicals Pvt Ltd</div><span class="co-type badge-pvt">Private</span><div class="co-city">New Delhi / Meerut</div><div class="co-crops">Agrochemical Formulations</div></div>
    <div class="company-card"><div class="co-name">Crystal Crop Protection Ltd</div><span class="co-type badge-pvt">Private</span><div class="co-city">New Delhi</div><div class="co-crops">Herbicides, Insecticides, Fungicides</div></div>
    <div class="company-card"><div class="co-name">Nisso Chemical India LLP</div><span class="co-type badge-mnc">MNC</span><div class="co-city">New Delhi</div><div class="co-crops">Specialty Agrochemicals</div></div>
    <div class="company-card"><div class="co-name">Steel Authority of India — Fertilizer By-Products</div><span class="co-type badge-psu">Central PSU</span><div class="co-city">New Delhi (HQ)</div><div class="co-crops">Ammonium Sulphate (by-product)</div></div>
  </div>
</div>

<!-- RAJASTHAN / MADHYA PRADESH -->
<div class="state-block">
  <div class="state-header" onclick="toggleState(this)">
    <h3>📍 Rajasthan & Madhya Pradesh</h3><span class="count">8 Companies</span><span class="toggle">▾</span>
  </div>
  <div class="company-grid">
    <div class="company-card"><div class="co-name">Chambal Fertilisers & Chemicals Ltd (CFCL)</div><span class="co-type badge-pvt">Private (KK Birla)</span><div class="co-city">Bhopal (HQ); Plant at Gadepan, Kota, Rajasthan</div><div class="co-crops">Urea, DAP, MOP, Complex Fertilizers — 13% of India's Urea</div></div>
    <div class="company-card"><div class="co-name">NFL — Vijaipur Plant</div><span class="co-type badge-psu">Central PSU</span><div class="co-city">Vijaipur, Madhya Pradesh</div><div class="co-crops">Urea Production</div></div>
    <div class="company-card"><div class="co-name">Pyrites Phosphates & Chemicals Ltd</div><span class="co-type badge-psu">Central PSU</span><div class="co-city">Rajasthan / Pan India</div><div class="co-crops">SSP Raw Material (Pyrites)</div></div>
    <div class="company-card"><div class="co-name">Allwin Chemical & Fertilizer Ltd</div><span class="co-type badge-pvt">Private</span><div class="co-city">Indore, Madhya Pradesh</div><div class="co-crops">SSP, Fertilizer Mixtures</div></div>
    <div class="company-card"><div class="co-name">Rajasthan Insecticides & Fertilizer Co Pvt Ltd</div><span class="co-type badge-pvt">Private</span><div class="co-city">Bhopal, Madhya Pradesh</div><div class="co-crops">Pesticide Formulations</div></div>
    <div class="company-card"><div class="co-name">Krishidhan Seeds/Agrochemicals (MP Office)</div><span class="co-type badge-pvt">Private</span><div class="co-city">Indore, Madhya Pradesh</div><div class="co-crops">Plant Growth Regulators, Micronutrients</div></div>
    <div class="company-card"><div class="co-name">PI Industries — Jambusar Plant (via Rajasthan network)</div><span class="co-type badge-pvt">Private</span><div class="co-city">Udaipur, Rajasthan (HQ)</div><div class="co-crops">Custom Synthesis & Manufacturing, Agrochemicals</div></div>
    <div class="company-card"><div class="co-name">Bharat Rasayan Ltd</div><span class="co-type badge-pvt">Private</span><div class="co-city">Delhi / Rajasthan</div><div class="co-crops">Pesticide Manufacturing, Exports</div></div>
  </div>
</div>

<!-- TAMIL NADU / KERALA -->
<div class="state-block">
  <div class="state-header" onclick="toggleState(this)">
    <h3>📍 Tamil Nadu & Kerala</h3><span class="count">10 Companies</span><span class="toggle">▾</span>
  </div>
  <div class="company-grid">
    <div class="company-card"><div class="co-name">Southern Petrochemical Industries Corp (SPIC)</div><span class="co-type badge-pvt">Private</span><div class="co-city">Tuticorin / Guindy, Chennai</div><div class="co-crops">Urea, Ammonia, Complex Fertilizers</div></div>
    <div class="company-card"><div class="co-name">Fertilisers & Chemicals Travancore (FACT)</div><span class="co-type badge-psu">Central PSU</span><div class="co-city">Udyogamandal, Kerala</div><div class="co-crops">Ammonium Sulphate, Caprolactam, FACTAMFOS</div></div>
    <div class="company-card"><div class="co-name">Madras Fertilizers Ltd (MFL)</div><span class="co-type badge-psu">Central PSU</span><div class="co-city">Manali, Chennai</div><div class="co-crops">Urea, Complex Fertilizers, Ammonia</div></div>
    <div class="company-card"><div class="co-name">Tamil Nadu Agro Industries Corporation (TAIC)</div><span class="co-type badge-govt">State Govt</span><div class="co-city">Guindy, Chennai</div><div class="co-crops">Agri-inputs, Fertilizers, Pesticides distribution</div></div>
    <div class="company-card"><div class="co-name">T. Stanes & Company Ltd</div><span class="co-type badge-pvt">Private</span><div class="co-city">Coimbatore</div><div class="co-crops">Biopesticides, Fertilizers, Agri Inputs</div></div>
    <div class="company-card"><div class="co-name">Mac Agro Industries</div><span class="co-type badge-pvt">Private</span><div class="co-city">Chennai</div><div class="co-crops">Fertilizer Formulations</div></div>
    <div class="company-card"><div class="co-name">Tuticorin Alkali Chemicals & Fertilizers Ltd</div><span class="co-type badge-pvt">Private</span><div class="co-city">Chennai</div><div class="co-crops">Ammonium Chloride, Soda Ash Fertilizer</div></div>
    <div class="company-card"><div class="co-name">Coromandel International — Tamil Nadu Plants</div><span class="co-type badge-pvt">Private</span><div class="co-city">Ennore, Chennai</div><div class="co-crops">Phosphatic Fertilizers, DAP, SSP</div></div>
    <div class="company-card"><div class="co-name">FMC India Pvt Ltd</div><span class="co-type badge-mnc">MNC</span><div class="co-city">Chennai (Regional)</div><div class="co-crops">Insecticides, Herbicides, Fungicides</div></div>
    <div class="company-card"><div class="co-name">Shaw Wallace & Co Ltd (Pesticides Division)</div><span class="co-type badge-pvt">Private</span><div class="co-city">Chennai</div><div class="co-crops">Agrochemical Marketing</div></div>
  </div>
</div>

<!-- PUNJAB / HARYANA -->
<div class="state-block">
  <div class="state-header" onclick="toggleState(this)">
    <h3>📍 Punjab & Haryana</h3><span class="count">6 Companies</span><span class="toggle">▾</span>
  </div>
  <div class="company-grid">
    <div class="company-card"><div class="co-name">NFL — Nangal & Bathinda Plants</div><span class="co-type badge-psu">Central PSU</span><div class="co-city">Nangal, Punjab; Bathinda, Punjab</div><div class="co-crops">Urea, Ammonia</div></div>
    <div class="company-card"><div class="co-name">NFL — Panipat Plant</div><span class="co-type badge-psu">Central PSU</span><div class="co-city">Panipat, Haryana</div><div class="co-crops">Urea</div></div>
    <div class="company-card"><div class="co-name">Punjab Agro Industries Corp Ltd (PAIC)</div><span class="co-type badge-govt">State Govt</span><div class="co-city">Chandigarh</div><div class="co-crops">Agri Inputs, Pesticides, Fertilizers Distribution</div></div>
    <div class="company-card"><div class="co-name">Rallis India — Northern Region</div><span class="co-type badge-pvt">Private</span><div class="co-city">Punjab / Haryana</div><div class="co-crops">Pesticide Formulations, Soil Treatments</div></div>
    <div class="company-card"><div class="co-name">Nagarjuna Fertchem (NFL JV distribution)</div><span class="co-type badge-pvt">Private</span><div class="co-city">Haryana</div><div class="co-crops">Specialty Fertilizers</div></div>
    <div class="company-card"><div class="co-name">IFFCO — Phulpur & Aonla Plants</div><span class="co-type badge-coop">Cooperative</span><div class="co-city">Prayagraj (UP) — close to Haryana network</div><div class="co-crops">Urea, DAP</div></div>
  </div>
</div>

<!-- KARNATAKA -->
<div class="state-block">
  <div class="state-header" onclick="toggleState(this)">
    <h3>📍 Karnataka</h3><span class="count">6 Companies</span><span class="toggle">▾</span>
  </div>
  <div class="company-grid">
    <div class="company-card"><div class="co-name">Mangalore Chemicals & Fertilizers Ltd (MCFL)</div><span class="co-type badge-pvt">Private</span><div class="co-city">Mangalore</div><div class="co-crops">Urea, DAP, Complex Fertilizers</div></div>
    <div class="company-card"><div class="co-name">Karnataka Agro Chemicals</div><span class="co-type badge-pvt">Private</span><div class="co-city">Mahalaxmipuram, Bangalore</div><div class="co-crops">Agrochemical Formulations</div></div>
    <div class="company-card"><div class="co-name">Multiplex Fertilizer Pvt Ltd</div><span class="co-type badge-pvt">Private</span><div class="co-city">Bangalore</div><div class="co-crops">Micronutrients, Water Soluble Fertilizers</div></div>
    <div class="company-card"><div class="co-name">Rallis India — Bangalore Plant</div><span class="co-type badge-pvt">Private</span><div class="co-city">Bangalore</div><div class="co-crops">Herbicide & Fungicide Manufacturing</div></div>
    <div class="company-card"><div class="co-name">NSC Farm — Raichur</div><span class="co-type badge-psu">Central PSU</span><div class="co-city">Raichur, Karnataka</div><div class="co-crops">Certified Seeds, Soil Health (Government Farm)</div></div>
    <div class="company-card"><div class="co-name">Excel Crop Care Ltd (UPL) — Karnataka</div><span class="co-type badge-pvt">Private</span><div class="co-city">Bangalore (Regional)</div><div class="co-crops">Crop Protection Products</div></div>
  </div>
</div>

<!-- ODISHA / JHARKHAND / WB -->
<div class="state-block">
  <div class="state-header" onclick="toggleState(this)">
    <h3>📍 Odisha, Jharkhand & West Bengal</h3><span class="count">5 Companies</span><span class="toggle">▾</span>
  </div>
  <div class="company-grid">
    <div class="company-card"><div class="co-name">Paradeep Phosphates Ltd (PPL)</div><span class="co-type badge-pvt">Private</span><div class="co-city">Paradeep, Odisha</div><div class="co-crops">DAP, NPK, SSP, Phosphatic Fertilizers</div></div>
    <div class="company-card"><div class="co-name">Talcher Fertilizers Ltd (TFL)</div><span class="co-type badge-psu">Central PSU (JV)</span><div class="co-city">Talcher, Odisha</div><div class="co-crops">Coal Gasification–based Urea (under construction)</div></div>
    <div class="company-card"><div class="co-name">Hindustan Fertilizer Corp Ltd (HFC)</div><span class="co-type badge-psu">Central PSU</span><div class="co-city">Sindri, Jharkhand</div><div class="co-crops">Urea, DAP (Revival stage)</div></div>
    <div class="company-card"><div class="co-name">West Bengal Agro Industries Corp (WBAIC)</div><span class="co-type badge-govt">State Govt</span><div class="co-city">Kolkata</div><div class="co-crops">Agri Inputs Distribution</div></div>
    <div class="company-card"><div class="co-name">Bayer CropScience — Eastern Region</div><span class="co-type badge-mnc">MNC</span><div class="co-city">Kolkata</div><div class="co-crops">Herbicides, Insecticides, Fungicides</div></div>
  </div>
</div>

<!-- ASSAM / NORTHEAST -->
<div class="state-block">
  <div class="state-header" onclick="toggleState(this)">
    <h3>📍 Assam & Northeast India</h3><span class="count">3 Companies</span><span class="toggle">▾</span>
  </div>
  <div class="company-grid">
    <div class="company-card"><div class="co-name">Brahmaputra Valley Fertilizer Corp Ltd (BVFCL)</div><span class="co-type badge-psu">Central PSU</span><div class="co-city">Namrup, Assam</div><div class="co-crops">Urea, Ammonia</div></div>
    <div class="company-card"><div class="co-name">Assam Agro Industries Dev Corp Ltd (AAIDC)</div><span class="co-type badge-govt">State Govt</span><div class="co-city">Guwahati, Assam</div><div class="co-crops">Fertilizer & Pesticide Distribution</div></div>
    <div class="company-card"><div class="co-name">NFL — Distribution Network Northeast</div><span class="co-type badge-psu">Central PSU</span><div class="co-city">Pan Northeast</div><div class="co-crops">Urea, Bio-fertilizers</div></div>
  </div>
</div>

<!-- GOA -->
<div class="state-block">
  <div class="state-header" onclick="toggleState(this)">
    <h3>📍 Goa</h3><span class="count">2 Companies</span><span class="toggle">▾</span>
  </div>
  <div class="company-grid">
    <div class="company-card"><div class="co-name">Zuari Agro Chemicals Ltd</div><span class="co-type badge-pvt">Private</span><div class="co-city">Zuarinagar, Goa</div><div class="co-crops">Urea, NPK, DAP, Crop Protection (Jai Kisaan brand)</div></div>
    <div class="company-card"><div class="co-name">Goa Fertilizers (Zuari Agro Plant)</div><span class="co-type badge-pvt">Private</span><div class="co-city">Sancoale, Goa</div><div class="co-crops">Complex Fertilizers, Phosphatic</div></div>
  </div>
</div>

<!-- PAN INDIA / MULTINATIONAL -->
<div class="state-block">
  <div class="state-header" onclick="toggleState(this)">
    <h3>📍 Pan India / Multinational (Multiple States)</h3><span class="count">10 Companies</span><span class="toggle">▾</span>
  </div>
  <div class="company-grid">
    <div class="company-card"><div class="co-name">IFFCO (Indian Farmers Fertiliser Co-op)</div><span class="co-type badge-coop">Cooperative</span><div class="co-city">New Delhi (HQ) — Plants in UP, Gujarat, Rajasthan, Odisha, WB</div><div class="co-crops">Urea, DAP, NPK — World's Largest Cooperative</div></div>
    <div class="company-card"><div class="co-name">Syngenta India Pvt Ltd</div><span class="co-type badge-mnc">MNC</span><div class="co-city">Mumbai (HQ) — Pan India</div><div class="co-crops">Herbicides, Fungicides, Insecticides, Seeds</div></div>
    <div class="company-card"><div class="co-name">ADAMA India Pvt Ltd</div><span class="co-type badge-mnc">MNC</span><div class="co-city">Mumbai (HQ) — Pan India</div><div class="co-crops">Crop Protection, Off-patent Molecules</div></div>
    <div class="company-card"><div class="co-name">Biostadt India Ltd</div><span class="co-type badge-pvt">Private</span><div class="co-city">Mumbai (HQ) — Pan India</div><div class="co-crops">Biopesticides, Specialty Nutrients, Plant Growth Regulators</div></div>
    <div class="company-card"><div class="co-name">Godrej Agrovet Ltd</div><span class="co-type badge-pvt">Private</span><div class="co-city">Mumbai — Pan India</div><div class="co-crops">Crop Protection, Agri Inputs, Animal Feed</div></div>
    <div class="company-card"><div class="co-name">Grasim Industries Ltd (Aditya Birla)</div><span class="co-type badge-pvt">Private</span><div class="co-city">Mumbai — Pan India</div><div class="co-crops">Chemical Fertilizer Intermediates</div></div>
    <div class="company-card"><div class="co-name">Corteva Agriscience India (DuPont Pioneer)</div><span class="co-type badge-mnc">MNC</span><div class="co-city">Hyderabad / Pan India</div><div class="co-crops">Herbicides, Insecticides, Seeds</div></div>
    <div class="company-card"><div class="co-name">Yara Fertilisers India Pvt Ltd</div><span class="co-type badge-mnc">MNC (Norway)</span><div class="co-city">Bangalore / Pan India</div><div class="co-crops">Specialty Nutrients, Water Soluble Fertilizers, CN</div></div>
    <div class="company-card"><div class="co-name">Haifa Negev Technologies Ltd</div><span class="co-type badge-mnc">MNC (Israel)</span><div class="co-city">Pan India</div><div class="co-crops">Water Soluble Fertilizers, Fertigation</div></div>
    <div class="company-card"><div class="co-name">RAMA Phosphates Ltd</div><span class="co-type badge-pvt">Private</span><div class="co-city">Mumbai / Gujarat Plants</div><div class="co-crops">SSP, Sulphuric Acid, Zinc Sulphate</div></div>
  </div>
</div>

</div>
<!-- END TAB 1 -->

<!-- ===================== TAB 2: SEED COMPANIES ===================== -->
<div id="seed" class="section">

<div class="section-intro">
  <strong>For Genetics & Plant Breeding students:</strong> Seed companies hire for plant breeding, variety development, QC, seed production management, biotechnology, molecular markers, field trials, and technical marketing. India has both public sector seed corporations and a large private hybrid seed industry.
</div>

<!-- ANDHRA PRADESH / TELANGANA -->
<div class="state-block">
  <div class="state-header" onclick="toggleState(this)">
    <h3>📍 Andhra Pradesh & Telangana</h3><span class="count">12 Companies</span><span class="toggle">▾</span>
  </div>
  <div class="company-grid">
    <div class="company-card"><div class="co-name">Nuziveedu Seeds Ltd (NSL)</div><span class="co-type badge-pvt">Private</span><div class="co-city">Hyderabad</div><div class="co-crops">Cotton, Maize, Rice, Pearl Millet, Vegetables — 24 crops</div></div>
    <div class="company-card"><div class="co-name">Kaveri Seed Company Ltd</div><span class="co-type badge-pvt">Private</span><div class="co-city">Secunderabad, Telangana</div><div class="co-crops">Maize, Cotton, Sunflower, Paddy, Vegetables</div></div>
    <div class="company-card"><div class="co-name">Rasi Seeds Pvt Ltd</div><span class="co-type badge-pvt">Private</span><div class="co-city">Attur, Salem (registered) / Hyderabad office</div><div class="co-crops">Cotton, Maize, Paddy, Pearl Millet</div></div>
    <div class="company-card"><div class="co-name">Advanta Seeds Ltd (UPL Group)</div><span class="co-type badge-pvt">Private</span><div class="co-city">Hyderabad</div><div class="co-crops">Maize, Pearl Millet, Canola, Sorghum, Sunflower</div></div>
    <div class="company-card"><div class="co-name">Syngenta India — Hyderabad Seed R&D</div><span class="co-type badge-mnc">MNC</span><div class="co-city">Hyderabad</div><div class="co-crops">Corn, Rice, Vegetables — Seed Health Lab</div></div>
    <div class="company-card"><div class="co-name">SeedWorks International Pvt Ltd</div><span class="co-type badge-pvt">Private</span><div class="co-city">Hyderabad</div><div class="co-crops">Rice, Corn, Vegetables</div></div>
    <div class="company-card"><div class="co-name">Sriram Bioseed Genetics (Sriram Fertilisers)</div><span class="co-type badge-pvt">Private</span><div class="co-city">Hyderabad</div><div class="co-crops">Hybrid Vegetables, Maize, Sunflower</div></div>
    <div class="company-card"><div class="co-name">Vibha Seeds Pvt Ltd</div><span class="co-type badge-pvt">Private</span><div class="co-city">Hyderabad</div><div class="co-crops">Cotton, Paddy, Maize</div></div>
    <div class="company-card"><div class="co-name">Ankur Seeds Pvt Ltd</div><span class="co-type badge-pvt">Private</span><div class="co-city">Nagpur/Hyderabad</div><div class="co-crops">Cotton, Vegetables, Grain Crops</div></div>
    <div class="company-card"><div class="co-name">Ajeet Seeds Pvt Ltd</div><span class="co-type badge-pvt">Private</span><div class="co-city">Latur / Hyderabad</div><div class="co-crops">Soybean, Cotton, Maize</div></div>
    <div class="company-card"><div class="co-name">Vasant Seeds India Ltd</div><span class="co-type badge-pvt">Private</span><div class="co-city">Hyderabad</div><div class="co-crops">Hybrid Vegetables, Field Crops</div></div>
    <div class="company-card"><div class="co-name">AP State Seeds Dev Corp (APSSDC)</div><span class="co-type badge-govt">State Govt</span><div class="co-city">Hyderabad</div><div class="co-crops">Foundation & Certified Seeds, Govt varieties</div></div>
  </div>
</div>

<!-- MAHARASHTRA -->
<div class="state-block">
  <div class="state-header" onclick="toggleState(this)">
    <h3>📍 Maharashtra</h3><span class="count">10 Companies</span><span class="toggle">▾</span>
  </div>
  <div class="company-grid">
    <div class="company-card"><div class="co-name">Mahyco Seeds — Maharashtra Hybrid Seeds Co.</div><span class="co-type badge-pvt">Private</span><div class="co-city">Jalna / Mumbai (HQ)</div><div class="co-crops">Cotton, Maize, Paddy, Wheat, Vegetables — Pioneer since 1964</div></div>
    <div class="company-card"><div class="co-name">Rallis India Ltd (Seeds Division)</div><span class="co-type badge-pvt">Private (Tata)</span><div class="co-city">Mumbai</div><div class="co-crops">Paddy, Cotton, Field Crops</div></div>
    <div class="company-card"><div class="co-name">Ajeet Seeds Pvt Ltd</div><span class="co-type badge-pvt">Private</span><div class="co-city">Latur, Maharashtra</div><div class="co-crops">Soybean, Cotton, Maize</div></div>
    <div class="company-card"><div class="co-name">Krishidhan Seeds Pvt Ltd</div><span class="co-type badge-pvt">Private</span><div class="co-city">Pune (Corp Office) / Indore registered</div><div class="co-crops">Cotton, Cereals, Pulses, Oilseeds, Fodder</div></div>
    <div class="company-card"><div class="co-name">Pravardhan Seeds Pvt Ltd</div><span class="co-type badge-pvt">Private</span><div class="co-city">Aurangabad, Maharashtra</div><div class="co-crops">Soybean, Cotton, Vegetables</div></div>
    <div class="company-card"><div class="co-name">Nirmal Seeds Pvt Ltd</div><span class="co-type badge-pvt">Private</span><div class="co-city">Jalgaon, Maharashtra</div><div class="co-crops">Cotton, Soybean, Vegetables</div></div>
    <div class="company-card"><div class="co-name">Bayer CropScience — Seeds Division</div><span class="co-type badge-mnc">MNC</span><div class="co-city">Thane / Mumbai</div><div class="co-crops">Hybrid Vegetables, Oilseeds, Cotton</div></div>
    <div class="company-card"><div class="co-name">Corteva Agriscience (DuPont Pioneer) — Maize Research</div><span class="co-type badge-mnc">MNC</span><div class="co-city">Hyderabad / Maharashtra R&D sites</div><div class="co-crops">Maize, Sunflower, Sorghum Hybrids</div></div>
    <div class="company-card"><div class="co-name">Basant Agro Tech India Ltd</div><span class="co-type badge-pvt">Private</span><div class="co-city">Akola, Maharashtra</div><div class="co-crops">Cotton, Soybean, Maize</div></div>
    <div class="company-card"><div class="co-name">National Seed Corp — Mumbai Regional</div><span class="co-type badge-psu">Central PSU</span><div class="co-city">Mumbai</div><div class="co-crops">Government Certified Seeds</div></div>
  </div>
</div>

<!-- KARNATAKA -->
<div class="state-block">
  <div class="state-header" onclick="toggleState(this)">
    <h3>📍 Karnataka</h3><span class="count">8 Companies</span><span class="toggle">▾</span>
  </div>
  <div class="company-grid">
    <div class="company-card"><div class="co-name">Namdhari Seeds Pvt Ltd</div><span class="co-type badge-pvt">Private</span><div class="co-city">Bidadi, Ramanagara, Karnataka</div><div class="co-crops">Vegetables, Hybrid Seeds — Global Contract Production</div></div>
    <div class="company-card"><div class="co-name">Krishidhan Seeds (Bangalore Corp Office)</div><span class="co-type badge-pvt">Private</span><div class="co-city">Bangalore</div><div class="co-crops">Cotton, Field Crops — R&D Hub</div></div>
    <div class="company-card"><div class="co-name">Indo-American Hybrid Seeds (India) Pvt Ltd</div><span class="co-type badge-pvt">Private</span><div class="co-city">Bangalore</div><div class="co-crops">Vegetables, Maize, Sunflower</div></div>
    <div class="company-card"><div class="co-name">Karnataka State Seeds Corp (KSSC)</div><span class="co-type badge-govt">State Govt</span><div class="co-city">Bangalore</div><div class="co-crops">Foundation & Certified Seeds</div></div>
    <div class="company-card"><div class="co-name">Syngenta India — Vegetable Seed R&D Karnataka</div><span class="co-type badge-mnc">MNC</span><div class="co-city">Bangalore / Haveri</div><div class="co-crops">Tomato, Okra, Chilli, Cucurbit Hybrids</div></div>
    <div class="company-card"><div class="co-name">Nunhems India (BASF Seeds)</div><span class="co-type badge-mnc">MNC</span><div class="co-city">Bangalore</div><div class="co-crops">Vegetable Seeds, Specialty Hybrids</div></div>
    <div class="company-card"><div class="co-name">VNR Seeds Pvt Ltd (Karnataka office)</div><span class="co-type badge-pvt">Private</span><div class="co-city">Raipur HQ / Karnataka operations</div><div class="co-crops">Hybrid Vegetables, Field Crops</div></div>
    <div class="company-card"><div class="co-name">Mahyco — Karnataka Research Station</div><span class="co-type badge-pvt">Private</span><div class="co-city">Dharwad, Karnataka</div><div class="co-crops">Cotton, Maize Breeding</div></div>
  </div>
</div>

<!-- TAMIL NADU -->
<div class="state-block">
  <div class="state-header" onclick="toggleState(this)">
    <h3>📍 Tamil Nadu</h3><span class="count">6 Companies</span><span class="toggle">▾</span>
  </div>
  <div class="company-grid">
    <div class="company-card"><div class="co-name">Rasi Seeds Pvt Ltd (HQ)</div><span class="co-type badge-pvt">Private</span><div class="co-city">Attur, Salem, Tamil Nadu</div><div class="co-crops">Cotton, Maize, Paddy, Pearl Millet — Cotton Hybrid Pioneer</div></div>
    <div class="company-card"><div class="co-name">Tamil Nadu Seeds Corp Ltd (TNSC)</div><span class="co-type badge-govt">State Govt</span><div class="co-city">Chennai</div><div class="co-crops">Paddy, Pulses, Oilseeds — Government Certified Seeds</div></div>
    <div class="company-card"><div class="co-name">Sungro Seeds India Pvt Ltd</div><span class="co-type badge-pvt">Private</span><div class="co-city">Tamil Nadu</div><div class="co-crops">Hybrid Vegetables</div></div>
    <div class="company-card"><div class="co-name">Vikima Seeds Pvt Ltd</div><span class="co-type badge-pvt">Private</span><div class="co-city">Salem, Tamil Nadu</div><div class="co-crops">Cotton, Field Crops</div></div>
    <div class="company-card"><div class="co-name">JK Agri Genetics — Tamil Nadu Operations</div><span class="co-type badge-pvt">Private</span><div class="co-city">Tamil Nadu / Hyderabad HQ</div><div class="co-crops">Cotton, Maize, Vegetables</div></div>
    <div class="company-card"><div class="co-name">Corteva — Tamil Nadu Seed Production</div><span class="co-type badge-mnc">MNC</span><div class="co-city">Tamil Nadu</div><div class="co-crops">Maize, Pearl Millet Contract Production</div></div>
  </div>
</div>

<!-- UTTAR PRADESH -->
<div class="state-block">
  <div class="state-header" onclick="toggleState(this)">
    <h3>📍 Uttar Pradesh & Delhi NCR</h3><span class="count">7 Companies</span><span class="toggle">▾</span>
  </div>
  <div class="company-grid">
    <div class="company-card"><div class="co-name">National Seeds Corporation Ltd (NSC)</div><span class="co-type badge-psu">Central PSU</span><div class="co-city">New Delhi (HQ); Farms across India</div><div class="co-crops">900+ varieties, 80 crops — Wheat, Pulses, Oilseeds, Vegetables</div></div>
    <div class="company-card"><div class="co-name">KRIBHCO Seeds (Krishak Bharati Co-op)</div><span class="co-type badge-coop">Cooperative</span><div class="co-city">Noida, UP</div><div class="co-crops">Hybrid Maize, Pearl Millet, Paddy</div></div>
    <div class="company-card"><div class="co-name">UP State Seed Corp Ltd (UPSSCO)</div><span class="co-type badge-govt">State Govt</span><div class="co-city">Lucknow, Uttar Pradesh</div><div class="co-crops">Wheat, Paddy, Pulses — State variety distribution</div></div>
    <div class="company-card"><div class="co-name">JK Agri Genetics Ltd</div><span class="co-type badge-pvt">Private</span><div class="co-city">Hyderabad / Pan India</div><div class="co-crops">Cotton, Maize, Vegetables</div></div>
    <div class="company-card"><div class="co-name">Proagro Seed Company (Bayer Group)</div><span class="co-type badge-mnc">MNC</span><div class="co-city">Delhi NCR</div><div class="co-crops">Hybrid Seeds</div></div>
    <div class="company-card"><div class="co-name">Dow AgroSciences India (Corteva) — North</div><span class="co-type badge-mnc">MNC</span><div class="co-city">Delhi NCR</div><div class="co-crops">Maize, Pearl Millet, Wheat Seeds</div></div>
    <div class="company-card"><div class="co-name">Kalash Seeds Pvt Ltd</div><span class="co-type badge-pvt">Private</span><div class="co-city">Jalna (Maharashtra) / North India ops</div><div class="co-crops">Cotton, Vegetables</div></div>
  </div>
</div>

<!-- RAJASTHAN / MP -->
<div class="state-block">
  <div class="state-header" onclick="toggleState(this)">
    <h3>📍 Rajasthan & Madhya Pradesh</h3><span class="count">5 Companies</span><span class="toggle">▾</span>
  </div>
  <div class="company-grid">
    <div class="company-card"><div class="co-name">NSC — Suratgarh Farm</div><span class="co-type badge-psu">Central PSU</span><div class="co-city">Suratgarh, Rajasthan</div><div class="co-crops">Wheat, Barley, Mustard, Fish Seeds</div></div>
    <div class="company-card"><div class="co-name">Rajasthan State Seeds Corp (RSSCO)</div><span class="co-type badge-govt">State Govt</span><div class="co-city">Jaipur, Rajasthan</div><div class="co-crops">Wheat, Barley, Mustard, Gram</div></div>
    <div class="company-card"><div class="co-name">MP State Seeds Corp (MPSSC)</div><span class="co-type badge-govt">State Govt</span><div class="co-city">Bhopal</div><div class="co-crops">Soybean, Wheat, Maize, Paddy</div></div>
    <div class="company-card"><div class="co-name">Krishidhan Seeds Pvt Ltd (Registered HQ)</div><span class="co-type badge-pvt">Private</span><div class="co-city">Indore, Madhya Pradesh</div><div class="co-crops">Cotton, Cereals, Pulses, Oilseeds, Fodder Crops</div></div>
    <div class="company-card"><div class="co-name">Ganga Kaveri Seeds Pvt Ltd</div><span class="co-type badge-pvt">Private</span><div class="co-city">Hyderabad / MP operations</div><div class="co-crops">Paddy, Cotton, Maize</div></div>
  </div>
</div>

<!-- PUNJAB / HARYANA -->
<div class="state-block">
  <div class="state-header" onclick="toggleState(this)">
    <h3>📍 Punjab & Haryana</h3><span class="count">5 Companies</span><span class="toggle">▾</span>
  </div>
  <div class="company-grid">
    <div class="company-card"><div class="co-name">Punjab State Seeds Corp (PUNSEED)</div><span class="co-type badge-govt">State Govt</span><div class="co-city">Chandigarh</div><div class="co-crops">Wheat, Paddy, Maize, Pulses</div></div>
    <div class="company-card"><div class="co-name">Haryana State Seeds Dev Corp (HSSDC)</div><span class="co-type badge-govt">State Govt</span><div class="co-city">Panchkula / Hisar</div><div class="co-crops">Wheat, Rice, Bajra, Mustard</div></div>
    <div class="company-card"><div class="co-name">NSC — Northern Region</div><span class="co-type badge-psu">Central PSU</span><div class="co-city">Pan Punjab/Haryana</div><div class="co-crops">Wheat, Paddy, Certified Seeds</div></div>
    <div class="company-card"><div class="co-name">Pioneer Hi-Bred (Corteva) — North India Maize</div><span class="co-type badge-mnc">MNC</span><div class="co-city">Punjab / Haryana</div><div class="co-crops">Maize Hybrids, Pearl Millet</div></div>
    <div class="company-card"><div class="co-name">Syngenta — Northern Seed Production</div><span class="co-type badge-mnc">MNC</span><div class="co-city">Haryana</div><div class="co-crops">Hybrid Seed Production Contracts</div></div>
  </div>
</div>

<!-- CHHATTISGARH / ODISHA -->
<div class="state-block">
  <div class="state-header" onclick="toggleState(this)">
    <h3>📍 Chhattisgarh & Odisha</h3><span class="count">3 Companies</span><span class="toggle">▾</span>
  </div>
  <div class="company-grid">
    <div class="company-card"><div class="co-name">VNR Seeds Pvt Ltd</div><span class="co-type badge-pvt">Private</span><div class="co-city">Raipur, Chhattisgarh</div><div class="co-crops">Paddy, Vegetable Hybrids, Maize</div></div>
    <div class="company-card"><div class="co-name">Chhattisgarh State Seeds Corp Ltd</div><span class="co-type badge-govt">State Govt</span><div class="co-city">Raipur, Chhattisgarh</div><div class="co-crops">Paddy, Wheat, Pulses</div></div>
    <div class="company-card"><div class="co-name">Odisha State Seeds Corp (OSSC)</div><span class="co-type badge-govt">State Govt</span><div class="co-city">Bhubaneswar</div><div class="co-crops">Paddy, Maize, Pulse Seeds</div></div>
  </div>
</div>

</div>
<!-- END TAB 2 -->

<!-- ===================== TAB 3: AGRI MBA ===================== -->
<div id="mba" class="section">

<div class="section-intro">
  <strong>For Agri-MBA Graduates:</strong> These companies hire for agribusiness management, commodity trading, supply chain, rural marketing, agri-finance, market research, export management, FPO management, and corporate relations. Includes commodity exchanges, agri-trading MNCs, FMCG companies with agri divisions, banks, export organizations, and government bodies.
</div>

<!-- MAHARASHTRA -->
<div class="state-block">
  <div class="state-header" onclick="toggleState(this)">
    <h3>📍 Maharashtra (Mumbai)</h3><span class="count">15 Companies</span><span class="toggle">▾</span>
  </div>
  <div class="company-grid">
    <div class="company-card"><div class="co-name">NCDEX — National Commodity & Derivatives Exchange</div><span class="co-type badge-trade">Exchange</span><div class="co-city">Mumbai</div><div class="co-crops">Commodity Futures & Options, Agri Derivatives</div></div>
    <div class="company-card"><div class="co-name">MCX — Multi Commodity Exchange of India</div><span class="co-type badge-trade">Exchange</span><div class="co-city">Mumbai</div><div class="co-crops">Metal, Energy & Agri Commodity Derivatives</div></div>
    <div class="company-card"><div class="co-name">APEDA — Agricultural and Processed Food Products Export Dev Authority</div><span class="co-type badge-govt">Central Govt</span><div class="co-city">Mumbai (Regional)</div><div class="co-crops">Agri Export Promotion, Trade Development</div></div>
    <div class="company-card"><div class="co-name">UPL Limited — Agribusiness HQ</div><span class="co-type badge-pvt">Private</span><div class="co-city">Mumbai</div><div class="co-crops">Global Agri Business, Supply Chain, Marketing</div></div>
    <div class="company-card"><div class="co-name">Godrej Agrovet Ltd — Corporate</div><span class="co-type badge-pvt">Private</span><div class="co-city">Mumbai</div><div class="co-crops">Agribusiness, Animal Feed, Palm Oil, Crop Protection</div></div>
    <div class="company-card"><div class="co-name">Bunge India Pvt Ltd</div><span class="co-type badge-mnc">MNC (Agri Trading)</span><div class="co-city">Mumbai</div><div class="co-crops">Edible Oils, Oilseed Trading, Agri Commodities</div></div>
    <div class="company-card"><div class="co-name">Louis Dreyfus Company India</div><span class="co-type badge-mnc">MNC (Agri Trading)</span><div class="co-city">Mumbai</div><div class="co-crops">Grain, Oilseed, Sugar, Cotton Commodity Trading</div></div>
    <div class="company-card"><div class="co-name">Cargill India Pvt Ltd</div><span class="co-type badge-mnc">MNC (Agri Trading)</span><div class="co-city">Mumbai/Gurugram</div><div class="co-crops">Grain, Oilseeds, Animal Nutrition, Supply Chain</div></div>
    <div class="company-card"><div class="co-name">Olam Agri India Ltd</div><span class="co-type badge-mnc">MNC (Agri Trading)</span><div class="co-city">Mumbai</div><div class="co-crops">Cashew, Cotton, Spices, Grains — Global Origination</div></div>
    <div class="company-card"><div class="co-name">Mahindra Agri Solutions Ltd</div><span class="co-type badge-pvt">Private</span><div class="co-city">Mumbai</div><div class="co-crops">FPO Management, Agri Tech, Farm Advisory</div></div>
    <div class="company-card"><div class="co-name">NABARD — National Bank for Agriculture & Rural Dev</div><span class="co-type badge-psu">Development Bank</span><div class="co-city">Mumbai (HQ)</div><div class="co-crops">Agri Finance, Rural Development, FPO Funding</div></div>
    <div class="company-card"><div class="co-name">RaboBank India</div><span class="co-type badge-mnc">MNC (Agri Finance)</span><div class="co-city">Mumbai</div><div class="co-crops">Food & Agri Finance, Sector Banking</div></div>
    <div class="company-card"><div class="co-name">Tata Consumer Products Ltd — Agri Division</div><span class="co-type badge-pvt">Private</span><div class="co-city">Mumbai</div><div class="co-crops">Tea, Spices, Agri Supply Chain</div></div>
    <div class="company-card"><div class="co-name">NABFINS (NABARD Subsidiary)</div><span class="co-type badge-psu">NBFC</span><div class="co-city">Mumbai</div><div class="co-crops">Rural Finance, Microfinance for Farmers</div></div>
    <div class="company-card"><div class="co-name">Aeon International (Agri Commodities Broking)</div><span class="co-type badge-pvt">Private</span><div class="co-city">Goregaon, Mumbai</div><div class="co-crops">Wheat, Rice, Maize, Soybean Meal, Spices Trading</div></div>
  </div>
</div>

<!-- DELHI NCR -->
<div class="state-block">
  <div class="state-header" onclick="toggleState(this)">
    <h3>📍 Delhi NCR</h3><span class="count">12 Companies</span><span class="toggle">▾</span>
  </div>
  <div class="company-grid">
    <div class="company-card"><div class="co-name">NAFED — National Cooperative Exports Ltd</div><span class="co-type badge-coop">Cooperative</span><div class="co-city">New Delhi</div><div class="co-crops">Agri Procurement, Price Support, Export</div></div>
    <div class="company-card"><div class="co-name">NCCF — National Cooperative Consumer Federation</div><span class="co-type badge-coop">Cooperative</span><div class="co-city">New Delhi</div><div class="co-crops">Consumer Commodity Distribution</div></div>
    <div class="company-card"><div class="co-name">APEDA Headquarters</div><span class="co-type badge-govt">Central Govt</span><div class="co-city">New Delhi</div><div class="co-crops">Agri Export Promotion, GI Certification, Policy</div></div>
    <div class="company-card"><div class="co-name">SFAC — Small Farmers Agri Business Consortium</div><span class="co-type badge-govt">Central Govt</span><div class="co-city">New Delhi</div><div class="co-crops">FPO Promotion, Venture Capital Assistance</div></div>
    <div class="company-card"><div class="co-name">CWC — Central Warehousing Corporation</div><span class="co-type badge-psu">Central PSU</span><div class="co-city">New Delhi</div><div class="co-crops">Agri Warehousing, Logistics, Cold Chain</div></div>
    <div class="company-card"><div class="co-name">FCI — Food Corporation of India</div><span class="co-type badge-psu">Central PSU</span><div class="co-city">New Delhi (HQ)</div><div class="co-crops">Foodgrain Procurement, Storage, Distribution (PDS)</div></div>
    <div class="company-card"><div class="co-name">MMTC Ltd (Metals & Minerals Trading Corp)</div><span class="co-type badge-psu">Central PSU</span><div class="co-city">New Delhi</div><div class="co-crops">Agri Commodity Export, Fertilizer Import</div></div>
    <div class="company-card"><div class="co-name">IARI — Tech Transfer & Agri Business</div><span class="co-type badge-govt">Central Govt</span><div class="co-city">New Delhi</div><div class="co-crops">Seed Tech Transfer, Consulting</div></div>
    <div class="company-card"><div class="co-name">ITC Limited — Agri Business Division</div><span class="co-type badge-pvt">Private</span><div class="co-city">New Delhi / Hyderabad HQ</div><div class="co-crops">eChoupal, Wheat, Soybean, Tobacco, Spices Procurement</div></div>
    <div class="company-card"><div class="co-name">BigHaat Agro Pvt Ltd</div><span class="co-type badge-pvt">AgriTech</span><div class="co-city">Bangalore / Delhi NCR</div><div class="co-crops">Digital Agri Input Platform</div></div>
    <div class="company-card"><div class="co-name">Ninjacart (Walmart / Tiger Global)</div><span class="co-type badge-pvt">AgriTech</span><div class="co-city">Bangalore / Delhi ops</div><div class="co-crops">Fresh Produce Supply Chain, B2B Agri</div></div>
    <div class="company-card"><div class="co-name">DeHaat (Green Agrevolution Pvt Ltd)</div><span class="co-type badge-pvt">AgriTech Startup</span><div class="co-city">Patna / Delhi NCR</div><div class="co-crops">Agri Input, Advisory, Output Market for Farmers</div></div>
  </div>
</div>

<!-- ANDHRA PRADESH / TELANGANA -->
<div class="state-block">
  <div class="state-header" onclick="toggleState(this)">
    <h3>📍 Andhra Pradesh & Telangana</h3><span class="count">9 Companies</span><span class="toggle">▾</span>
  </div>
  <div class="company-grid">
    <div class="company-card"><div class="co-name">ITC Agri Business — Hyderabad</div><span class="co-type badge-pvt">Private</span><div class="co-city">Hyderabad</div><div class="co-crops">Aquaculture, Spices, Tobacco eChoupal network</div></div>
    <div class="company-card"><div class="co-name">National Bulk Handling Corp (NBHC)</div><span class="co-type badge-pvt">Private</span><div class="co-city">Hyderabad</div><div class="co-crops">Agri Commodity Storage, Testing, Collateral Mgmt</div></div>
    <div class="company-card"><div class="co-name">AP Agros (AP Agro Industries Dev Corp)</div><span class="co-type badge-govt">State Govt</span><div class="co-city">Hyderabad</div><div class="co-crops">Agri Input Supply, Fertilizer Distribution</div></div>
    <div class="company-card"><div class="co-name">Coromandel International — Agri Business</div><span class="co-type badge-pvt">Private</span><div class="co-city">Secunderabad</div><div class="co-crops">Agri Business Sales, Retail Network, Dharani brand</div></div>
    <div class="company-card"><div class="co-name">Olam Agri — South India Operations</div><span class="co-type badge-mnc">MNC</span><div class="co-city">Hyderabad</div><div class="co-crops">Cashew, Spices Origination</div></div>
    <div class="company-card"><div class="co-name">Amara Raja Group (Agri ventures)</div><span class="co-type badge-pvt">Private</span><div class="co-city">Tirupati, Andhra Pradesh</div><div class="co-crops">Agri-logistics, Cold Chain</div></div>
    <div class="company-card"><div class="co-name">WAQF / AP MARKFED</div><span class="co-type badge-govt">State Govt</span><div class="co-city">Hyderabad</div><div class="co-crops">Agri Commodity Marketing, FPO Support</div></div>
    <div class="company-card"><div class="co-name">Agri Gold Group (AP/TG)</div><span class="co-type badge-pvt">Private</span><div class="co-city">Hyderabad</div><div class="co-crops">Agri Input Distribution, Farm Services</div></div>
    <div class="company-card"><div class="co-name">Sri Rama Krishnamacharya Industries</div><span class="co-type badge-pvt">Private</span><div class="co-city">Andhra Pradesh</div><div class="co-crops">Agri Input Trading</div></div>
  </div>
</div>

<!-- KARNATAKA -->
<div class="state-block">
  <div class="state-header" onclick="toggleState(this)">
    <h3>📍 Karnataka</h3><span class="count">8 Companies</span><span class="toggle">▾</span>
  </div>
  <div class="company-grid">
    <div class="company-card"><div class="co-name">e-NAM — National Agriculture Market (Karnataka)</div><span class="co-type badge-govt">Central Govt</span><div class="co-city">Bangalore</div><div class="co-crops">Online APMC Integration, Commodity Price Discovery</div></div>
    <div class="company-card"><div class="co-name">BigHaat Agro Pvt Ltd</div><span class="co-type badge-pvt">AgriTech</span><div class="co-city">Bangalore</div><div class="co-crops">Digital Agri Input Platform, Farmer App</div></div>
    <div class="company-card"><div class="co-name">Ninjacart (Walmart backed)</div><span class="co-type badge-pvt">AgriTech</span><div class="co-city">Bangalore</div><div class="co-crops">Fresh Produce Supply Chain, B2B Agri Marketplace</div></div>
    <div class="company-card"><div class="co-name">WayCool Foods & Products Pvt Ltd</div><span class="co-type badge-pvt">AgriTech</span><div class="co-city">Bangalore / Chennai</div><div class="co-crops">Fresh Produce Distribution, Farmer Linkage</div></div>
    <div class="company-card"><div class="co-name">Gramophone (now merged / ops)</div><span class="co-type badge-pvt">AgriTech</span><div class="co-city">Indore / Bangalore</div><div class="co-crops">Advisory App, Input Sales, Crop Data</div></div>
    <div class="company-card"><div class="co-name">Karnataka State Agri Mktg Corp (KSAPC)</div><span class="co-type badge-govt">State Govt</span><div class="co-city">Bangalore</div><div class="co-crops">Commodity Market Regulation, APMC</div></div>
    <div class="company-card"><div class="co-name">Namdhari Fresh Pvt Ltd</div><span class="co-type badge-pvt">Private</span><div class="co-city">Bangalore</div><div class="co-crops">Premium Vegetable Retail, Farm-to-Fork</div></div>
    <div class="company-card"><div class="co-name">Netafim India</div><span class="co-type badge-mnc">MNC (Israel)</span><div class="co-city">Bangalore</div><div class="co-crops">Drip Irrigation, Precision Farming Solutions</div></div>
  </div>
</div>

<!-- GUJARAT -->
<div class="state-block">
  <div class="state-header" onclick="toggleState(this)">
    <h3>📍 Gujarat</h3><span class="count">7 Companies</span><span class="toggle">▾</span>
  </div>
  <div class="company-grid">
    <div class="company-card"><div class="co-name">GCMMF — Amul (Gujarat Co-op Milk Marketing Federation)</div><span class="co-type badge-coop">Cooperative</span><div class="co-city">Anand, Gujarat</div><div class="co-crops">Dairy, Cattle Feed — India's Largest FMCG Co-op</div></div>
    <div class="company-card"><div class="co-name">GUJCOMASOL — Gujarat State Cooperative Cotton Fed</div><span class="co-type badge-coop">Cooperative</span><div class="co-city">Ahmedabad</div><div class="co-crops">Cotton Procurement, Marketing, Export</div></div>
    <div class="company-card"><div class="co-name">Gujarat Agro Industries Corp (GAIC)</div><span class="co-type badge-govt">State Govt</span><div class="co-city">Gandhinagar</div><div class="co-crops">Agri Input Supply, Rural Marketing</div></div>
    <div class="company-card"><div class="co-name">Adani Agri Fresh Ltd</div><span class="co-type badge-pvt">Private</span><div class="co-city">Ahmedabad</div><div class="co-crops">Apple & Fruit Cold Chain, Agri Logistics</div></div>
    <div class="company-card"><div class="co-name">Sintex Industries (Agri Water Solutions)</div><span class="co-type badge-pvt">Private</span><div class="co-city">Kalol, Gujarat</div><div class="co-crops">Water Storage, Irrigation Infrastructure</div></div>
    <div class="company-card"><div class="co-name">NDDB — National Dairy Dev Board</div><span class="co-type badge-psu">Central PSU</span><div class="co-city">Anand, Gujarat</div><div class="co-crops">Dairy Cooperative Development, Cattle, Oilseeds</div></div>
    <div class="company-card"><div class="co-name">Origo Commodities India Pvt Ltd</div><span class="co-type badge-pvt">AgriTech</span><div class="co-city">Ahmedabad / Delhi</div><div class="co-crops">Commodity Supply Chain, Trade Finance, Warehousing</div></div>
  </div>
</div>

<!-- PUNJAB / UP / HARYANA -->
<div class="state-block">
  <div class="state-header" onclick="toggleState(this)">
    <h3>📍 Punjab, Haryana & Uttar Pradesh</h3><span class="count">8 Companies</span><span class="toggle">▾</span>
  </div>
  <div class="company-grid">
    <div class="company-card"><div class="co-name">PUNSUP — Punjab State Cooperative Supply & Mktg Fed</div><span class="co-type badge-coop">Cooperative</span><div class="co-city">Chandigarh</div><div class="co-crops">Agri Input & Output Marketing</div></div>
    <div class="company-card"><div class="co-name">CONFED — Haryana State Cooperative Supply Federation</div><span class="co-type badge-coop">Cooperative</span><div class="co-city">Chandigarh</div><div class="co-crops">Fertilizers, Pesticides Distribution</div></div>
    <div class="company-card"><div class="co-name">Pepsi Foods Pvt Ltd (PepsiCo Agri)</div><span class="co-type badge-mnc">MNC</span><div class="co-city">Channo, Punjab</div><div class="co-crops">Contract Farming — Potato, Rice, Oats</div></div>
    <div class="company-card"><div class="co-name">MARKFED Punjab (Punjab State Co-op Marketing Fed)</div><span class="co-type badge-coop">Cooperative</span><div class="co-city">Chandigarh</div><div class="co-crops">Wheat, Paddy Procurement, Basmati Export</div></div>
    <div class="company-card"><div class="co-name">Cremica Food Industries Ltd</div><span class="co-type badge-pvt">Private</span><div class="co-city">Phillaur, Punjab</div><div class="co-crops">Food Processing, Agri Value Addition</div></div>
    <div class="company-card"><div class="co-name">PCFL — Punjab Communications (Agri extension)</div><span class="co-type badge-govt">State Govt</span><div class="co-city">Chandigarh</div><div class="co-crops">Agri Extension, e-Services</div></div>
    <div class="company-card"><div class="co-name">UP Co-operative Sugar Federation (UPCF)</div><span class="co-type badge-coop">Cooperative</span><div class="co-city">Lucknow</div><div class="co-crops">Sugar, Ethanol, Molasses, Cane Procurement</div></div>
    <div class="company-card"><div class="co-name">UPML (UP Milk Fed / Parag brand)</div><span class="co-type badge-coop">Cooperative</span><div class="co-city">Lucknow</div><div class="co-crops">Dairy, Milk Collection, FMCG</div></div>
  </div>
</div>

<!-- EAST INDIA -->
<div class="state-block">
  <div class="state-header" onclick="toggleState(this)">
    <h3>📍 West Bengal, Bihar & East India</h3><span class="count">6 Companies</span><span class="toggle">▾</span>
  </div>
  <div class="company-grid">
    <div class="company-card"><div class="co-name">Tea Board of India</div><span class="co-type badge-govt">Central Govt</span><div class="co-city">Kolkata</div><div class="co-crops">Tea Promotion, Export Certification, Research</div></div>
    <div class="company-card"><div class="co-name">Jute Corporation of India</div><span class="co-type badge-psu">Central PSU</span><div class="co-city">Kolkata</div><div class="co-crops">Jute Procurement, MSP Operations</div></div>
    <div class="company-card"><div class="co-name">WBSC (West Bengal State Cooperative Marketing Fed)</div><span class="co-type badge-coop">Cooperative</span><div class="co-city">Kolkata</div><div class="co-crops">Agri Marketing, FPO Linkage</div></div>
    <div class="company-card"><div class="co-name">FCI — Eastern Region</div><span class="co-type badge-psu">Central PSU</span><div class="co-city">Kolkata</div><div class="co-crops">Foodgrain Procurement, Storage</div></div>
    <div class="company-card"><div class="co-name">Bihar State Seed Corp (BRBN)</div><span class="co-type badge-govt">State Govt</span><div class="co-city">Patna</div><div class="co-crops">Seed Business, Paddy, Wheat</div></div>
    <div class="company-card"><div class="co-name">Samunnati Financial Intermediation Pvt Ltd</div><span class="co-type badge-pvt">Agri Finance</span><div class="co-city">Chennai / Pan India</div><div class="co-crops">FPO Finance, Agri Value Chain Credit</div></div>
  </div>
</div>

<!-- PAN INDIA AGRIBUSINESS -->
<div class="state-block">
  <div class="state-header" onclick="toggleState(this)">
    <h3>📍 Pan India Agribusiness & AgriTech Companies</h3><span class="count">15 Companies</span><span class="toggle">▾</span>
  </div>
  <div class="company-grid">
    <div class="company-card"><div class="co-name">ITC Limited — Agri Business Division (ABD)</div><span class="co-type badge-pvt">Private</span><div class="co-city">Hyderabad (HQ)</div><div class="co-crops">eChoupal, Soybean, Wheat, Spices, Tobacco, Aqua</div></div>
    <div class="company-card"><div class="co-name">Cargill India Pvt Ltd</div><span class="co-type badge-mnc">MNC (USA)</span><div class="co-city">Gurugram / Mumbai</div><div class="co-crops">Grain Trading, Edible Oil, Animal Nutrition, Risk Management</div></div>
    <div class="company-card"><div class="co-name">ADM (Archer Daniels Midland) India</div><span class="co-type badge-mnc">MNC (USA)</span><div class="co-city">Mumbai</div><div class="co-crops">Oilseeds, Grain, Nutrition Ingredients</div></div>
    <div class="company-card"><div class="co-name">Wilmar International (Fortune brand)</div><span class="co-type badge-mnc">MNC (Singapore)</span><div class="co-city">Mumbai / Kandla</div><div class="co-crops">Edible Oil, Sugar, Rice, Agri Commodities</div></div>
    <div class="company-card"><div class="co-name">DCM Shriram Ltd (Hariyali Kisaan Bazaar)</div><span class="co-type badge-pvt">Private</span><div class="co-city">New Delhi</div><div class="co-crops">Agri Retail Chain, Inputs, Advisory</div></div>
    <div class="company-card"><div class="co-name">Jain Irrigation Systems Ltd</div><span class="co-type badge-pvt">Private</span><div class="co-city">Jalgaon, Maharashtra</div><div class="co-crops">Micro Irrigation, Drip/Sprinkler, Food Processing</div></div>
    <div class="company-card"><div class="co-name">Mahindra Agri Solutions Ltd</div><span class="co-type badge-pvt">Private</span><div class="co-city">Mumbai</div><div class="co-crops">AgriTech, FPO, Farm Advisory, Input Distribution</div></div>
    <div class="company-card"><div class="co-name">AgroStar India Pvt Ltd</div><span class="co-type badge-pvt">AgriTech</span><div class="co-city">Pune / Pan India</div><div class="co-crops">Digital Agri Input Sales, Advisory App</div></div>
    <div class="company-card"><div class="co-name">Ninjakart (Fresh Produce B2B)</div><span class="co-type badge-pvt">AgriTech</span><div class="co-city">Bangalore / Pan India</div><div class="co-crops">Fresh Supply Chain, Farmer Network, Retail</div></div>
    <div class="company-card"><div class="co-name">FarMart Technologies Pvt Ltd</div><span class="co-type badge-pvt">AgriTech</span><div class="co-city">New Delhi</div><div class="co-crops">Digital Market Linkage, Commodity Discovery</div></div>
    <div class="company-card"><div class="co-name">Agribazaar Online Trading Pvt Ltd</div><span class="co-type badge-pvt">AgriTech</span><div class="co-city">Gurugram</div><div class="co-crops">Online Commodity Market, Spot & Futures</div></div>
    <div class="company-card"><div class="co-name">NMPB — National Medicinal Plants Board</div><span class="co-type badge-govt">Central Govt</span><div class="co-city">New Delhi</div><div class="co-crops">Medicinal Plant Promotion, FPO Development</div></div>
    <div class="company-card"><div class="co-name">Spices Board of India</div><span class="co-type badge-govt">Central Govt</span><div class="co-city">Kochi, Kerala</div><div class="co-crops">Spice Export Promotion, Quality Certification</div></div>
    <div class="company-card"><div class="co-name">Coffee Board of India</div><span class="co-type badge-govt">Central Govt</span><div class="co-city">Bangalore</div><div class="co-crops">Coffee Research, Export, Quality Grading</div></div>
    <div class="company-card"><div class="co-name">Rubber Board of India</div><span class="co-type badge-govt">Central Govt</span><div class="co-city">Kottayam, Kerala</div><div class="co-crops">Natural Rubber Promotion, Research, Export</div></div>
  </div>
</div>

</div>
<!-- END TAB 3 -->

<footer>
  <strong>Agriculture Industries & Career Directory — India</strong><br>
  Compiled for Agronomy, Plant Breeding & Agri-MBA graduates | Organized by stream and state<br>
  <small>Data sourced from TNAU, IMARC, ACFI, NSC, FAI, and public industry sources. Updated 2024–25.</small>
</footer>

<script>
function showTab(id) {
  document.querySelectorAll('.section').forEach(s => s.classList.remove('active'));
  document.querySelectorAll('.tab-btn').forEach(b => b.classList.remove('active'));
  document.getElementById(id).classList.add('active');
  event.currentTarget.classList.add('active');
  window.scrollTo({top: 0, behavior: 'smooth'});
}

function toggleState(header) {
  const grid = header.nextElementSibling;
  const isCollapsed = header.classList.contains('collapsed');
  if (isCollapsed) {
    header.classList.remove('collapsed');
    grid.style.display = '';
  } else {
    header.classList.add('collapsed');
    grid.style.display = 'none';
  }
}
</script>
</body>
</html>
