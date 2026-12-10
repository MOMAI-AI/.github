<p align="center">
  <br>
  <strong style="font-size:32px;letter-spacing:-0.5px;">MOMAI AI OS</strong><br>
  <em style="font-size:16px;color:#6e6e73;">Personal AI Infrastructure</em>
</p>
<br>
<p align="center">
  <strong>Identity</strong> · <strong>Personality</strong> · <strong>Capabilities</strong> · <strong>Knowledge</strong> · <strong>Memory</strong> · <strong>Runtime</strong>
</p>
<p align="center">
  Building the operating system for Personal AI Digital Twins.<br>
  Every AI should have an Identity, a Soul, Skills, Knowledge, and Memory.
</p>
<hr>
<h2>Architecture</h2>
<pre>
                        MOMAI AI OS
                             |
     -------+---------+------+------+---------+--------
     |      |         |             |         |       |
 hermes-  profile-  soul-      skill-    knowledge-  memory-
 core     system    library    engine    engine      engine
 (Runtime)(Identity)(Persona.) (Capab.)  (Knowledge) (Memory)
                             |
                        agent-center
                        (Management)
                             |
   ==================== Delivery ====================
   momai (四端源码 + 部署骨架)     momai-infra (nginx / systemd / cron)
</pre>
<h2>Repository Map</h2>
<table>
<tr><th>Layer</th><th>Repository</th><th>Role</th><th>Last sync</th></tr>
<tr><td>Runtime</td><td><a href="https://github.com/MOMAI-AI/hermes-core">hermes-core</a></td><td>Agent Runtime, Orchestration, Model Gateway</td><td>2026-12-11</td></tr>
<tr><td>Identity</td><td><a href="https://github.com/MOMAI-AI/momai-profile-system">momai-profile-system</a></td><td>AI Identity, Profile Lifecycle</td><td>2026-08-24</td></tr>
<tr><td>Personality</td><td><a href="https://github.com/MOMAI-AI/momai-soul-library">momai-soul-library</a></td><td>AI Personality Assets</td><td>2026-12-11</td></tr>
<tr><td>Capabilities</td><td><a href="https://github.com/MOMAI-AI/momai-skill-engine">momai-skill-engine</a></td><td>AI Capability Modules (45+)</td><td>2026-12-11</td></tr>
<tr><td>Knowledge</td><td><a href="https://github.com/MOMAI-AI/momai-knowledge-engine">momai-knowledge-engine</a></td><td>Knowledge Base Infrastructure</td><td>2026-08-24</td></tr>
<tr><td>Memory</td><td><a href="https://github.com/MOMAI-AI/momai-memory-engine">momai-memory-engine</a></td><td>Long-term Memory — Schema / Storage / Retrieval / Permission / Lifecycle</td><td>2026-12-11</td></tr>
<tr><td>Management</td><td><a href="https://github.com/MOMAI-AI/momai-agent-center">momai-agent-center</a></td><td>AI Lifeform Management Console (v2)</td><td>2026-08-24</td></tr>
<tr><td>Product</td><td><a href="https://github.com/MOMAI-AI/momai">momai</a></td><td>Web / Server / Android / Desktop source + deploy scaffolding</td><td>2026-12-11</td></tr>
<tr><td>Product</td><td><a href="https://github.com/MOMAI-AI/momai-infra">momai-infra</a></td><td>Nginx sites, systemd units, cron, deploy scripts</td><td>2026-12-11</td></tr>
<tr><td>Vertical</td><td><a href="https://github.com/MOMAI-AI/bazimaster-ai">bazimaster-ai</a></td><td>BaziMaster — 道天同观 site + 命理引擎</td><td>2026-12-11</td></tr>
<tr><td>Vertical</td><td><a href="https://github.com/MOMAI-AI/xiaobao">xiaobao</a></td><td>保险经纪 AI 顾问</td><td>2026-08-24</td></tr>
<tr><td>Vertical</td><td><a href="https://github.com/MOMAI-AI/tao-union-web">tao-union-web</a></td><td>道天审命 · 前端</td><td>2026-08-24</td></tr>
<tr><td>Vertical</td><td><a href="https://github.com/MOMAI-AI/tao-union-engines">tao-union-engines</a></td><td>道天审命 · 命理引擎集</td><td>2026-08-24</td></tr>
<tr><td>Vertical</td><td><a href="https://github.com/MOMAI-AI/tao-union-skills">tao-union-skills</a></td><td>道天审命 · 技能集</td><td>2026-08-24</td></tr>
<tr><td>Vertical</td><td><a href="https://github.com/MOMAI-AI/tao-union-harness">tao-union-harness</a></td><td>道天审命 · 引擎测试台</td><td>2026-08-24</td></tr>
<tr><td>Vertical</td><td><a href="https://github.com/MOMAI-AI/investment-ai">investment-ai</a></td><td>投资 AI</td><td>2026-08-24</td></tr>
<tr><td>Vertical</td><td><a href="https://github.com/MOMAI-AI/emotional-momai-agent">emotional-momai-agent</a></td><td>情感陪伴（木木）</td><td>2026-10-21</td></tr>
<tr><td>Vertical</td><td><a href="https://github.com/MOMAI-AI/mumu-life-agent">mumu-life-agent</a></td><td>生活助理</td><td>2026-09-28</td></tr>
<tr><td>Vertical</td><td><a href="https://github.com/MOMAI-AI/momai-family-link">momai-family-link</a></td><td>AI 协同育儿关系引擎</td><td>2026-08-24</td></tr>
<tr><td>Docs</td><td><a href="https://github.com/MOMAI-AI/momai-docs">momai-docs</a></td><td>架构、白皮书、商业规划</td><td>2026-12-11</td></tr>
<tr><td>Org</td><td><a href="https://github.com/MOMAI-AI/.github">.github</a></td><td>组织主页与仓库治理模板</td><td>2026-08-24</td></tr>
</table>
<p><strong>v0.2.0</strong> · 2026-12-11 — <code>momai</code>、<code>momai-infra</code>、<code>bazimaster-ai</code>、<code>momai-memory-engine</code>、<code>momai-docs</code> 已同步至生产最新</p>
<p>© 2026 智云联 · Building Personal AI Infrastructure</p>
