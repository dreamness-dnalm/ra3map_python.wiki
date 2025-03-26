# Players
```python
from ra3map import Ra3Map

m_2 = Ra3Map.load_map('m_2')

# get player names
for p in m.get_players():
    print(p.player_name)

```


# Teams
```python
from ra3map import Ra3Map

m_2 = Ra3Map.load_map('m_2')

# get teams' info
# contains: belong_to_player_name, team_name, team_full_name 
# e.g.:
# Player_1, teamPlayer_1, Player_1/teamPlayer_1
# Player_2, t1, Player_2/t1
for t in m.get_teams():
    print(t.belong_to_player_name, t.team_name,t.team_full_name)

# create a new team
t = m_2.add_team('t1', 'Player_2')
# alter a team
t.belong_to_player_name = 'Player_3'
t.team_name = 't3'

# delete a team
m_2.remove_team('t3', 'Player_3')

# save
m_2.save()
```

