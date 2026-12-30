<script lang="ts">
  import type { Schedule, Schedules, TeamArena, TokenState } from './types';
  import { API_HOST, LICHESS_HOST } from './config';
  import {
    alertErrorResponse,
    createShowSetTokenDialogFn,
    formatDate,
    formatDuration,
    formatEndDate,
    formatOrdinal,
    formatTime,
    formatUntil,
  } from './utils';
  import {
    SCHEDULE_NAMES,
    TOKEN_ISSUES,
    VARIANT_NAMES,
    WEEKDAY_NAMES,
  } from './consts';
  import { getContext } from 'svelte';
  import type { SimpleModalContext } from './simple-modal';

  export let token: string;
  export let gotoCreateSchedule: (team: string) => void;
  export let gotoEditSchedule: (schedule: Schedule) => void;
  export let gotoEditArena: (id: string, team: string) => void;
  let teams: Schedules = null;
  let createdArenas: { [team: string]: TeamArena[] } = {};
  let tokenStates: Map<string, TokenState> = new Map();
  let showCreatedLoadingBtn = false;
  let loadingCreated = new Set<string>();

  // {
  //   const arenas = localStorage.getItem('cachedCreatedArenas');
  //   if (arenas) createdArenas = JSON.parse(arenas);
  // }

  const createdIdsPromise = (async (): Promise<{
    [team: string]: string[];
  }> => {
    const resp = await fetch(API_HOST + '/createdUpcomingIds', {
      headers: { Authorization: `Bearer ${token}` },
    });
    if (resp.ok) {
      return await resp.json();
    } else return {};
  })();

  const loadCreatedForTeam = async (team: string) => {
    loadingCreated = new Set(loadingCreated.add(team));

    const createdIds = (await createdIdsPromise)[team];

    if (!createdIds) {
      createdArenas[team] = [];
      loadingCreated.delete(team);
      loadingCreated = new Set(loadingCreated);
      return;
    }
    // if (
    //   createdArenas[team] &&
    //   createdIds.every((id) =>
    //     createdArenas[team].some((arena) => arena.id === id)
    //   )
    // ) {
    //   createdArenas[team] = createdArenas[team].filter((arena) =>
    //     createdIds.includes(arena.id)
    //   );
    //   localStorage.setItem(
    //     'cachedCreatedArenas',
    //     JSON.stringify(createdArenas)
    //   );
    //   return;
    // }

    const resp = await fetch(LICHESS_HOST + `/api/team/${team}/arena`, {
      headers: { Accept: 'application/json' },
    });
    const text = await resp.text();
    const arenas = [];
    for (const line of text.split(/\r?\n/g)) {
      if (!line) continue;
      const arena = JSON.parse(line) as TeamArena;
      if (
        arena.secondsToStart &&
        arena.secondsToStart > 0 &&
        arena.system === 'arena' &&
        createdIds.includes(arena.id)
      ) {
        arenas.push(arena);
      }
    }
    createdArenas[team] = arenas;
    loadingCreated.delete(team);
    loadingCreated = new Set(loadingCreated);
    // localStorage.setItem('cachedCreatedArenas', JSON.stringify(createdArenas));
  };

  const fetchTokenState = async (): Promise<Map<string, TokenState>> => {
    const resp = await fetch(API_HOST + '/tokenState', {
      headers: { Authorization: `Bearer ${token}` },
    });
    const state = await resp.json();
    return new Map(Object.entries(state));
  };

  const load = async (reloadCreated: boolean) => {
    const resp = await fetch(API_HOST + '/schedules', {
      headers: { Authorization: `Bearer ${token}` },
    });
    if (resp.ok) {
      teams = await resp.json();
      if (reloadCreated) {
        try {
          tokenStates = await fetchTokenState();
        } catch (e) {
          console.error('Error while fetching tokenIssues');
          console.error(e);
        }

        if (teams!.length === 1) {
          await loadCreatedForTeam(teams![0]![0]);
        } else showCreatedLoadingBtn = true;
      }
    } else {
      await alertErrorResponse(resp);
    }
  };

  const handleDelete = async (id: number) => {
    if (!confirm('Are you sure?')) return;
    const resp = await fetch(API_HOST + '/delete/' + id, {
      method: 'POST',
      headers: { Authorization: `Bearer ${token}` },
    });
    if (resp.ok) load(false);
    else await alertErrorResponse(resp);
  };

  const handleCancel = async (team: string, id: string) => {
    if (!confirm('Are you sure?')) return;
    const resp = await fetch(API_HOST + `/cancel/${id}`, {
      method: 'POST',
      headers: { Authorization: `Bearer ${token}` },
    });
    if (resp.ok) await loadCreatedForTeam(team);
    else await alertErrorResponse(resp);
  };

  const formatSchedule = (day: number) => {
    if (day < 8) return SCHEDULE_NAMES[day];
    if (day < 10_000) {
      const unit = ['days', 'weeks', 'months'][Math.floor(day / 1000) - 1];
      const period = day % 1000;
      return `Every ${period} ${unit}`;
    }
    if (day < 20_000) {
      const n = Math.floor(day / 10) % 10;
      const weekday = day % 10;
      return `${n === 4 ? 'Last' : formatOrdinal(n + 1)} ${
        WEEKDAY_NAMES[weekday]
      } of month`;
    }
    return SCHEDULE_NAMES[day - 20_001 + 12];
  };

  const modal = getContext<SimpleModalContext>('simple-modal');
  const showSetTokenDialog = createShowSetTokenDialogFn(
    modal,
    token,
    async () => {
      tokenStates = await fetchTokenState();
    },
  );

  load(true);
</script>

{#if !teams}
  <div class="dashboard-shell">
    <div class="dashboard-card dashboard-card--loading">
      <h4>Loading dashboard...</h4>
    </div>
  </div>
{:else}
  <div class="dashboard-shell">
    {#each teams as [team, schedules], i}
      {@const tokenState = tokenStates.get(team)}

      <section class="team-panel">
        <h2>
          <a href="https://lichess.org/team/{team}" target="_blank">{team}</a>
        </h2>

        <div class="token-row" class:token-row--error={!!tokenState?.issue}>
          {#if tokenState && tokenState.issue}
            <span class="error">
              {TOKEN_ISSUES[tokenState.issue] ||
                `The message token for this team has an unknown issue: ${tokenState.issue}`}
            </span>
            <button type="button" on:click={() => showSetTokenDialog(team)}>
              Set a new token
            </button>
          {:else if tokenState && tokenState.user}
            <span>
              Team messages for this team are currently being sent from
              <a href={`${LICHESS_HOST}/@/${tokenState.user}`}
                >@{tokenState.user}</a
              >
            </span>
            <button type="button" on:click={() => showSetTokenDialog(team)}>
              Change
            </button>
          {:else}
            <span>
              No team message token is configured for this team yet.
            </span>
            <button type="button" on:click={() => showSetTokenDialog(team)}>
              Set a new token
            </button>
          {/if}
        </div>

        {#if loadingCreated.has(team) || createdArenas[team] || !showCreatedLoadingBtn}
          {@const arenas = createdArenas[team] ?? []}
          {@const loading = loadingCreated.has(team)}
          <div class="table-card">
            <div class="table-card__header">
              <h3>Created tournaments</h3>
              {#if loading}
                <span class="table-count">Loading...</span>
              {:else}
                <span class="table-count">{arenas.length} total</span>
              {/if}
            </div>
            <table class="overview-table overview-table--created">
              <thead>
                <tr>
                  <th>Name</th>
                  <th>Variant</th>
                  <th>Time</th>
                  <th>Duration</th>
                  <th>Starts</th>
                  <th>Status</th>
                  <th>Players</th>
                  <th>Actions</th>
                </tr>
              </thead>
              <tbody>
                {#each arenas as arena}
                  <tr>
                    <td>
                      <div class="name-cell">
                        <a
                          href="https://lichess.org/tournament/{arena.id}"
                          target="_blank"
                        >
                          {arena.fullName}
                        </a>
                        <small
                          >{arena.teamBattle ? 'Team battle' : 'Arena'}</small
                        >
                      </div>
                    </td>
                    <td>{arena.variant.name}</td>
                    <td>
                      <span class="time-chip">
                        {arena.clock.limit / 60}+{arena.clock.increment}
                      </span>
                    </td>
                    <td>{formatDuration(arena.minutes)}</td>
                    <td>{new Date(arena.startsAt).toUTCString()}</td>
                    <td>in {formatUntil(arena.secondsToStart)}</td>
                    <td>{arena.nbPlayers} players</td>
                    <td class="actions-cell">
                      <button
                        type="button"
                        class="icon-button"
                        on:click={() => gotoEditArena(arena.id, team)}
                      >
                        Edit
                      </button>
                      <button
                        type="button"
                        class="icon-button icon-button--danger"
                        on:click={() => handleCancel(team, arena.id)}
                      >
                        Cancel
                      </button>
                    </td>
                  </tr>
                {/each}
              </tbody>
            </table>
          </div>
        {:else if showCreatedLoadingBtn}
          <div class="dashboard-card dashboard-card--compact">
            <div class="empty-state">
              <div>
                <h3>Created tournaments</h3>
                <p>
                  Load the upcoming arenas already created for this team to edit
                  or cancel them.
                </p>
              </div>
              <button type="button" on:click={() => loadCreatedForTeam(team)}>
                Load created
              </button>
            </div>
          </div>
        {/if}

        <div class="table-card">
          <div class="table-card__header">
            <h3>Scheduled tournament series</h3>
            <span class="table-count">{schedules.length} total</span>
          </div>
          <table class="overview-table">
            <thead>
              <tr>
                <th>Name</th>
                <th>Variant</th>
                <th>Time</th>
                <th>Duration</th>
                <th>Schedule</th>
                <th>From</th>
                <th>To</th>
                <th>Actions</th>
              </tr>
            </thead>
            <tbody>
              {#each schedules as schedule}
                <tr>
                  <td>
                    <div class="name-cell">
                      <span>{schedule.name}</span>
                      <small
                        >{schedule.teamBattleTeams
                          ? 'Team battle'
                          : 'Arena'}</small
                      >
                    </div>
                  </td>
                  <td>{VARIANT_NAMES[schedule.variant]}</td>
                  <td>
                    <span class="time-chip"
                      >{schedule.clock}+{schedule.increment}</span
                    >
                  </td>
                  <td>{formatDuration(schedule.minutes)}</td>
                  <td>
                    {formatSchedule(schedule.scheduleDay)} at {formatTime(
                      schedule.scheduleTime,
                    )} UTC
                  </td>
                  <td>{formatDate(schedule.scheduleStart)}</td>
                  <td>{formatEndDate(schedule.scheduleEnd)}</td>
                  <td class="actions-cell">
                    <button
                      type="button"
                      class="icon-button"
                      on:click={() => gotoEditSchedule(schedule)}
                    >
                      Edit
                    </button>
                    <button
                      type="button"
                      class="icon-button icon-button--danger"
                      on:click={() => handleDelete(schedule.id)}
                    >
                      Delete
                    </button>
                  </td>
                </tr>
              {/each}
            </tbody>
          </table>
        </div>

        <button
          type="button"
          class="primary-action"
          on:click={() => gotoCreateSchedule(team)}
        >
          Schedule new tournament series
        </button>
      </section>

      {#if i != teams.length - 1}
        <div class="team-separator" />
      {/if}
    {/each}
  </div>
{/if}

<style lang="scss">
  .dashboard-shell {
    display: flex;
    flex-direction: column;
    gap: 1.6rem;
  }

  .team-panel {
    display: flex;
    flex-direction: column;
    gap: 1.4rem;
    padding-top: 0.5rem;
  }

  .team-panel h2 {
    margin: 0;
    font-size: 1.75rem;
    font-weight: 600;
    letter-spacing: -0.02em;
  }

  .team-panel h2 a {
    color: #4b83ff;
  }

  .token-row {
    display: flex;
    justify-content: flex-start;
    align-items: center;
    gap: 1rem;
    padding: 0.25rem 0 0.5rem;
    color: #9398aa;
    flex-wrap: wrap;
  }

  .token-row span {
    line-height: 1.6;
  }

  .table-card,
  .dashboard-card {
    border: 1px solid rgba(93, 107, 136, 0.16);
    border-radius: 1.5rem;
    overflow: hidden;
    background: rgba(30, 31, 35, 0.94);
    box-shadow:
      0 24px 80px rgba(0, 0, 0, 0.2),
      inset 0 1px 0 rgba(255, 255, 255, 0.03);
  }

  .dashboard-card--loading,
  .dashboard-card--compact {
    padding: 1.5rem 1.75rem;
  }

  .table-card__header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 1rem;
    padding: 1.5rem 1.75rem;
    background: rgba(255, 255, 255, 0.02);
  }

  .table-card__header h3,
  .empty-state h3 {
    margin: 0;
    font-size: 0.98rem;
    font-weight: 600;
    letter-spacing: -0.02em;
  }

  .table-count {
    padding: 0.35rem 0.8rem;
    border-radius: 999px;
    background: rgba(255, 255, 255, 0.06);
    color: #8e95a8;
    font-size: 0.86rem;
    font-weight: 600;
    letter-spacing: 0.04em;
    text-transform: uppercase;
  }

  .name-cell {
    display: flex;
    flex-direction: column;
    gap: 0.45rem;
  }

  .name-cell a,
  .name-cell span {
    color: #f4f4f5;
    font-size: 0.98rem;
    font-weight: 600;
    letter-spacing: -0.02em;
  }

  .name-cell small {
    color: #7f859b;
    font-size: 0.73rem;
    font-weight: 600;
    letter-spacing: 0.12em;
    text-transform: uppercase;
  }

  .time-chip {
    display: inline-flex;
    align-items: center;
    padding: 0.28rem 0.55rem;
    border-radius: 0.4rem;
    background: rgba(74, 86, 116, 0.36);
    color: #bcc4d9;
    font-size: 0.84rem;
    font-weight: 600;
  }

  .actions-cell {
    white-space: nowrap;
    display: flex;
    align-items: center;
    gap: 12px;
  }

  .empty-state {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 1rem;
  }

  .empty-state p {
    margin: 0.45rem 0 0;
    color: #8d93a7;
  }

  .team-separator {
    height: 1px;
    margin: 0.5rem 0 0.25rem;
    background: linear-gradient(
      90deg,
      transparent,
      rgba(255, 255, 255, 0.12),
      transparent
    );
  }

  @media (max-width: 960px) {
    .token-row,
    .empty-state {
      flex-direction: column;
      align-items: flex-start;
    }
  }
</style>
