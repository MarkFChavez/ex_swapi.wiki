## Usage Instructions

**ex_swapi** is an elixir wrapper of [The Star Wars API](http://swapi.co/).

### API

To get all resources.
```elixir
planets    = ExSwapi.Planets.all()
vehicles   = ExSwapi.Vehicles.all()
spaceships = ExSwapi.Spaceships.all()
people     = ExSwapi.People.all()
films      = ExSwapi.Films.all()
species    = ExSwapi.Species.all()
```