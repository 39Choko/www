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

  interface ListenBrainzTrackMetadata {
    track_name: string;
    artist_name: string;
    release_name?: string;
    additional_info?: {
      origin_url?: string;
      recording_mbid?: string;
    };
    mbid_mapping?: {
      recording_mbid?: string;
    };
  }

  interface ListenBrainzListen {
    playing_now?: boolean;
    track_metadata: ListenBrainzTrackMetadata;
  }

  interface ListenBrainzResponse {
    payload?: {
      playing_now?: boolean;
      listens?: ListenBrainzListen[];
    };
  }

  const username = "39choko";
  const profileUrl = `https://listenbrainz.org/user/${username}`;
  const apiBase = `https://api.listenbrainz.org/1/user/${username}`;

  let track: Partial<TrackInfo> = {};
  let loading = true;
  let error: string | null = null;

  function toTrackInfo(listen: ListenBrainzListen, nowplaying: boolean): TrackInfo {
    const meta = listen.track_metadata;
    const mbid =
      meta.mbid_mapping?.recording_mbid ??
      meta.additional_info?.recording_mbid;
    const url =
      meta.additional_info?.origin_url ||
      (mbid ? `https://musicbrainz.org/recording/${mbid}` : profileUrl);

    return {
      nowplaying,
      track: {
        name: meta.track_name,
        artist: meta.artist_name,
        album: meta.release_name ?? "",
        url,
      },
    };
  }

  async function fetchListenBrainz(endpoint: string): Promise<ListenBrainzResponse> {
    const res = await fetch(`${apiBase}/${endpoint}`);
    if (!res.ok) throw new Error(`HTTP Error: ${res.status}`);
    return res.json();
  }

  onMount(async () => {
    try {
      const playingNowData = await fetchListenBrainz("playing-now");
      const playingListen = playingNowData.payload?.listens?.[0];

      if (playingNowData.payload?.playing_now && playingListen) {
        track = toTrackInfo(playingListen, true);
      } else {
        const recentData = await fetchListenBrainz("listens?count=1");
        const recentListen = recentData.payload?.listens?.[0];
        if (recentListen) {
          track = toTrackInfo(recentListen, false);
        }
      }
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
