# Talking Heads fixes

The Talking Heads mod (TH) gives Fallout 2 characters animated, lifelike portraits. Some of them flicker, jump, freeze, show see-through spots, or carry a blue edge from the blue background they were cut out of. vock-fo2 fixes the heads it finds. Versions match [CHANGELOG.md](CHANGELOG.md). For the voices, see [THAT_FIXES.md](THAT_FIXES.md). Each version ends with GIFs: the original Talking Heads mod on the left, vock-fo2 on the right, at game speed unless marked slow motion.

## v1.16

### Heads that jumped or shook

- **Louise** (Redding) no longer shakes sideways while she talks or blinks.
- **Sheila** (The Den) no longer shakes sideways while she talks or fidgets.
- **Vice President Bird** (Enclave Oil Rig) no longer shakes while he talks or blinks, in any mood, or twitches when he fidgets.
- **Rebecca Dyer** (The Den) no longer shakes sideways while she talks, and her hair no longer flickers.
- **Painless Doc Johnson** (Redding) no longer shakes up and down while he talks, and the edge of his coat no longer flickers.
- **Badger** (San Francisco) no longer shakes slightly while he talks or blinks.
- **Merk** (NCR) no longer jumps sideways when he blinks in a good mood, or during his longer bad-mood fidget.

### Lighting

- **Louise** (Redding) no longer flickers darker while she talks or blinks, or turns dark and grainy when her mood changes. Her longer fidgets (smile, head down, hand to chin) are cleaned up the same way, and black specks on her fingertip are filled.

### See-through spots

- **Zeke** (Vault 15): spots on his forehead and in his beard are filled.

### New art

- **Sacred Head** (special encounter): his talking head, rendered from medicaledical's 3D model, is now seen from below.
- **Valerie** (Vault City) has no wrench in her talking head until you bring her the wrench and multi-tool; she holds it from the next talk on.

<details>
<summary>Before and after GIFs</summary>

**Rebecca Dyer**

![Rebecca Dyer](docs/talking-heads/rbcca.gif)

**Painless Doc Johnson**

![Painless Doc Johnson](docs/talking-heads/docj.gif)

**Vice President Bird**

![Vice President Bird](docs/talking-heads/bird.gif)

**Badger**

![Badger](docs/talking-heads/badge.gif)

**Sheila**

![Sheila](docs/talking-heads/shela.gif)

**Sacred Head, new**

![Sacred Head, new](docs/talking-heads/bhead.gif)

**Valerie, no wrench**

![Valerie, no wrench](docs/talking-heads/vcval_wrench.gif)

**Louise**

![Louise](docs/talking-heads/lou.gif)

**Zeke**

![Zeke](docs/talking-heads/zeke.gif)

</details>

## v1.15

### Lighting

- **Francis** (Broken Hills): his head now has the same lighting in every mood.
- **Jenny** (Klamath) no longer gets darker when she speaks.
- **Big Jesus Mordino** (New Reno) no longer gets darker when he speaks.

### See-through spots

- **AHS-9** (San Francisco): spots on his shirt, collar, face and neck are filled.
- **Jenny** (Klamath): spots on her top are filled.
- **Valerie** (Vault City): a spot on her collar is filled.
- **Badger** (San Francisco): spots in his teeth and on his shoulder pad are filled.
- **Frankie** (The Den): spots on his shoulder, chin and neck are filled.

### Heads that jumped or shook

- **Jenny** (Klamath) no longer jumps sideways when she starts or stops talking.
- **Valerie** (Vault City) no longer shifts sideways when she starts talking or while she talks.
- **Merk** (NCR) no longer shakes sideways while he talks.

### Wrong animation

- **Lao Chou** (San Francisco) no longer plays the wrong animation when his mood goes from bad to neutral.

### Blue aura

- **Tyler** (The Den): the blue ring around his outline is gone.

### Black aura

- **Frankie** (The Den): the black edge on his left shoulder and the white dots at his temple are gone.

<details>
<summary>Before and after GIFs</summary>

**Francis**

![Francis](docs/talking-heads/franc.gif)

**Jenny**

![Jenny](docs/talking-heads/jenny.gif)

**Big Jesus Mordino, lighting**

![Big Jesus Mordino, lighting](docs/talking-heads/bgjes.gif)

**Valerie**

![Valerie](docs/talking-heads/vcval.gif)

**Merk**

![Merk](docs/talking-heads/merk.gif)

**Lao Chou**

![Lao Chou](docs/talking-heads/lao.gif)

**Tyler**

![Tyler](docs/talking-heads/tyler.gif)

**AHS-9**

![AHS-9](docs/talking-heads/ahs9h.gif)

**Frankie**

![Frankie](docs/talking-heads/frank.gif)

</details>

## v1.14

### Frozen lip-sync

- **Ardin Buckner** (Klamath), **Big Jesus Mordino**, **John Bishop** and **Miss Kitty** (New Reno), **Merk** (NCR) and **Doctor Schreber** (Navarro) moved their lips on only a few frames. Goat_Boy redrew their lip-sync art with all 9 mouth shapes.
- **Gruthar** (Vault 13) froze in a bad mood, because Talking Heads has no bad-mood fidget for him. He now blinks.
- **Francis** (Broken Hills), **T-Ray** (New Reno), **Arthur Pendragon** (Special Encounter) and **Frank Horrigan** (Enclave Oil Rig): `heads.lst` pointed their fidgets at missing or unused art. Modders: the counts are now `franc,1,2,2`, `tray,1,1,1`, `arth,2,2,2` and `bosss,1,2,2`.

### See-through spots

- **Sajag** (Klamath): spots on his head are filled.
- **Big Jesus Mordino** (New Reno): spots on his fingers, hand and shirt in his neutral fidget are filled.

<details>
<summary>Before and after GIFs</summary>

**Sajag**

![Sajag](docs/talking-heads/sajag.gif)

**Big Jesus Mordino, see-through spots**

![Big Jesus Mordino, see-through spots](docs/talking-heads/bgjes_hand.gif)

**Gruthar, new blink**

![Gruthar, new blink](docs/talking-heads/gruth.gif)

</details>
