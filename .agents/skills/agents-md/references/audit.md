# Audit

Use this to clean up a file or a repo. The output is a PR plus a short list for the file's owner. The owner finishes and approves the result. Don't merge your own output: files people finish improve results, and generated ones make them worse.

1. **Take an inventory.** List every agent file in scope:

   ```bash
   git ls-files | grep -E '(^|/)(AGENTS|CLAUDE|BUGBOT|GEMINI)\.md$|\.cursor/rules/|\.claude/rules/|\.agents/skills/|\.greptile/|copilot-instructions'
   find . -type l \( -name '*.md' -o -name '*.mdc' \) -not -path '*/node_modules/*'
   ```

2. **Check every fact.** Each path must exist (`git ls-files`). Each command must exist in the relevant `package.json` scripts. Each function or type a rule names must exist (grep for it). Fix or delete anything that fails. Don't guess.
3. **Split the file into rules,** one per line. Decide where each one goes using "Where a rule goes", and tag it.
4. **Find duplicates and contradictions** across every file from step 1. Keep one home for each rule. Don't resolve contradictions yourself; list them for the owner.
5. **Rewrite the file to the template** and check it against the size guidance.
6. **Add example files and a don't-copy list** for each kind of code the directory produces, but only where you can tell which file is right. A good example follows the current rules in the root and nearest AGENTS.md, has tests, and is the pattern recent changes copy (`git log --since=6.months --name-only -- <dir>`). The same goes for the don't-copy list. If you can't tell, leave the entry out rather than guess.
7. **Fix the wiring.** Remove `@` imports, committed `CLAUDE.md` files and symlinked agent files. Make sure the root index lists every nested AGENTS.md.
8. **Check every rule file.** Each `.cursor/rules/*.mdc` and `.claude/rules/*.md` file is a pointer or setup only that tool uses. Move any rule one holds, as SKILL.md says, and delete the file if a tool already enforces the rule.
9. **Keep what people wrote,** unless it's wrong, duplicated or already enforced by a tool. The only things you add are example files, decision trees ("if X, do Y"), "Read when" notes, and "How it works" facts moved from `docs/`, READMEs or other agent files. A moved fact still has to pass "Where a rule goes" #6, whatever its source. Code comments aren't docs: sort them with "Code comments" in SKILL.md, and list every comment you delete in the owner report. Don't write new facts from reading the code.
10. **Report to the owner.** List the contradictions to resolve, the rules you deleted and why, the code comments you deleted, the rules you moved and where to, and the rules that should become lint rules.
