# Hypoxia Trainer

![The decompression run](shot-hypoxia.png)

**Live: https://cosmicnoob80.github.io/hypoxia-trainer/**

A one-page browser simulation of a rapid decompression at FL350, built to make one number
physical: the roughly 45 seconds of useful consciousness you get before the mask stops being
a decision.

Open `index.html`. No build, no dependencies, no network.

## What happens

You start in cruise with the cabin holding 8,000 ft. Eight seconds in, the cabin climbs to
aircraft altitude. From that moment the clock runs:

- The cabin altitude tape turns amber above 10,000 ft and red above 14,000.
- Time of useful consciousness is computed live from the published altitude table.
- The screen blurs, desaturates and tunnels in as your hypoxia load rises. That is not
  decoration, it is the lesson: your judgement goes before your consciousness does.
- A cognitive check fires at random intervals. Miss it and the tool tells you why.

Don the mask before you start the descent. Do it the other way round and the run ends
INCAPACITATED on a card that tells you what the window actually was.

## The numbers

Time of useful consciousness by cabin altitude, the standard published ranges:

| Cabin altitude | TUC |
|---|---|
| FL180 | 20-30 min |
| FL220 | 10 min |
| FL250 | 3-5 min |
| FL280 | 2.5-3 min |
| FL300 | 1.5-2 min |
| FL350 | 30-60 sec |
| FL400 | 15-20 sec |
| FL430 | 9-12 sec |

Source: FAA Pilot's Handbook of Aeronautical Knowledge, chapter 17, Aeromedical Factors;
FAA AC 61-107.

## Scope

Simulated time runs at 3x so a full emergency descent fits in a minute. The physiological
model is a midpoint interpolation of the published ranges, not a simulation of any specific
aircraft, oxygen system or crew.

This is a teaching aid. It has no regulatory standing and must not be used for flight
training, oxygen system sizing or aeromedical certification.

## License

MIT.
