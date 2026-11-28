Custom Classrooms uses .nats files to allow you to gift Natsuki a new classroom option! Here's everything you need to know about them.

There's also a [FAQ](FAQ), if you're into that kind of thing.

## Naming your art files

Pick a name for the room. In this example, we're using, idk, Rainy Library.

### Required artwork

- `Rainy Library classroom-day.png`
- `Rainy Library classroom-night.png`

### Optional artwork

- `Rainy Library chair_normal.png`
- `Rainy Library table_ruined.png`
- `Rainy Library table_broken.png`
- `Rainy Library table_distressed.png`
- `Rainy Library table_normal.png`
- `Rainy Library table_affectionate.png`
- `Rainy Library table_enamored.png`
- `Rainy Library table_love.png`

### Naming restrictions

Keep the room name to 80 characters or fewer. The name `classroom` is reserved for Default. Don't use swearing or profanity (this will piss her off and *cost you affinity*), don't begin or end a name with a space or period, or use any of these characters in the name:

```
/ \ : { } [ ] % "
```

## Making the .nats file

1. Compress the PNG files into a ZIP archive. The folder organisation doesn't matter. You're welcome.

2. Using the "Rainy Library" example, we'll rename the resulting archive exactly as follows: `Rainy Library classroom.nats`

3. Close JN before moving your new `classroom.nats` file into its `characters/` folder.

4. Open JN and let Natsuki discover the gift. The file will disappear once she's found and installed it.

The space before `classroom` and the lowercase `classroom.nats` ending matter. Make sure the filename isn't actually `Rainy Library classroom.nats.zip`.

### Limitations

| Thing | Thing's Limit |
| --- | --- |
| Classroom options | 100 (99 custom, plus the Default) |
| `classroom.nats` | 20 MiB |
| Total pixels per PNG | 2,073,600 (1920 × 1080 equivalent) |

Since JN is in 720p, stick to that wherever practical. I allowed 1080p just to future-proof this shit.

## Manually adding classrooms instead (AKA "Screw .nats files")

First off... *Rude.* Lol.

After the first successful classroom gift, you can install additional rooms or furniture directly. Close JN, then place the correctly named PNGs under `custom_classrooms/` in your JN installation. They can sit directly in that folder or inside ordinary subfolders.

For example:

```
Just Natsuki/
  custom_classrooms/
    classroom/
      Rainy Library classroom-day.png
      Rainy Library classroom-night.png
    chair/
      Rainy Library chair_normal.png
    table/
      Rainy Library table_normal.png
```

You can create `custom_classrooms/` yourself all you want, but Natsuki still needs to be given a classroom gift before the Extras option will unlock.

To update a room, close JN and replace the PNGs manually. A complete classroom can't be overwritten by gifting another version of it. 

See the [FAQ](FAQ) for details on repairing missing artwork.

Only distribute artwork you're allowed to redistribute, and follow the artist's credit and licence requirements.
