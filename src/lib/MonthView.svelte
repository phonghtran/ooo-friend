<script>
  import { MediaQuery } from "svelte/reactivity";
  import {
    monthGrid,
    fmt,
    parse,
    contains,
    addMonths,
    colorFor,
    formatRange,
    MONTHS,
    WEEKDAYS,
    todayStr,
  } from "./dates.js";

  let { events, onEdit, onAdd } = $props();

  const mobile = new MediaQuery("max-width: 639px");

  let cursor = $state(new Date());
  const today = todayStr();
  // Mobile only: the day whose trips are listed under the grid.
  let selected = $state(today);

  const cells = $derived(monthGrid(cursor));
  const monthIdx = $derived(cursor.getMonth());
  const selectedList = $derived(eventsOn(selected));

  function eventsOn(dayStr) {
    return events.filter((e) => contains(dayStr, e.start, e.end));
  }

  function go(n) {
    cursor = addMonths(cursor, n);
  }

  function goToday() {
    cursor = new Date();
    selected = today;
  }

  function onDay(dayStr, day) {
    if (!mobile.current) return onAdd(dayStr);
    selected = dayStr;
    if (day.getMonth() !== monthIdx) cursor = new Date(day);
  }

  // Swipe left/right on the grid to change months.
  let touchX = 0;
  let touchY = 0;
  function onTouchStart(ev) {
    touchX = ev.touches[0].clientX;
    touchY = ev.touches[0].clientY;
  }
  function onTouchEnd(ev) {
    const dx = ev.changedTouches[0].clientX - touchX;
    const dy = ev.changedTouches[0].clientY - touchY;
    if (Math.abs(dx) > 50 && Math.abs(dx) > Math.abs(dy) * 1.5) go(dx < 0 ? 1 : -1);
  }

  function selectedLabel(dayStr) {
    const d = parse(dayStr);
    const wd = ["Sunday", "Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday"][d.getDay()];
    return `${wd}, ${MONTHS[d.getMonth()].slice(0, 3)} ${d.getDate()}`;
  }
</script>

<div class="flex items-center justify-between px-1 pb-4">
  <h2 class="text-xl font-semibold text-slate-900">
    {MONTHS[cursor.getMonth()]}
    {cursor.getFullYear()}
  </h2>
  <div class="flex items-center gap-1">
    <button
      onclick={() => go(-1)}
      aria-label="Previous month"
      class="flex h-11 w-11 items-center justify-center rounded-lg text-lg text-slate-500 hover:bg-slate-100 sm:h-auto sm:w-auto sm:px-2.5 sm:py-1.5 sm:text-base"
      >‹</button
    >
    <button
      onclick={goToday}
      class="h-11 rounded-lg px-3 text-sm font-medium text-slate-600 hover:bg-slate-100 sm:h-auto sm:py-1.5"
      >Today</button
    >
    <button
      onclick={() => go(1)}
      aria-label="Next month"
      class="flex h-11 w-11 items-center justify-center rounded-lg text-lg text-slate-500 hover:bg-slate-100 sm:h-auto sm:w-auto sm:px-2.5 sm:py-1.5 sm:text-base"
      >›</button
    >
  </div>
</div>

<div class="grid grid-cols-7 border-b border-slate-200 pb-2">
  {#each WEEKDAYS as w}
    <div
      class="text-center text-xs font-semibold uppercase tracking-wide text-slate-400"
    >
      <span class="sm:hidden">{w.charAt(0)}</span><span class="hidden sm:inline">{w}</span>
    </div>
  {/each}
</div>

<!-- svelte-ignore a11y_no_static_element_interactions (swipe is a shortcut; ‹ › buttons remain) -->
<div
  class="grid grid-cols-7 grid-rows-6 gap-px overflow-hidden rounded-lg bg-slate-200"
  ontouchstart={onTouchStart}
  ontouchend={onTouchEnd}
>
  {#each cells as day}
    {@const dayStr = fmt(day)}
    {@const inMonth = day.getMonth() === monthIdx}
    {@const isToday = dayStr === today}
    {@const isSelected = mobile.current && dayStr === selected}
    {@const list = eventsOn(dayStr)}
    <button
      onclick={() => onDay(dayStr, day)}
      class="flex min-h-14 flex-col justify-start p-1 text-left transition-colors hover:bg-sky-50/60 sm:min-h-[92px] sm:p-1.5 {inMonth
        ? 'bg-white'
        : 'bg-slate-50'} {isSelected ? 'ring-2 ring-inset ring-sky-500' : ''}"
    >
      <div class="flex justify-center sm:justify-end">
        <span
          class="inline-flex h-6 w-6 items-center justify-center rounded-full text-xs font-medium {isToday
            ? 'bg-sky-600 text-white'
            : inMonth
              ? 'text-slate-600'
              : 'text-slate-300'}">{day.getDate()}</span
        >
      </div>

      <!-- Mobile: one dot per trip -->
      {#if list.length}
        <div class="mt-1 flex flex-wrap justify-center gap-0.5 sm:hidden">
          {#each list.slice(0, 4) as e (e.id)}
            <span class="h-1.5 w-1.5 rounded-full {colorFor(e.person).dot}"></span>
          {/each}
          {#if list.length > 4}
            <span class="text-[9px] leading-none text-slate-400">+</span>
          {/if}
        </div>
      {/if}

      <!-- Desktop: names -->
      <div class="mt-0.5 hidden space-y-0.5 sm:block">
        {#each list as e (e.id)}
          {@const c = colorFor(e.person)}
          <div
            role="button"
            tabindex="0"
            onclick={(ev) => {
              ev.stopPropagation();
              onEdit(e);
            }}
            onkeydown={(ev) => {
              if (ev.key === "Enter") {
                ev.stopPropagation();
                onEdit(e);
              }
            }}
            class="truncate rounded px-1.5 py-0.5 text-xs font-medium {c.soft} hover:brightness-95"
          >
            {e.person}
          </div>
        {/each}
      </div>
    </button>
  {/each}
</div>

<!-- Mobile: agenda for the selected day -->
<section class="mt-4 sm:hidden">
  <h3 class="px-1 text-sm font-semibold text-slate-500">
    {selected === today ? "Today" : selectedLabel(selected)}
  </h3>
  <div class="mt-2 space-y-1">
    {#each selectedList as e (e.id)}
      {@const c = colorFor(e.person)}
      <button
        onclick={() => onEdit(e)}
        class="flex min-h-12 w-full items-center gap-3 rounded-lg bg-white px-3 py-2 text-left shadow-sm ring-1 ring-slate-200 active:bg-slate-50"
      >
        <span class="h-2.5 w-2.5 shrink-0 rounded-full {c.dot}"></span>
        <span class="font-medium text-slate-800">{e.person}</span>
        <span class="ml-auto text-sm text-slate-400">{formatRange(e.start, e.end)}</span>
      </button>
    {:else}
      <p class="px-1 py-2 text-sm text-slate-400">Everyone's in town.</p>
    {/each}
    <button
      onclick={() => onAdd(selected)}
      class="flex min-h-12 w-full items-center justify-center gap-1.5 rounded-lg border border-dashed border-slate-300 text-sm font-medium text-slate-500 active:bg-slate-100"
    >
      + Add trip starting {selected === today ? "today" : selectedLabel(selected).split(", ")[1]}
    </button>
  </div>
</section>
