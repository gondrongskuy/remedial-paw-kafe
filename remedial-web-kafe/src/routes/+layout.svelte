<script lang="ts">
  import "../app.css";
  import type { Snippet } from "svelte";
  import { page } from "$app/state";
  import { sesi } from "#lib/auth.svelte.ts";

  let { children }: { children: Snippet } = $props();

  const aktif = (awal: string) =>
    awal === "/" ? page.url.pathname === "/" : page.url.pathname.startsWith(awal);
</script>

<header class="navbar">
  <div class="nav-inner">
    <a href="/" class="brand">
      <span class="dot"></span>
      Kafe Kampus
    </a>
    <nav class="nav-links">
      <a href="/" class:aktif={aktif("/")}>Beranda</a>
      <a href="/menu" class:aktif={aktif("/menu")}>Katalog Menu</a>
      <a href="/admin/menu" class:aktif={aktif("/admin")}>Admin</a>
      {#if !sesi.token}
        <a href="/login" class="nav-cta">Masuk</a>
      {/if}
    </nav>
  </div>
</header>

<main class="container">
  {@render children()}
</main>

<footer class="footer">
  <span>Kafe Kampus · Remedial PAW 2026</span>
</footer>
