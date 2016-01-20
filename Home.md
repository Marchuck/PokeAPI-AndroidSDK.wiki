Welcome to the PokeAPI-AndroidSDK wiki!
a few methods described

#GET pokedex:

`new PokedexGET().getVersion(1, new PokeReceiver<Pokedex>() {
            @Override
            public void onReceived(Pokedex pokemon) {
                //got pokedex here
            }
        });`
        
#GET single pokemon:

new PokemonGET().singlePoke(1, new PokeReceiver<Pokemon>() {
            @Override
            public void onReceived(Pokemon pokemon) {
                //got Bulbasaur
            }
        });`

#GET many pokemons:
      
`List<Integer> iDs = new ArrayList<>();
for(int j=0;j<20;j++)  iDs.add(j);

`new PokemonGET().getMany(iDs, new PokesReceiver<Pokemon>() {
            @Override
            public void onReceived(List<Pokemon> pokemon) {
                //got pokemons here
            }
        });`
       
NOTE: All calls are executed asynchronus! if you want use fetched Pokes in your app, you may neeed to execute
some code in UI Thread such as set text for TextViews. To do so, use:
            public void onReceived(List<Pokemon> pokemon) {
                activity.runOnUiThread(...)
            }

