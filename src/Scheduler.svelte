<script>
  import { onMount } from "svelte";

  import { Scheduler } from "@dhx/trial-scheduler";
  import "@dhx/trial-scheduler/codebase/dhtmlxscheduler.css";

  let { data } = $props();

  let scheduler;
  let schedulerReady = $state(false);
  let container;

  onMount(() => {
    const instance = Scheduler.getSchedulerInstance();

    scheduler = instance;
    instance.init(container, new Date(2027, 9, 6), "week");
    schedulerReady = true;

    instance.createDataProcessor((entity, action, eventData, id) => {
      instance.message(`${entity}-${action} -> id=${id}`);
      console.log(`${entity}-${action}`, eventData);
    });

    return () => instance.destructor();
  });

  $effect(() => {
    if (schedulerReady && scheduler && data) {
      scheduler.parse(data);
    }
  });
</script>

<div bind:this={container} style="width: 100%; height: 100vh;"></div>
