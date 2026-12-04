<script lang="ts">
  import { onMount } from "svelte";

  interface TrackInfo {
    nowplaying: boolean;
    track: {
      name: string;
      artist: string;
      album: string;
      url: string;
    };
  }

  const profileUrl = "https://listenbrainz.org/user/39choko";

  let track: Partial<TrackInfo> = {};
  let loading = true;
  let error: string | null = null;

  onMount(async () => {
    try {
      const res = await fetch(
        "https://api.39choko.dev/listenbrainz/39choko/now-playing",
      );
      if (!res.ok) throw new Error(`HTTP Error: ${res.status}`);
      track = await res.json();
    } catch (e) {
      error = (e as Error).message;
    } finally {
      loading = false;
    }
  });
</script>

<div class="listenbrainz-bar">
  {#if loading}
    Loading...
  {:else if error}
    {error}
  {:else if track.track}
    <span
      class="status-indicator"
      class:live={track.nowplaying}
      title={track.nowplaying ? "Now playing" : "Recently played"}
    ></span>
    <span class="label"
      >{track.nowplaying ? "listening to:" : "last played:"}</span
    >

    <a
      href={track.track.url || profileUrl}
      target="_blank"
      rel="noopener noreferrer"
      class="track-link"
    >
      <span class="track-title">{track.track.name}</span>
      <span class="sep"> - </span>
      <span class="track-artist">{track.track.artist}</span>
    </a>
  {/if}
</div>

<style>
  .listenbrainz-bar {
    width: 100%;
    box-sizing: border-box;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 0.65rem;
    padding: 0.5rem 1.25rem;
    padding-bottom: max(0.5rem, env(safe-area-inset-bottom));
    background: #1c1c28;
    border-top: 1px solid #1a1a1a;
    font-size: 0.78rem;
    color: #a8a29e;
  }

  @keyframes pulse {
    0%,
    100% {
      opacity: 1;
    }
    50% {
      opacity: 0.4;
    }
  }

  .label {
    font-size: 0.75rem;
    color: #8c889a;
    flex-shrink: 0;
  }

  .track-link {
    display: inline-flex;
    align-items: center;
    gap: 0.35rem;
    color: #dfd8c8;
    text-decoration: none;
    overflow: hidden;
    white-space: nowrap;
    text-overflow: ellipsis;
    transition: color 0.15s;
    max-width: 600px;
  }

  .track-link:hover {
    color: #ffffff;
    text-decoration: underline;
    text-underline-offset: 2px;
  }

  .track-title {
    font-weight: 600;
  }

  .sep {
    color: #555368;
  }

  .track-artist {
    color: #a8a29e;
  }

  @media (max-width: 520px) {
    .listenbrainz-bar {
      gap: 0.4rem;
      font-size: 0.72rem;
      padding: 0.45rem 0.75rem;
      padding-bottom: max(0.45rem, env(safe-area-inset-bottom));
    }

    .track-link {
      max-width: 200px;
    }
  }
</style>
