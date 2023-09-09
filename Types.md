### Anime-Styled

* Get hugging token : [APIKEY HERE](https://huggingface.co/settings/tokens)

```python
# <class RyuzakiLib.types.anime.AnimeStyled>

from RyuzakiLib.types import AnimeStyled

do_somenthing = AnimeStyled(apikey, input)
# logic code here
```
### Waifu Random
```python
# import here
# <class RyuzakiLib.types.waifu.SendWaifuRandom>

waifu_sender = SendWaifuRandom()
image_url = waifu_sender.send_waifu_pics()
# logic code here