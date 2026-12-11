# Bản đồ hệ thống
**Commit:** 6db4b4c

## CLI
**Mô tả:** CLI `ai-simple` không phụ thuộc gói ngoài: init, doctor, self-test, update, parallel và các lệnh con.
**Đường dẫn:** bin/, lib/
**Tệp chính:** bin/ai-simple.js, lib/parallel.js, lib/company.js, lib/feature.js
**Quy ước:** Node >= 18, không thêm dependency; số bản sắc chỉ đổi kèm identity-manifest guard trong bin/ai-simple.js và system-manifest.json
**Lệnh test:** npm run test:fast

## Skill
**Mô tả:** 5 skill (ai-simple-product-dev, ba-flow-logic, ui-design-logic, ui-ux-triage, security-logic) cùng script verify, evals và references.
**Đường dẫn:** skills/
**Tệp chính:** skills/*/SKILL.md, skills/ba-flow-logic/ba-verify.sh, skills/ui-design-logic/design-verify.sh, skills/ui-ux-triage/triage-verify.sh, skills/security-logic/security-verify.sh
**Quy ước:** luật mới mang nhãn [INV]/[DEF]/[STACK] và dòng "ép bởi <enforcer>"; đổi luật phải sync evals và references trỏ chéo; script *-verify.sh và *-lane.sh được self-test tự dò
**Lệnh test:** npm test

## Template
**Mô tả:** Những thứ `init` cài vào project tiêu thụ: hook, CLAUDE.md, agent, command, workflow, tài liệu mẫu.
**Đường dẫn:** templates/
**Tệp chính:** templates/pre-commit.hook.template, templates/CLAUDE.md.template, templates/fl.command.md.template, templates/pretooluse-git-guard.sh
**Quy ước:** sửa pre-commit.hook.template thì .githooks/pre-commit đồng bộ cùng commit; sửa *.command.md.template thì .claude/commands/*.md đồng bộ cùng commit
**Lệnh test:** node scripts/dogfood-gate.js

## Cổng kiểm và CI
**Mô tả:** Script gate của repo, hook commit đang dogfood và workflow CI.
**Đường dẫn:** scripts/, .githooks/, .github/
**Tệp chính:** scripts/dogfood-gate.js, scripts/ship-gate.js, scripts/rule-enforcer-gate.js, scripts/perf-budget.js, scripts/doc-health-report.sh, .githooks/pre-commit
**Quy ước:** script gate mới phải có --self-test và được thêm tay vào mảng jobs của cmdSelfTest; gate mới phải có fixture chống BLOCK oan; WARN không kéo FAIL=1
**Lệnh test:** npm run gates

## Phương pháp
**Mô tả:** 15 nguyên tắc của phương pháp, là nguồn lý lẽ.
**Đường dẫn:** methodology/
**Tệp chính:** methodology/README.md, methodology/08-automated-enforcement.md, methodology/15-build-discipline.md
**Quy ước:** Markdown tiếng Việt; số nguyên tắc khớp system-manifest.json
**Lệnh test:** npm test

## Tài liệu
**Mô tả:** ADR, walkthrough, baseline đo, hạt giống luật, soát nguồn ngoài và tài liệu mẫu.
**Đường dẫn:** docs/
**Tệp chính:** docs/adr/, docs/scoring.md, docs/hat-giong/README.md, docs/security/nguon-ngoai.md, docs/baseline/wave0-baseline.md
**Quy ước:** Markdown tiếng Việt; docs/app-map/ hiện chỉ là khung mẫu
**Lệnh test:** node scripts/dogfood-gate.js

## Bản cài dogfood
**Mô tả:** Bản agent, command và skill mà repo tự cài cho chính mình để dogfood.
**Đường dẫn:** .claude/, .agents/, .codex/
**Tệp chính:** .claude/commands/fl.md, .claude/commands/giao.md, .claude/agents/coder.md
**Quy ước:** đồng bộ từ templates/, không sửa lệch bản template; .claude/skills/ là junction theo máy, cấm commit
**Lệnh test:** node scripts/dogfood-gate.js

## Tệp gốc
**Mô tả:** Tệp hướng dẫn, khai gói và số bản sắc ở gốc repo.
**Đường dẫn:** AGENTS.md, CLAUDE.md, README.md, CHANGELOG.md, NOTICE.md, package.json, system-manifest.json
**Tệp chính:** AGENTS.md, package.json, system-manifest.json
**Quy ước:** system-manifest.json là nguồn duy nhất của số bản sắc (15 nguyên tắc, 6 lớp, 5 skill)
**Lệnh test:** npm test
