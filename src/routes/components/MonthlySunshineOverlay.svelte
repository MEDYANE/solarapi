<!--
 Copyright 2023 Google LLC

 Licensed under the Apache License, Version 2.0 (the "License");
 you may not use this file except in compliance with the License.
 You may obtain a copy of the License at

      https://www.apache.org/licenses/LICENSE-2.0

 Unless required by applicable law or agreed to in writing, software
 distributed under the License is distributed on an "AS IS" BASIS,
 WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 See the License for the specific language governing permissions and
 limitations under the License.
 -->

<script lang="ts">
  /* global google */

  import { onDestroy, onMount } from 'svelte';

  import { getLayer, type Layer } from '../layer';
  import {
    getDataLayerUrls,
    type BuildingInsightsResponse,
    type RequestError,
  } from '../solar';
  import Expandable from './Expandable.svelte';
  import InputBool from './InputBool.svelte';
  import type { MdSlider } from '@material/web/slider/slider';

  export let expandedSection: string;

  export let googleMapsApiKey: string;
  export let buildingInsights: BuildingInsightsResponse;
  export let geometryLibrary: google.maps.GeometryLibrary;
  export let map: google.maps.Map;

  const icon = 'calendar_month';
  const title = 'Monthly sunshine';

  const monthNames = [
    'Jan',
    'Feb',
    'Mar',
    'Apr',
    'May',
    'Jun',
    'Jul',
    'Aug',
    'Sep',
    'Oct',
    'Nov',
    'Dec',
  ];

  let requestError: RequestError | undefined;
  let layer: Layer | undefined;
  let loading = true;

  /** Same behavior as the original Data Layers demo: default on; uses tick + reactive (see DataLayersSection.svelte). */
  let playAnimation = true;
  let tick = 0;
  let month = 0;
  let showRoofOnly = true;

  let overlays: google.maps.GroundOverlay[] = [];
  let intervalId: ReturnType<typeof setInterval>;

  /** Mirrors `playAnimation` so the interval always reads the latest value (plain object, no stale closure). */
  const playState = { on: true };
  $: playState.on = playAnimation;

  function syncMonthVisibility() {
    overlays.map((overlay, i) => overlay.setMap(i === month ? map : null));
  }

  function rebuildOverlays() {
    if (!layer || layer.id !== 'monthlyFlux') {
      return;
    }
    const bounds = layer.bounds;
    overlays.map((o) => o.setMap(null));
    overlays = layer
      .render(showRoofOnly, 0, 14)
      .map((canvas) => new google.maps.GroundOverlay(canvas.toDataURL(), bounds));
    syncMonthVisibility();
  }

  async function load() {
    loading = true;
    requestError = undefined;
    layer = undefined;
    overlays.map((o) => o.setMap(null));
    overlays = [];
    map.setMapTypeId('satellite');

    const center = buildingInsights.center;
    const ne = buildingInsights.boundingBox.ne;
    const sw = buildingInsights.boundingBox.sw;
    const diameter = geometryLibrary.spherical.computeDistanceBetween(
      new google.maps.LatLng(ne.latitude, ne.longitude),
      new google.maps.LatLng(sw.latitude, sw.longitude),
    );
    const radius = Math.ceil(diameter / 2);

    try {
      const dataLayersResponse = await getDataLayerUrls(center, radius, googleMapsApiKey);
      layer = await getLayer('monthlyFlux', dataLayersResponse, googleMapsApiKey);
    } catch (e) {
      requestError = e as RequestError;
      loading = false;
      return;
    }

    month = 0;
    tick = 0;
    loading = false;
  }

  function onSliderChange(event: Event) {
    const target = event.target as MdSlider;
    if (target.valueStart != month) {
      month = target.valueStart ?? 0;
    } else if (target.valueEnd != month) {
      month = target.valueEnd ?? 0;
    }
    tick = month;
  }

  /** Keep tick aligned with the current month when toggling animation (avoids a jump when resuming). */
  function onPlayAnimationChange(playing: boolean) {
    if (playing) {
      if (layer?.id === 'monthlyFlux') {
        tick = tick - (tick % 12) + month;
      }
    } else {
      tick = month;
    }
  }

  $: if (layer?.id === 'monthlyFlux') {
    showRoofOnly;
    rebuildOverlays();
  }

  $: if (layer?.id === 'monthlyFlux') {
    month;
    syncMonthVisibility();
  }

  // Only subscribe to `tick` while playing. Do not add `tick = month` in another `$:` (creates a
  // month↔tick cycle); sync `tick` in onPlayAnimationChange / onSliderChange instead.
  $: if (playAnimation && layer?.id === 'monthlyFlux') {
    month = tick % 12;
  }

  onMount(() => {
    void load();
    intervalId = setInterval(() => {
      if (!playState.on) {
        return;
      }
      tick++;
    }, 1000);
  });

  onDestroy(() => {
    clearInterval(intervalId);
    overlays.map((o) => o.setMap(null));
    overlays = [];
  });
</script>

<Expandable
  bind:section={expandedSection}
  {icon}
  {title}
  subtitle="Map overlay · Solar API data layer"
>
  <div class="flex flex-col space-y-3 px-2 pb-2">
    <p class="label-small outline-text leading-snug">
      Modeled sunlight on the roof by month. The colored overlay appears on the map; controls stay
      here in the sidebar.
    </p>

    {#if requestError}
      <p class="label-medium on-error-container-text">{requestError.error.message}</p>
      <md-filled-button role={undefined} on:click={() => load()}>
        Retry
        <md-icon slot="icon">refresh</md-icon>
      </md-filled-button>
    {:else if loading}
      <md-linear-progress four-color indeterminate />
    {:else}
      <InputBool
        bind:value={playAnimation}
        label="Play month animation"
        onChange={onPlayAnimationChange}
      />
      <InputBool bind:value={showRoofOnly} label="Roof only" />

      {#if layer?.id === 'monthlyFlux'}
        <div class="flex flex-col gap-1 pt-1">
          <span class="label-medium outline-text">Month</span>
          <div
            class="flex items-center gap-2 w-full surface on-surface-text px-3 py-2 rounded-lg shadow-sm"
          >
            <md-slider
              class="min-w-0 flex-1"
              range
              min={0}
              max={11}
              value-start={month}
              value-end={month}
              on:input={onSliderChange}
            />
            <span class="label-large shrink-0 w-10 text-center">{monthNames[month]}</span>
          </div>
        </div>
      {/if}
    {/if}
  </div>
</Expandable>
