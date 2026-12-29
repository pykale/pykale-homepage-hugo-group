---
widget: blank
weight: 15
headless: true
design:
  columns: '1'
---

<div class="pk-subhead">
  <h2>Why PyKale?</h2>
  <a href="https://landscape.pytorch.org/?item=training--multimodal--pykale" title="Training → Multimodal">Listed in the PyTorch Landscape <span aria-hidden="true">→</span></a>
</div>
<div class="pk-benefits">
  <div>
    <h3>Accessible by design</h3>
    <p>Use tools from PyTorch, scikit-learn and other libraries in ready-made workflows. Adjust settings without editing Python code.</p>
  </div>
  <div>
    <h3>Built for reuse</h3>
    <p>Avoid duplicating work across projects. Reuse data loaders and evaluation code, and adapt trained models to new tasks.</p>
  </div>
  <div>
    <h3>A standardised pipeline</h3>
    <p>Use the same six stages to compare models consistently and reproduce experiments across research fields.</p>
  </div>
</div>
<div class="pk-walk" role="group" aria-labelledby="pk-explore">
  <h3 id="pk-explore">Explore the six stages</h3>
  <input id="pk-digits" type="radio" name="pk-case" aria-controls="pk-flow" checked>
  <label for="pk-digits">Digits</label>
  <input id="pk-drugs" type="radio" name="pk-case" aria-controls="pk-flow">
  <label for="pk-drugs">Drug discovery</label>
  <input id="pk-cancer" type="radio" name="pk-case" aria-controls="pk-flow">
  <label for="pk-cancer">Cancer research</label>
  <ol id="pk-flow" aria-label="Illustrative research workflow" aria-live="polite" aria-atomic="true">
    <li><strong>Load</strong>
      <span class="pk-digits">Load written and spoken digits</span>
      <span class="pk-drugs">Load drug–protein pairs</span>
      <span class="pk-cancer">Load synthetic clinical and slide data</span></li>
    <li><strong>Preprocess</strong>
      <span class="pk-digits">Normalise images and audio</span>
      <span class="pk-drugs">Encode molecules and sequences</span>
      <span class="pk-cancer">Standardise clinical variables</span></li>
    <li><strong>Embed</strong>
      <span class="pk-digits">Combine visual and audio features</span>
      <span class="pk-drugs">Combine drug and protein features</span>
      <span class="pk-cancer">Combine clinical and pathology features</span></li>
    <li><strong>Predict</strong>
      <span class="pk-digits">Identify the digit from 0 to 9</span>
      <span class="pk-drugs">Predict whether the pair interacts</span>
      <span class="pk-cancer">Estimate event risk</span></li>
    <li><strong>Evaluate</strong>
      <span class="pk-digits">Measure accuracy on test data</span>
      <span class="pk-drugs">Test on unseen pairs</span>
      <span class="pk-cancer">Check how well the model ranks risk</span></li>
    <li><strong>Interpret</strong>
      <span class="pk-digits">Find digits the model confuses</span>
      <span class="pk-drugs">Inspect attention maps</span>
      <span class="pk-cancer">Explore which inputs shaped a prediction</span></li>
  </ol>
</div>
