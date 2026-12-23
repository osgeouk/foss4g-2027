<script lang="ts">
  import Heading from '$components/Heading.svelte';

  const coChairs = [
    { name: 'Weiming Huang', affiliation: 'University of Leeds' },
    { name: 'Levi Wolf', affiliation: 'University of Bristol' },
    { name: 'Evelyn Uuemaa', affiliation: 'University of Tartu' },
    { name: 'Marco Minghini', affiliation: 'European Commission, Joint Research Centre' },
    { name: 'Marco Ciolli', affiliation: 'University of Trento' }
  ];

  const advisoryBoard = ['Nick Bearman', 'Barry Rowlingson'];
</script>

<svelte:head>
  <title>Scientific Committee | FOSS4G 2027 Bristol</title>
</svelte:head>

<Heading><h1>Scientific Committee</h1></Heading>

<h2 class="text-primary mb-4 font-serif text-3xl">Co-chairs</h2>
<ul class="mb-10 grid gap-4 sm:grid-cols-2 lg:grid-cols-3">
  {#each coChairs as chair}
    <li class="bg-primary/5 rounded-4xl p-6">
      <div class="text-primary mb-2 font-serif text-2xl">{chair.name}</div>
      {chair.affiliation}
    </li>
  {/each}
</ul>

<h2 class="text-primary mb-4 font-serif text-3xl">Advisory board</h2>
<ul class="mb-10 grid gap-4 sm:grid-cols-2 lg:grid-cols-3">
  {#each advisoryBoard as member}
    <li class="bg-primary/5 text-primary rounded-4xl p-6 font-serif text-2xl">{member}</li>
  {/each}
</ul>
