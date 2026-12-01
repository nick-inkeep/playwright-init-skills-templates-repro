# Playwright component-testing skill reproduction

Run in a fresh checkout with Node.js 20 or later.

```sh
npm install --ignore-scripts
npx playwright init-skills --loop agents
skill=.agents/skills/playwright-component-testing
test -f "$skill/references/gallery-spec.md" && echo "present references/gallery-spec.md"
for file in templates/react/Button.story.tsx templates/react/button.spec.ts \
            templates/vue/Button.story.ts templates/vue/button.spec.ts; do
  if test -f "$skill/$file"; then
    echo "present $file"
  else
    echo "missing $file"
  fi
done
```
