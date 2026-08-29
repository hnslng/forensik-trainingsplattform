<h2 class="section-title"><span class="number">16.1</span> Phase 1: Nicht raten, Lagebild aufbauen</h2><p>Der wichtigste erste Schritt in einer St&ouml;rung ist oft der unspektakul&auml;rste: Nicht sofort an DNS, Firewall oder "das Internet" denken, sondern zuerst das lokale Lagebild sauber aufbauen.</p><div class="callout callout-tip"><div class="callout-header">&#128269; Leitfrage</div><p>Was wei&szlig; ich sicher, was vermute ich nur, und welche Messung kann die n&auml;chste Annahme best&auml;tigen oder widerlegen? Genau so arbeitet gute Diagnose.</p></div><div class="code-block"><div class="code-header"><span class="lang">BASH</span><button class="copy-btn">Kopieren</button></div><pre><code># Eigene Sicht auf das Netz
ip addr show
ip route show

# N&auml;chsten Schritt testen
ping -c 2 192.168.1.1

# Dann weiter nach au&szlig;en pr&uuml;fen
ping -c 2 8.8.8.8
ping -c 2 google.com</code></pre></div><div class="callout callout-info"><div class="callout-header">&#9432; Warum diese Reihenfolge?</div><p>Sie trennt Ebenen sauber: erst eigene Konfiguration, dann Gateway, dann generelle Erreichbarkeit, dann Namensaufl&ouml;sung. So bekommst du aus wenigen Befehlen schon ein erstaunlich klares Bild.</p></div>