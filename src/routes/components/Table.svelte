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
  export let rows: {
    name: string;
    value: string;
    units?: string;
    icon?: string;
  }[] = [];

  /** Large metrics on the left, label underneath — used in Solar Potential results. */
  export let prominentValues = false;

  /** Tighter type and spacing for two-column / narrow layouts. */
  export let compact = false;
</script>

{#if prominentValues}
  <div
    class="flex flex-col w-full text-left"
    class:gap-3={compact}
    class:gap-5={!compact}
  >
    {#each rows as row}
      <div class="flex gap-2 items-start" class:sm:gap-3={!compact}>
        <md-icon
          class="primary-text shrink-0 opacity-90"
          class:mt-0\.5={compact}
          class:mt-1={!compact}
          class:text-xl={compact}
          class:w-6={compact}
          class:w-8={!compact}
        >{row.icon ?? ''}</md-icon>
        <div class="min-w-0 flex-1">
          <div
            class="primary-text leading-tight"
            class:title-large={compact}
            class:headline-small={!compact}
          >
            <span class="font-medium tabular-nums break-words">{row.value.toString()}</span>
            {#if row.units}
              <span
                class="ml-1 opacity-90"
                class:title-medium={compact}
                class:title-large={!compact}
              >{row.units}</span>
            {/if}
          </div>
          <div
            class="outline-text mt-0.5"
            class:label-medium={compact}
            class:label-large={!compact}
          >{row.name}</div>
        </div>
      </div>
    {/each}
  </div>
{:else}
  <table class="table-auto w-full body-medium">
    {#each rows as row}
      <tr>
        <td class="primary-text py-2">
          <md-icon>{row.icon ?? ''}</md-icon>
        </td>
        <th class="pl-2 text-left">
          {row.name}
        </th>
        <td class="pl-2 text-right">
          <span>{row.value.toString()}</span>
          <span class="body-small">{row.units ?? ''}</span>
        </td>
      </tr>
    {/each}
  </table>
{/if}
