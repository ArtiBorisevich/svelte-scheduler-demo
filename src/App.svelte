<script>
  import Scheduler from "./Scheduler.svelte";
  import { getData } from "./data.js";

  const data = getData();
</script>

<Scheduler {data} />
