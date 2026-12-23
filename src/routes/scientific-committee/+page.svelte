<script lang="ts">
  import Heading from '$components/Heading.svelte';
  import nickPhoto from '$images/team/nick_b.jpg';

  const members = [
    {
      name: 'Weiming Huang',
      role: 'Co-chair',
      affiliation: 'University of Leeds',
      bio: 'Weiming lectures in urban data science. He uses machine learning to study cities, combining sources such as OpenStreetMap, street-level imagery and records of how people move.',
      url: 'https://environment.leeds.ac.uk/geography/staff/13092/dr-weiming-huang',
      label: 'University profile',
      photo: 'https://environment.leeds.ac.uk/images/resized/100x100-0-0-1-80-Profile_photo_11.jpg'
    },
    {
      name: 'Levi Wolf',
      role: 'Co-chair',
      affiliation: 'University of Bristol',
      bio: 'Levi maintains GeoPandas and PySAL, two open source Python libraries for working with spatial data. His research ranges from studying how neighbourhoods change to modelling where different species live.',
      url: 'https://www.ljwolf.org/',
      label: 'Personal website',
      photo: 'https://www.ljwolf.org/images/main_hu_fa6f14ff387375b1.jpg'
    },
    {
      name: 'Evelyn Uuemaa',
      role: 'Co-chair',
      affiliation: 'University of Tartu',
      bio: 'Evelyn is a professor of geoinformatics. She studies how land use affects water quality and uses machine learning to model changes in landscapes.',
      url: 'https://landscape-geoinformatics.ut.ee/team/evelyn_uuemaa/',
      label: 'Landscape Geoinformatics profile',
      photo: 'https://landscape-geoinformatics.ut.ee/images/team/evelyn.png'
    },
    {
      name: 'Marco Minghini',
      role: 'Co-chair',
      affiliation: 'European Commission, Joint Research Centre',
      bio: 'Marco works on European policies that help public bodies share and use geospatial data across borders, including the INSPIRE Directive. He has been an OSGeo charter member since 2015.',
      url: 'https://2025.europe.foss4g.org/scientific-committee/marco-minghini/',
      label: 'FOSS4G Europe profile',
      photo: 'https://2025.europe.foss4g.org/images/team/marco-minghini.png'
    },
    {
      name: 'Marco Ciolli',
      role: 'Co-chair',
      affiliation: 'University of Trento',
      bio: 'Marco teaches applied ecology, GIS and spatial ecological modelling. He studies forest cover change and biodiversity conservation and has led workshops on open source geospatial tools around the world.',
      url: 'https://osgeo.github.io/foss4g-2024-belem/scientific-committee/marco-ciolli/',
      label: 'FOSS4G profile',
      photo: 'https://osgeo.github.io/foss4g-2024-belem/images/team/Marco_C.jpg'
    },
    {
      name: 'Nick Bearman',
      role: 'Advisory board',
      affiliation: '',
      bio: 'Nick helps researchers and non-profit organisations use GIS to answer questions with data they already have. He writes books and training materials on GIS and also serves on the Bristol local organising committee.',
      url: 'https://nickbearman.com/',
      label: 'Training and consultancy',
      photo: nickPhoto
    },
    {
      name: 'Barry Rowlingson',
      role: 'Advisory board',
      affiliation: '',
      bio: 'Barry develops spatial statistics software for applications such as mapping disease. He helped bring FOSS4G to the UK in 2013 and encourages researchers to publish the code behind their work.',
      url: 'https://barry.rowlingson.com/work.html',
      label: 'Research and software',
      photo: 'https://www.drumconsortium.org/sites/drum/files/styles/grid-6-mobile/public/content/person/photos/2019-02-01/Dr%20Barry%20Rowlingson%EF%B9%96itok%3Dgs9G5Te6%26timestamp%3D1549035369.jpg'
    }
  ];
</script>

<svelte:head>
  <title>Scientific Committee | FOSS4G 2027 Bristol</title>
</svelte:head>

<Heading><h1>Scientific Committee</h1></Heading>

<div class="sm:bg-primary/5 -mx-2 space-y-12 rounded-4xl p-4 sm:space-y-16 sm:p-12">
  {#each members as member}
    <article class="grid gap-y-4 sm:grid-cols-3 sm:gap-x-4">
      <div class="bg-primary/5 text-primary relative mx-auto h-48 w-48 max-w-full overflow-hidden rounded-4xl sm:mx-0 sm:h-64">
        <span class="absolute inset-0 grid place-items-center font-serif text-4xl" aria-hidden="true">
          {member.name.split(' ').map((part) => part[0]).join('')}
        </span>
        <img
          src={member.photo}
          alt=""
          loading="lazy"
          referrerpolicy="no-referrer"
          class="relative h-full w-full bg-white object-cover grayscale"
          onerror={(event) => (event.currentTarget.hidden = true)}
        />
      </div>
      <div class="sm:col-span-2">
        <h2 class="text-primary mb-4 font-serif text-2xl">{member.name}</h2>
        <p class="text-secondary mb-2 text-lg uppercase">{member.role}</p>
        {#if member.affiliation}
          <p class="mb-2 font-medium">{member.affiliation}</p>
        {/if}
        <p class="mb-2 text-sm">{member.bio}</p>
        <a class="text-primary text-sm underline underline-offset-4" href={member.url}>
          {member.label}<span class="sr-only"> for {member.name}</span>
        </a>
      </div>
    </article>
  {/each}
</div>
