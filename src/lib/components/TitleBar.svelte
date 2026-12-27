<script lang="ts">
  import { onMount } from "svelte";
  import { inApp, type Status } from "../api";
  import { review } from "../raids.svelte";
  import { art } from "../art";
  import { ui, go, type Screen } from "../state.svelte";
  import Settings from "./Settings.svelte";

  let { status }: { status: Status | null } = $props();
  /** Set once a newer release is found on GitHub (checked from 1.0 on, when releases exist). */
  const updateAvailable = false;

  const NAV: [Screen, string][] = [["home", "Home"], ["raids", "Raids"], ["team", "Team"], ["collection", "Inventory"]];

  const navIndex = $derived(Math.max(0, NAV.findIndex(([s]) => s === (ui.screen === "think" ? "team" : ui.screen))));
  let settings = $state<Settings>();
  let open = $state(false);
  let maximized = $state(false);

  async function win() {
    const { getCurrentWindow } = await import("@tauri-apps/api/window");
    return getCurrentWindow();
  }
  onMount(() => {
    if (!inApp) return;
    let unlisten: (() => void) | undefined;
    (async () => {
      const w = await win();
      maximized = await w.isMaximized();
      unlisten = await w.onResized(async () => (maximized = await w.isMaximized()));
    })();
    return () => unlisten?.();
  });
</script>

<header class="bar" data-tauri-drag-region>
  <button class="home" onclick={() => go("home")}><img src={art("siero_square.jpg")} alt="" />SIERO</button>
  {#if review.info}<span class="rev" title="{review.info.label}&#10;{review.info.branch} at {review.info.commit}&#10;Data: {review.info.data}&#10;Artwork: {review.info.art}">Review</span>{/if}
  <nav class="nav">
    <span class="pill" style:transform="translateX({96 * navIndex}px)"></span>
    {#each NAV as [screen, label], i}
      <button class:on={i === navIndex} onclick={() => go(screen)}>{label}</button>
    {/each}
  </nav>
  <div class="right" data-tauri-drag-region>
    <button class="search" title="Find a raid or screen (Ctrl K)" onclick={() => (ui.searchOpen = true)}>⌕ <span>Search</span><kbd>Ctrl K</kbd></button>
    <button class="ib" class:active={open} title="Settings" aria-label="Settings" aria-haspopup="dialog" onclick={() => { open = true; settings?.show(); }}>⚙{#if updateAvailable}<i class="dot"></i>{/if}</button>
    {#if inApp}
      <div class="wc">
        <button onclick={async () => (await win()).minimize()} aria-label="Minimize">–</button>
        <button onclick={async () => (await win()).toggleMaximize()} aria-label={maximized ? "Restore" : "Maximize"}>{maximized ? "❐" : "▢"}</button>
        <button class="x" onclick={async () => (await win()).close()} aria-label="Close">✕</button>
      </div>
    {/if}
  </div>
</header>

<Settings bind:this={settings} {status} closed={() => (open = false)} />

<style>
  .bar { position: absolute; left: 0; right: 0; top: 0; height: 52px; display: flex; align-items: center; padding: 10px 0 0 14px; z-index: 20; }
  .home { display: flex; align-items: center; gap: 9px; font-weight: 850; letter-spacing: .26em; font-size: 12.5px; }
  .home img { width: 28px; height: 28px; border-radius: 50%; border: 2px solid #fff; }
  /* only in private review builds, which may carry candidate data */
  .rev { margin-left: 12px; padding: 3px 9px; border-radius: 999px; font-size: 10px; font-weight: 850; letter-spacing: .08em; text-transform: uppercase; color: #382919; cursor: help;
    background: linear-gradient(180deg, var(--gold-2), var(--gold)); }
  .nav { position: absolute; left: 50%; transform: translateX(-50%); display: flex; padding: 3px; border-radius: 999px; background: var(--card); border: 1px solid var(--edge-2);
    box-shadow: inset 0 1px 0 var(--hi), 0 4px 14px var(--shadow); }
  .nav button { position: relative; z-index: 1; width: 96px; padding: 7px 0; border-radius: 999px; font-weight: 700; color: var(--ink-2); transition: color .3s; }
  .nav button.on { color: var(--btn-ink); text-shadow: 0 1px 0 var(--btn-edge); }
  .pill { position: absolute; top: 3px; left: 3px; width: 96px; height: calc(100% - 6px); border-radius: 999px; background: var(--btn); box-shadow: inset 0 1px 0 #ffffff8c, 0 0 0 1px var(--btn-edge); transition: transform .5s var(--ease); }
  .right { margin-left: auto; height: 100%; display: flex; align-items: center; gap: 4px; }
  .ib { width: 32px; height: 32px; border-radius: 50%; display: grid; place-items: center; font-size: 14px; color: var(--ink-2); }
  .ib { position: relative; }
  .ib:hover, .ib.active { background: var(--card-2); color: var(--ink); }
  .dot { position: absolute; top: 5px; right: 5px; width: 8px; height: 8px; border-radius: 50%; background: #e5484d; box-shadow: 0 0 0 2px var(--overlay); }
  .search { height: 32px; display: flex; align-items: center; gap: 7px; padding: 0 8px 0 12px; margin-right: 4px; border-radius: 999px; font-size: 14px; color: var(--ink-2);
    background: var(--card); border: 1px solid var(--edge-2); box-shadow: inset 0 1px 0 var(--hi); transition: border-color .2s; }
  .search:hover { border-color: var(--gold); color: var(--ink); }
  .search span { font-size: 12px; font-weight: 650; }
  .search kbd { font: inherit; font-size: 10px; font-weight: 700; padding: 2px 6px; border-radius: 6px; background: var(--card-2); color: var(--ink-3); }
  .wc { display: flex; margin: 0 6px; }
  .wc button { width: 40px; height: 38px; position: relative; isolation: isolate; border-radius: 10px; display: grid; place-items: center; color: var(--ink-2); font-size: 13px; }
  .wc button::before { content: ""; position: absolute; inset: 4px 2px; z-index: -1; border-radius: 9px; transition: background .15s; }
  .wc button:hover { color: var(--ink); }
  .wc button:hover::before { background: color-mix(in srgb, var(--ink) 12%, transparent); }
  .wc button.x:hover { color: #fff; }
  .wc button.x:hover::before { background: #bd3024; }
</style>
