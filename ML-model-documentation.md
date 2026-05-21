<html>
<body>
<!--StartFragment--><h1 data-section-id="iud196" data-start="0" data-end="24">ML Model Documentation</h1>
<h2 data-section-id="rzkdgm" data-start="26" data-end="37">Overview</h2>
<p data-start="39" data-end="287">This project implements an ATS (Applicant Tracking System) Fit Score prediction model using a transformer-based regression approach.<br data-start="171" data-end="174">
The model predicts how well a candidate resume matches a job description by generating a score from <strong data-start="274" data-end="286">0 to 100</strong>.</p>
<p data-start="289" data-end="407">The solution is designed to run in <strong data-start="324" data-end="362">Google Colab with GPU acceleration</strong> using Hugging Face Transformers and PyTorch.</p>
<hr data-start="409" data-end="412">
<h2 data-section-id="1d7mrtu" data-start="414" data-end="425">Features</h2>
<ul data-start="427" data-end="669">
<li data-section-id="l9iqpb" data-start="427" data-end="463">
Transformer-based regression model
</li>
<li data-section-id="v5qojw" data-start="464" data-end="509">
Resume ↔ Job Description similarity scoring
</li>
<li data-section-id="x75mt" data-start="510" data-end="532">
GPU training support
</li>
<li data-section-id="1d3epg" data-start="533" data-end="563">
Automatic evaluation metrics
</li>
<li data-section-id="1d4c54z" data-start="564" data-end="580">
Early stopping
</li>
<li data-section-id="12gi5ah" data-start="581" data-end="606">
Model checkpoint saving
</li>
<li data-section-id="1imcy73" data-start="607" data-end="642">
Prediction function for inference
</li>
<li data-section-id="lbtte0" data-start="643" data-end="669">
Exportable trained model
</li>
</ul>
<hr data-start="671" data-end="674">
<h2 data-section-id="2v1y6l" data-start="676" data-end="695">Technology Stack</h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Component | Technology
-- | --
Framework | PyTorch
Transformers | Hugging Face Transformers
Dataset Handling | Pandas
Metrics | Scikit-learn
Training Environment | Google Colab
GPU Support | CUDA / T4 GPU

</div></div>
<hr data-start="3743" data-end="3746">
<h2 data-section-id="x2diua" data-start="3748" data-end="3760">GPU Usage</h2>
<p data-start="3762" data-end="3782">Recommended runtime:</p>
<pre class="overflow-visible! px-0!" data-start="3784" data-end="3849"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Google Colab → Runtime → Change runtime type → T4 GPU</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="3851" data-end="3875">Check CUDA availability:</p>
<pre class="overflow-visible! px-0!" data-start="3877" data-end="3916"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span class="ͼ11">torch</span><span class="ͼv">.</span><span>cuda</span><span class="ͼv">.</span><span>is_available()</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="3918" data-end="3921">
<h2 data-section-id="1eia5y1" data-start="3923" data-end="3945">Directory Structure</h2>
<pre class="overflow-visible! px-0!" data-start="3947" data-end="4107"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>project/</span><br><span>│</span><br><span>├── train.csv</span><br><span>├── validation.csv</span><br><span>├── checkpoints/</span><br><span>├── models/</span><br><span>│   ├── ats_regression_model/</span><br><span>│   └── metrics.json</span><br><span>│</span><br><span>└── training_script.py</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="4109" data-end="4112">
<h2 data-section-id="mr4p7f" data-start="4114" data-end="4136">Future Improvements</h2>
<p data-start="4138" data-end="4160">Possible enhancements:</p>
<ul data-start="4162" data-end="4383">
<li data-section-id="1mky3iu" data-start="4162" data-end="4202">
CrossEncoder architecture optimization
</li>
<li data-section-id="13fmg00" data-start="4203" data-end="4230">
Larger transformer models
</li>
<li data-section-id="pif1ih" data-start="4231" data-end="4257">
Better dataset balancing
</li>
<li data-section-id="1vbzno8" data-start="4258" data-end="4281">
Hyperparameter tuning
</li>
<li data-section-id="rjqx4v" data-start="4282" data-end="4320">
Mixed precision training (FP16/BF16)
</li>
<li data-section-id="nrhk1n" data-start="4321" data-end="4334">
ONNX export
</li>
<li data-section-id="8mu6kp" data-start="4335" data-end="4355">
FastAPI deployment
</li>
<li data-section-id="9g6d95" data-start="4356" data-end="4383">
Real-time ATS scoring API
</li>
</ul>
<hr data-start="4385" data-end="4388">
<h2 data-section-id="scegnd" data-start="4390" data-end="4410">Example Use Cases</h2>
<ul data-start="4412" data-end="4538">
<li data-section-id="1a0yaxp" data-start="4412" data-end="4430">
Resume screening
</li>
<li data-section-id="1qwegjv" data-start="4431" data-end="4450">
Candidate ranking
</li>
<li data-section-id="fq8xv1" data-start="4451" data-end="4466">
HR automation
</li>
<li data-section-id="z31s02" data-start="4467" data-end="4488">
Recruitment systems
</li>
<li data-section-id="8xlygp" data-start="4489" data-end="4515">
AI-powered ATS platforms
</li>
<li data-section-id="1bj2huy" data-start="4516" data-end="4538">
Job matching systems
</li>
</ul>
<hr data-start="4540" data-end="4543">
<h2 data-section-id="8dtpi" data-start="4545" data-end="4558">Conclusion</h2>
<p data-start="4560" data-end="4775" data-is-last-node="" data-is-only-node="">This project provides a scalable transformer-based ATS scoring system capable of evaluating candidate-job compatibility using modern NLP techniques and GPU-accelerated training. </p><!--EndFragment-->
</body>
</html>