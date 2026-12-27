<script lang="ts">
  import { openLink, bugReportUrl, REPO, KOFI, type Status } from "../api";
  import { review } from "../raids.svelte";
  import pkg from "../../../package.json";
  import { art } from "../art";
  import { ui, setLook, setPalette, setHoverPoses, type Look, type Palette } from "../state.svelte";

  let { status, closed }: { status: Status | null; closed: () => void } = $props();
  const APP_VERSION = pkg.version;

  /** Each look as a tiny preview: window, panel, button, accent. Glass ones sit over a colourful
   *  backdrop so they read as see-through. */
  const LOOKS: { look: Look; label: string; note: string; win: string; panel: string; line: string }[] = [
    { look: "glass", label: "Glass", note: "Bright, your desktop shows through", win: "linear-gradient(135deg,#8fb4ff,#f3a6c8 60%,#8de0d4)", panel: "#ffffffb8", line: "#1b274733" },
    { look: "glass-dark", label: "Dark glass", note: "Dark, your desktop shows through", win: "linear-gradient(135deg,#5b3d8f,#c0567e 60%,#2c7f8a)", panel: "#0d1830c4", line: "#ffffff33" },
    { look: "solid", label: "Solid", note: "Bright, nothing shows through", win: "#e9eef6", panel: "#fffdf8", line: "#1b274726" },
    { look: "solid-dark", label: "Solid dark", note: "Dark, nothing shows through", win: "#0e1526", panel: "#16233f", line: "#ffffff2e" },
  ];
  /** Accent palettes taken from the game's own screens. */
  const PALETTES: { id: Palette; label: string; note: string; btn: string }[] = [
    { id: "sky", label: "Sky", note: "Like the game's menus", btn: "linear-gradient(180deg,#6ccfff,#3aa2ee 48%,#2a7fd4)" },
    { id: "battle", label: "Battle", note: "Like the battle screen", btn: "linear-gradient(180deg,#ffb35c,#f2702e 48%,#d4471c)" },
  ];
  const PAGES = [["look", "Look"], ["effects", "Effects"], ["language", "Language"], ["about", "About"]] as const;
  let page = $state<(typeof PAGES)[number][0]>("look");
  let dialog = $state<HTMLDialogElement>();
  export function show() { dialog?.showModal(); }
  const fmt = (n: number) => n.toLocaleString("en-US");
</script>

{#snippet icon(name: string)}
  <i class="ic" aria-hidden="true"><svg viewBox="0 0 24 24">
    {#if name === "look"}<path d="M12 3a9 9 0 1 0 0 18c1.4 0 2-1 2-2s-.8-1.5-.8-2.5S14 15 15.5 15H18a3 3 0 0 0 3-3c0-5-4-9-9-9z" /><circle cx="7.5" cy="11" r="1.2" /><circle cx="10.5" cy="7.2" r="1.2" /><circle cx="15" cy="7.8" r="1.2" />
    {:else if name === "effects"}<path d="M12 3l1.8 5.2L19 10l-5.2 1.8L12 17l-1.8-5.2L5 10l5.2-1.8z" /><path d="M18.5 15.5l.7 1.8 1.8.7-1.8.7-.7 1.8-.7-1.8-1.8-.7 1.8-.7z" />
    {:else if name === "language"}<circle cx="12" cy="12" r="9" /><path d="M3 12h18M12 3c2.6 2.6 3.8 5.6 3.8 9s-1.2 6.4-3.8 9M12 3c-2.6 2.6-3.8 5.6-3.8 9s1.2 6.4 3.8 9" />
    {:else if name === "about"}<path d="M12 2.8 21.2 12 12 21.2 2.8 12z" /><path d="M12 10.5v5M12 7.6v.4" />
    {:else}<path d="M5 21V4M5 4h11l-2 4 2 4H5" />{/if}
  </svg></i>
{/snippet}

<dialog class="settings" bind:this={dialog} aria-labelledby="settings-title" closedby="any" style:zoom={ui.scale} onclose={closed}>
  <header><h2 id="settings-title">Settings</h2><button aria-label="Close settings" onclick={() => dialog?.close()}>×</button></header>
  <div class="cols">
    <nav aria-label="Settings">
      {#each PAGES as [id, label]}<button class:on={page === id} aria-current={page === id ? "page" : undefined} onclick={() => (page = id)}>{@render icon(id)}{label}</button>{/each}
      <button class="bug" onclick={() => openLink(bugReportUrl({ app: APP_VERSION, pack: status?.pack_version ?? null, screen: ui.screen }))}>{@render icon("bug")}<span>Report a bug<small>Opens GitHub</small></span></button>
    </nav>
    <div class="page">
      {#if page === "look"}
        <h3>Look</h3>
        <div class="two">
          {#each LOOKS as l}
            <button class="pick" class:on={ui.look === l.look} aria-pressed={ui.look === l.look} onclick={() => setLook(l.look)}>
              <span class="pv" style:background={l.win}><span class="pp" style:background={l.panel}><i class="pl" style:background={l.line}></i><i class="pl s" style:background={l.line}></i><i class="pb"></i><i class="pg"></i></span></span>
              <b>{l.label}</b><small>{l.note}</small></button>
          {/each}
        </div>
        <h3>Colours</h3>
        <div class="two">
          {#each PALETTES as p}
            <button class="pick flat" class:on={ui.palette === p.id} aria-pressed={ui.palette === p.id} onclick={() => setPalette(p.id)}>
              <span class="chip" style:background={p.btn}></span><b>{p.label}</b><small>{p.note}</small></button>
          {/each}
        </div>
      {:else if page === "effects"}
        <h3>Effects</h3>
        <label class="line"><span><b>Character poses on hover</b><small>Portraits on Home switch to the character's other pose when you point at them.</small></span>
          <input type="checkbox" checked={ui.hoverPoses} onchange={(e) => setHoverPoses(e.currentTarget.checked)} /><i class="tg"></i></label>
      {:else if page === "language"}
        <h3>Language</h3>
        <div class="line on"><span><b>English</b><small>Interface and data</small></span><i class="gem" aria-hidden="true"></i><em>In use</em></div>
        <div class="line off"><span><b lang="ja">日本語</b><small>Coming later</small></span></div>
      {:else}
        <div class="ah"><img src={art("siero_square.jpg")} alt="" /><div><b>SIERO</b><small>Version {APP_VERSION}</small></div></div>
        <p>A free, fan-made team builder for Granblue Fantasy. Not affiliated with or endorsed by Cygames. Game data adapted from gbf.wiki (CC BY-NC-SA 4.0); game art belongs to Cygames.</p>
        <h3>Game data</h3>
        {#if status?.pack_version}
          <dl>
            <div><dt>Version</dt><dd>{status.pack_version}</dd></div>
            <div><dt>Characters</dt><dd>{fmt(status.characters)}</dd></div>
            <div><dt>Weapons</dt><dd>{fmt(status.weapons)}</dd></div>
            <div><dt>Summons</dt><dd>{fmt(status.summons)}</dd></div>
          </dl>
          {#if review.info}<p class="state"><b>State</b> {review.info.data}</p>{/if}
        {:else}<p>No game data loaded (preview mode).</p>{/if}
        <div class="links">
          <button onclick={() => openLink(REPO)}>GitHub ↗</button>
          <button onclick={() => openLink(KOFI)}>Ko-fi ↗</button>
          <button onclick={() => openLink(`${REPO}#license-and-credits`)}>Credits ↗</button>
        </div>
      {/if}
    </div>
  </div>
</dialog>

<style>
  dialog { margin: auto; padding: 0; width: 700px; max-width: none; max-height: none; overflow: hidden; color: var(--ink); background: var(--overlay); border: 1px solid var(--gold); border-radius: 18px; box-shadow: 0 24px 70px #0007; }
  dialog[open] { animation: rise .28s var(--ease); }
  /* Light and without blur, so a new look shows behind the window at once. */
  dialog::backdrop { background: #06112b59; }
  @keyframes rise { from { opacity: 0; translate: 0 10px; } }
  @media (prefers-reduced-motion: reduce) { dialog[open] { animation: none; } }
  header { display: flex; align-items: center; justify-content: space-between; padding: 11px 14px 11px 22px; color: #ffedc8; background: linear-gradient(#2c4063, #12203c); border-bottom: 2px solid var(--gold); }
  h2 { font-size: 18px; }
  header button { width: 32px; height: 32px; border-radius: 50%; font-size: 22px; line-height: 1; } header button:hover { background: #ffffff20; }
  .cols { display: grid; grid-template-columns: 184px 1fr; height: 428px; }

  nav { display: flex; flex-direction: column; gap: 4px; padding: 14px 10px; background: color-mix(in srgb, var(--ink) 5%, transparent); border-right: 1px solid var(--edge-2); }
  nav button { position: relative; display: flex; align-items: center; gap: 11px; padding: 7px 10px; border-radius: 10px; text-align: left; font-size: 13px; font-weight: 750; color: var(--ink-2); transition: background .15s, color .15s; }
  nav button:hover { color: var(--ink); background: color-mix(in srgb, var(--ink) 6%, transparent); }
  nav button.on { color: var(--ink); background: linear-gradient(90deg, color-mix(in srgb, var(--gold) 26%, transparent), transparent); }
  nav button.on::before { content: ""; position: absolute; left: -4px; top: 50%; width: 8px; height: 8px; translate: 0 -50%; rotate: 45deg; background: var(--gold); box-shadow: 0 0 8px color-mix(in srgb, var(--gold) 70%, transparent); }
  nav small { display: block; font-size: 10.5px; font-weight: 650; color: var(--ink-3); }
  .bug { margin-top: auto; }
  .ic { width: 28px; height: 28px; flex: none; border-radius: 50%; display: grid; place-items: center; color: var(--accent-text);
    background: color-mix(in srgb, var(--gold) 14%, transparent); box-shadow: inset 0 0 0 1px color-mix(in srgb, var(--gold) 55%, transparent); }
  nav button.on .ic { color: #f8ecd0; background: linear-gradient(180deg, #2a3d68, #16223f); box-shadow: inset 0 0 0 1px var(--gold); }
  .ic svg { width: 16px; height: 16px; fill: none; stroke: currentColor; stroke-width: 1.7; stroke-linecap: round; stroke-linejoin: round; }

  .page { padding: 16px 22px 18px; overflow-y: auto; scrollbar-width: thin; scrollbar-color: var(--gold) transparent; }
  h3 { display: flex; align-items: center; gap: 9px; margin-bottom: 9px; font-size: 14px; font-weight: 850; }
  h3::after { content: ""; flex: 1; height: 1px; background: linear-gradient(90deg, var(--gold), transparent); opacity: .7; }
  .two + h3, p + h3 { margin-top: 15px; }
  .two { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
  .pick { position: relative; padding: 6px 6px 8px; border-radius: 13px; text-align: left; border: 1px solid var(--edge-2); background: color-mix(in srgb, var(--ink) 4%, transparent); transition: border-color .2s, box-shadow .2s; }
  .pick:hover { border-color: var(--gold); }
  .pick.on { border-color: var(--gold); box-shadow: 0 0 0 1px var(--gold), 0 4px 14px var(--shadow); }
  .pick.on::after { content: ""; position: absolute; right: 13px; bottom: 19px; width: 9px; height: 9px; rotate: 45deg; background: var(--gold); box-shadow: 0 0 8px color-mix(in srgb, var(--gold) 70%, transparent); }
  .pick b { display: block; padding: 0 6px; font-size: 12.5px; font-weight: 800; } .pick small { display: block; padding: 0 6px; font-size: 10.5px; font-weight: 600; color: var(--ink-2); }
  .flat { display: grid; grid-template-columns: auto 1fr; column-gap: 6px; padding: 8px 10px; } .flat .chip { grid-row: 1 / 3; align-self: center; width: 34px; height: 20px; border-radius: 999px; box-shadow: inset 0 1px 0 #fff8; } .flat.on::after { bottom: 16px; }
  .pv { position: relative; display: block; height: 72px; margin-bottom: 6px; border-radius: 9px; overflow: hidden; }
  .pp { position: absolute; inset: 11px 14px; border-radius: 7px; box-shadow: 0 2px 6px #0003; }
  .pl { position: absolute; left: 10px; top: 10px; width: 50%; height: 4px; border-radius: 2px; } .pl.s { top: 19px; width: 32%; }
  .pb { position: absolute; right: 9px; bottom: 8px; width: 34px; height: 11px; border-radius: 6px; background: var(--btn); }
  .pg { position: absolute; left: 10px; bottom: 9px; width: 6px; height: 6px; rotate: 45deg; background: var(--gold); }

  .line { position: relative; display: flex; align-items: center; gap: 12px; padding: 12px 14px; border-radius: 13px; border: 1px solid var(--edge-2); background: color-mix(in srgb, var(--ink) 4%, transparent); } .line + .line { margin-top: 8px; }
  .line span { flex: 1; } .line b { display: block; font-size: 13px; font-weight: 800; } .line small { font-size: 11.5px; font-weight: 600; color: var(--ink-2); }
  .line.on { border-color: var(--gold); } .line.off b { color: var(--ink-2); } .line em { font-style: normal; font-size: 11.5px; font-weight: 750; color: var(--accent-text); }
  .gem { width: 9px; height: 9px; rotate: 45deg; background: var(--gold); }
  label.line { cursor: pointer; } label.line:hover { border-color: var(--gold); }
  .line input { position: absolute; opacity: 0; pointer-events: none; }
  .tg { position: relative; width: 40px; height: 23px; flex: none; border-radius: 99px; background: color-mix(in srgb, var(--ink) 22%, transparent); transition: background .2s; }
  .tg::after { content: ""; position: absolute; top: 3px; left: 3px; width: 17px; height: 17px; border-radius: 50%; background: #fff; box-shadow: 0 1px 3px #0005; transition: transform .25s var(--ease); }
  input:checked + .tg { background: var(--btn); box-shadow: 0 0 0 1px var(--btn-edge); } input:checked + .tg::after { transform: translateX(17px); }
  input:focus-visible + .tg { outline: 2px solid var(--focus); outline-offset: 2px; }

  .ah { display: flex; align-items: center; gap: 13px; } .ah img { width: 48px; height: 48px; border-radius: 50%; border: 2px solid var(--gold-2); }
  .ah b { display: block; font-size: 18px; font-weight: 850; letter-spacing: .2em; } .ah small { font-size: 11.5px; font-weight: 650; color: var(--ink-2); }
  p { margin-top: 10px; font-size: 12.5px; line-height: 1.5; color: var(--ink-2); user-select: text; }
  dl { display: grid; grid-template-columns: repeat(4, 1fr); gap: 8px; } dl div { padding: 8px 10px; border-radius: 11px; border: 1px solid var(--edge-2); background: color-mix(in srgb, var(--ink) 4%, transparent); }
  dt { font-size: 10.5px; font-weight: 650; color: var(--ink-2); } dd { font-size: 13px; font-weight: 800; font-variant-numeric: tabular-nums; }
  .state b { color: var(--ink); }
  .links { display: flex; gap: 8px; margin-top: 14px; } .links button { padding: 7px 14px; border-radius: 999px; font-size: 12px; font-weight: 750; border: 1px solid var(--edge-2); background: color-mix(in srgb, var(--ink) 5%, transparent); } .links button:hover { border-color: var(--gold); }
</style>
