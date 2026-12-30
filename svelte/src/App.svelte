<script lang="ts">
  import {
    OAuth2AuthCodePKCE,
    type AccessContext,
  } from '@bity/oauth2-auth-code-pkce';
  import Modal from 'svelte-simple-modal';
  import { API_HOST, LICHESS_HOST } from './config';
  import { API_VERSION } from './consts';
  import Router from './Router.svelte';

  const ONE_DAY = 24 * 60 * 60 * 1_000;
  const SCOPES = ['tournament:write', 'team:read'];

  const baseUrl = () => {
    const url = new URL(location.href);
    url.search = '';
    return url.href;
  };

  const oauth = new OAuth2AuthCodePKCE({
    authorizationUrl: `${LICHESS_HOST}/oauth`,
    tokenUrl: `${LICHESS_HOST}/api/token`,
    clientId: 'tournament-scheduler',
    scopes: SCOPES,
    redirectUrl: baseUrl(),
    onAccessTokenExpiry: (refreshAccessToken) => refreshAccessToken(),
    onInvalidGrant: (_retry) => {},
  });

  const loadAccessContext = (): AccessContext | null => {
    const ctxJson = localStorage.getItem('token');
    if (!ctxJson) {
      return null;
    }

    const ctx = JSON.parse(ctxJson) as AccessContext;

    if (!ctx.scopes?.includes('team:read')) {
      return null;
    }

    return ctx;
  };

  const loadUsername = async (): Promise<string> => {
    const name = localStorage.getItem('username');
    if (name) return name;

    const token = accessContext?.token?.value;
    if (!token) return '';

    const resp = await fetch(`${LICHESS_HOST}/api/account`, {
      headers: { Authorization: `Bearer ${token}`, Accept: 'application/json' },
    });

    if (resp.ok) {
      const json = await resp.json();
      const username = json['username'];
      if (username) {
        localStorage.setItem('username', username);
        return username;
      }
    } else {
      console.error(
        `Failed to fetch username: ${resp.status} ${resp.statusText}`,
      );
    }

    return '';
  };

  const handleLogin = async () => {
    error = null;
    await oauth.fetchAuthorizationCode();
  };

  const handleLogout = async () => {
    const token = accessContext?.token?.value;

    localStorage.clear();
    accessContext = null;
    error = null;

    if (token) {
      await fetch(`${LICHESS_HOST}/api/token`, {
        method: 'DELETE',
        headers: {
          Authorization: `Bearer ${token}`,
          Accept: 'application/json',
        },
      });
    }
  };

  const init = async () => {
    try {
      const resp = await fetch(API_HOST + '/version');
      const ver = parseInt(await resp.text(), 10);
      if (ver > API_VERSION) {
        error =
          'The frontend is out-of-date, probably due to caching. Please do a hard-reload using Ctrl+F5 or Cmd+F5 or Ctrl+Shift+R or Cmd+Shift+R';
      } else outdated = false;

      if (await oauth.isReturningFromAuthServer()) {
        accessContext = await oauth.getAccessToken();
        accessContext.scopes = SCOPES;
        localStorage.clear();
        localStorage.setItem('token', JSON.stringify(accessContext));
        history.pushState(null, '', baseUrl());
      }

      userName = await loadUsername();
    } catch (err) {
      error = '' + err;
    }
  };

  let error: string | null = null;
  let accessContext: AccessContext | null = loadAccessContext();
  let userName = '';
  let outdated = true;
  let router: Router;
  init();
</script>

<Modal>
  <div class="app-shell">
    <header class="topbar">
      <button
        type="button"
        class="brand"
        on:click={() => router?.gotoIndex()}
      >
        <span class="brand__icon" aria-hidden="true">
          <svg viewBox="0 0 24 24" role="presentation">
            <path
              d="M8 4h8v2h3v3c0 3.2-2.4 5.8-5.5 6.1A4.5 4.5 0 0 1 12 18.8V20h4v2H8v-2h4v-1.2a4.5 4.5 0 0 1-1.5-3.6C7.4 14.8 5 12.2 5 9V6h3V4Zm0 4H7v1c0 1.8 1.3 3.2 3 3.5V8H8Zm8 0h-2v4.5c1.7-.3 3-1.7 3-3.5V8h-1Z"
            />
          </svg>
        </span>
        <span class="brand__text">Lichess Tournament Scheduler</span>
      </button>

      {#if accessContext?.token && new Date(accessContext.token.expiry) > new Date(+new Date() + ONE_DAY)}
        <div class="account-panel">
          <div class="account-copy">
            <strong>{userName}</strong>
            <span>Lichess Variant Team Leader</span>
          </div>
          <button
            type="button"
            class="chrome-button account-action"
            on:click={handleLogout}
          >
            Logout
          </button>
        </div>
      {/if}
    </header>

    {#if !outdated}
      {#if accessContext?.token && new Date(accessContext.token.expiry) > new Date(+new Date() + ONE_DAY)}
        <Router bind:this={router} token={accessContext.token.value} />
      {:else}
        <div class="login-card">
          <h1>Lichess Tournament Scheduler</h1>
          <p>Sign in to manage tournament schedules for your teams.</p>
          <button type="button" class="chrome-button" on:click={handleLogin}>
            Login with Lichess
          </button>
        </div>
      {/if}
    {/if}

    {#if error}
      <div class="error error-card">{error}</div>
    {/if}
  </div>
</Modal>

<style lang="scss">
  :global {
    @import './global.scss';
  }

  .app-shell {
    max-width: 1360px;
    margin: 0 auto;
  }

  .topbar {
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
    gap: 1.5rem;
    margin-bottom: 2.4rem;
  }

  .brand {
    display: inline-flex;
    align-items: center;
    gap: 0.9rem;
    padding: 1rem 1.25rem;
    border: 1px solid rgba(93, 107, 136, 0.2);
    border-radius: 1rem;
    background: rgba(16, 22, 31, 0.9);
    box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.03);
    color: #3b82f6;
    text-decoration: none;
    cursor: pointer;
  }

  .brand:hover {
    text-decoration: none;
    border-color: rgba(86, 123, 255, 0.4);
  }

  .brand__icon {
    display: grid;
    place-items: center;
    width: 1.6rem;
    height: 1.6rem;
  }

  .brand__icon svg {
    width: 100%;
    height: 100%;
    fill: currentColor;
  }

  .brand__text {
    font-size: 1.2rem;
    font-weight: 600;
    letter-spacing: -0.01em;
  }

  .account-panel {
    display: inline-flex;
    align-items: center;
    gap: 1rem;
    margin-left: auto;
    padding: 0.85rem 1rem 0.85rem 1.25rem;
    border: 1px solid rgba(93, 107, 136, 0.18);
    border-radius: 1rem;
    background: rgba(20, 24, 31, 0.88);
  }

  .account-copy {
    display: flex;
    flex-direction: column;
    align-items: flex-end;
    gap: 0.15rem;
    text-align: right;
  }

  .account-copy strong {
    font-size: 1rem;
    color: #f4f4f5;
    font-weight: 600;
  }

  .account-copy span {
    font-size: 0.82rem;
    color: #8c92a8;
  }

  .account-action {
    min-width: 7.5rem;
  }

  .chrome-button {
    border: 1px solid rgba(100, 108, 128, 0.18);
    border-radius: 0.9rem;
    background: #24262b;
    color: #ece7e7;
    padding: 0.88rem 1.2rem;
    font-weight: 500;
    letter-spacing: -0.01em;
    transition:
      background-color 120ms ease,
      border-color 120ms ease,
      transform 120ms ease;
  }

  .chrome-button:hover {
    background: #2b2f36;
    border-color: rgba(100, 133, 255, 0.28);
    transform: translateY(-1px);
  }

  .login-card {
    max-width: 38rem;
    padding: 2.2rem;
    border: 1px solid rgba(93, 107, 136, 0.18);
    border-radius: 1.5rem;
    background: rgba(20, 24, 31, 0.88);
  }

  .login-card h1 {
    margin: 0 0 0.85rem;
    font-size: 2rem;
    font-weight: 600;
  }

  .login-card p {
    margin: 0 0 1.4rem;
    color: #9398aa;
  }

  .error-card {
    margin-top: 1.5rem;
  }
</style>
