<script>
  import Inspect, { InspectOptionsProvider } from 'svelte-inspect-value';

  let name = $state('');
  let age = $state(42);
</script>

<!-- base component -->
<Inspect value={{ name, age }} />
<!-- base component variant that inspects any prop as individual values -->
<Inspect.Values {name} {age} />
<!-- fixed position panel -->
<Inspect.Panel values={{ name, age }} />
