---
name: taking-pr-screenshots
description: Use when asked for screenshots of a change - for a pull request, a before/after comparison, or to show what pages look like now
---

# Taking PR screenshots

Take them with a throwaway browser spec, run in the `docker-compose.claude.yml` image like any other spec (see the running-specs-in-sandbox memory).

## 1. Write the throwaway spec

Put it in `tmp/` (git ignores it), e.g. `tmp/pr_screenshots_spec.rb`:

```ruby
# frozen_string_literal: true

describe "PR screenshots", :js, type: :system, travel: "2024-01-24T09:00:01+0100" do
  let(:dock) { create(:dock, drop_in: true) }
  let(:label) { ENV.fetch("SHOT_LABEL") }

  def shot(name)
    # Only the test environment opens the site menu and gives the empty flash area height
    page.first("button[aria-owns=site-navigation][aria-expanded=true]", minimum: 0)&.click
    page.execute_script("document.getElementById('toasts')?.remove()")
    sleep 0.5
    page.save_screenshot("/app/tmp/screenshots-pr/#{label}-#{name}.png")
  end

  it "desktop" do
    visit dock_path(dock, locale: "en")
    shot("marina-desktop")
  end

  it "small mobile" do
    page.current_window.resize_to(375, 667)
    visit dock_path(dock, locale: "en")
    shot("marina-mobile")
  end
end
```

- Shoot every page at desktop and small mobile. Small mobile is 375×667, Firefox's iPhone SE size. The default window is 1440×810.
- Create only the records the pages need. For steps that need JavaScript (e.g. the drop-in berth picker), copy them from an existing `:js` system spec.

## 2. Take the "after" shots

From the worktree root:

```bash
mkdir -p tmp/screenshots-pr
timeout 600 docker compose -f docker-compose.claude.yml run --rm -T -e TEST_ENV_NUMBER=_<tag> -e DISABLE_SPRING=1 -e SHOT_LABEL=after claude bash -c "bundle install; bundle exec rspec tmp/pr_screenshots_spec.rb"
```

## 3. Take the "before" shots

1. Check out the base branch in a temporary worktree:
   `git worktree add --detach .claude/worktrees/<topic>-base <base branch>`
2. Copy `config/master.key` and `tmp/pr_screenshots_spec.rb` into it, and `mkdir -p tmp/screenshots-pr` there.
3. Build its assets in the image: `npm ci && npm run build:css && npm run build`.
4. Run the same command from that worktree with `SHOT_LABEL=before`.

## 4. Check and hand over

1. Look at every image with Read. Retake any that show the wrong state.
2. Copy them all to `<main checkout>/tmp/pr-screenshots/<topic>/`, which the user can open on their machine.
3. Remove the base worktree (`git worktree remove --force <path>`), the throwaway spec and `tmp/screenshots-pr`.
4. Report a table of the before and after files. Mention that the data is test data, and anything the shots don't show (e.g. a footer below the fold).

## Never

- Commit the screenshot spec
- Leave the base worktree behind
- Hand over a screenshot you haven't looked at
