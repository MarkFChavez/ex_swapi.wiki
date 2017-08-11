## Usage Instructions

**ex_swapi** is an elixir wrapper of [The Star Wars API](http://swapi.co/).

### API

To get all resources.
```elixir
planets    = Swapi.Planets.all()
vehicles   = Swapi.Vehicles.all()
spaceships = Swapi.Spaceships.all()
people     = Swapi.People.all()
films      = Swapi.Films.all()
species    = Swapi.Species.all()
```