# To Each Their Own Perfect Keyboard Layout

There are several stories about how [`QWERTY`](https://layouts.wiki/layouts/legacy/qwerty/) ended up the way it did. According to one of them, the letters were arranged so the typebars on a typewriter would be less likely to get tangled up when you typed fast.
Whatever constraints shaped `QWERTY` back then, we're not stuck with them now.

People have been trying to get away from `QWERTY` for a long time, coming up with new and improved layouts:

*   [`Dvorak`](https://layouts.wiki/layouts/legacy/dvorak/)
*   [`Colemak`](https://layouts.wiki/layouts/2000s/colemak/)
*   [`Workman`](https://layouts.wiki/layouts/2010s/workman/)

And each of them has a claim to being *the* perfect layout that should replace `QWERTY`.
The trouble is, it's impossible in principle to come up with a layout that's perfect for everybody,
because everybody has their own ideas about what's comfortable and what isn't.

Some people might like switching hands all the time. [`CT-GAP`](https://layouts.wiki/layouts/2022/ctgap/) would suit them just fine:

```text
qplcj xfou_
rntsg yheia
zbmwv kd___
```

Here and throughout the rest of the post, `_` means there's no letter on that key.

Others prefer more inward rolls: typing with different fingers of the same hand, from the pinky toward the index finger. They should use [`XPeRT`](https://layouts.wiki/layouts/2000s/xpert/):

```text
xprty kuioj
qsdfn hael_
zwcvb gm___
```

Which raises the question: why bother coming up with yet another perfect layout and naming it after myself?
A layout that's good for everybody can't be perfect for anybody.

What if, instead, we let people make the one layout that's perfect for them?
Ever heard of the IKEA effect? People value things more if they had a hand in making them.
You'll like what you picked out yourself, not what somebody else picked out for you.\
That's what this project is about. You tell it which metrics matter to you and what you like, and it helps you put together a layout that comes as close as possible to what you asked for.

I'll tell you what I ended up with. But you don't need the whole story just to give it a spin.
You can use my settings and the data I've already collected and follow the [quick start instructions](https://github.com/sgaliamov/ikeya/blob/post/readme.md#quick-start) to run a search.\
My ratings are based on what feels comfortable to me, on my keyboard. To make the search your own, start with [metrics](#metrics) and [placement constraints](#placement-constraints).

## How it all started

I [looked into this](https://medium.com/@sgaliamov/evaluating-keyboard-layouts-for-ergodox-ez-cf70042c4865) a couple of years ago.

Mostly because my pinkies were bothering me.
If I typed long enough, even the pads of my pinkies would start to hurt.
The pinky is the weakest finger. Making it work as hard as the index or middle finger makes no sense to me.
And, well, I wanted to type faster, too.

Back then I came to the conclusion that there was no such thing as a perfect layout.
That the best you could do in practice was get yourself an ergonomic keyboard and pick any mainstream layout other than `QWERTY` and `Dvorak` (say, [`Colemak`](https://layouts.wiki/layouts/2000s/colemak/) or [`Workman`](https://layouts.wiki/layouts/2010s/workman/)).
Switching layouts for speed alone might not even be worth it: one of the [fastest typists](https://monkeytype.com/profile/rocket) uses `QWERTY` after all.

But that wasn't the main reason I dropped the whole thing.\
Whenever I switched languages, it wasn't just my usual shortcuts (`Ctrl+C`, `Ctrl+V`, for instance) that moved. Every letter on the keyboard moved with them.
The layout for the other language wouldn't just be suboptimal. It'd be completely random.

I was using an `ErgoDox` at the time. Arguably one of the best keyboards on the market.
I could get around this with separate layers - one for my custom layout and one for `QWERTY`.

In practice, though, that was a lot of keys to press. First switch layers, then switch languages in the operating system.
Wasn't the whole point of all this to make the keyboard ergonomic and easy to use?
It was such a pain I ditched everything but `QWERTY`.

But it kept nagging at me, and every so often I'd find myself thinking about it again.\
Eventually I did take the plunge and build my own keyboard.
Not just a layout. A full-blown DIY keyboard.

I had my gripes with the `ErgoDox`, too. It was bulky and it had no function row.
I'm a programmer. I need that row. Sure, I can use Vim commands, but that's not always convenient.

Armed with FreeCAD, a 3D printer, YouTube, QMK, a soldering iron and patience, I set about designing it.

<p align="center">
  <img src="https://raw.githubusercontent.com/sgaliamov/ikeya/post/docs/attachments/free-cad.png" alt="FreeCAD" width="50%">
</p>

And here's what I ended up with:

<p align="center">
  <img src="https://raw.githubusercontent.com/sgaliamov/ikeya/post/docs/attachments/keyboard.jpg" alt="keyboard" width="50%">
</p>

Yes, it's not perfect. Yes, there's room for improvement. Yes, it's ugly as hell.
But it did get me past the things that had stopped me in the first place.
More on that later, in the section on [QMK tricks](#bonus-languages-symbols-and-qmk).

So, with a semi-perfect keyboard on my hands, I decided that a perfect keyboard needed a perfect layout.

## The basic ideas

### Bigrams

To compare layouts, we need a number for each one.

A single metric like the cost of pressing an individual key won't do. Two keys can be perfectly comfortable to press on their own and awkward to press one after the other. Where they are relative to each other matters. Try typing `BE` and then `RE`. You have to hit `E` in both cases, but it's a bit harder the first time around.

So I score pairs of consecutive letters (bigrams). If the same hand presses both keys, I take into account how easy it is to get from the first key to the second. If the hands alternate, I score the second key as if it were the only one you had to press.\
To type `THE`, you press `T`, go from `T` to `H`, then from `H` to `E`. I count the first keystroke separately and score the other two using the bigrams `TH` and `HE`.\
Add that up for every word and I have a score for the whole corpus (the collection of texts I use to compare layouts). If `TH` occurs a thousand times, the cost of that transition goes into the sum a thousand times.

I also count trigrams (sequences of three letters), but I only use them for a small, separate SFS penalty: the finger that hit the first key might not make it to the third in time, especially if it has to change rows.

For the details, see the [scoring model](https://github.com/sgaliamov/ikeya/blob/post/docs/evaluation/scoring.md) and [penalties for missing the metric targets](https://github.com/sgaliamov/ikeya/blob/post/docs/evaluation/penalty.md).

### The genetic algorithm

Scoring by bigrams has another big advantage. We don't have to type the entire corpus all over again on every layout. We only have to count two things, and only once: how often each combination occurs and how often each letter starts a word. From then on we just multiply those counts by the cost of the corresponding transitions and keystrokes. Instead of gigabytes of text, we're working with a little frequency table.

That lets us generate and compare thousands of layouts in a reasonable amount of time. There are still far too many to try them all. We could search at random, generating each layout from scratch, but I wanted to do more than just try one layout after another. I wanted to improve on what I'd already found.

I went with a genetic algorithm. I already had a working, tested [implementation](https://github.com/sgaliamov/darwin), so it made sense to use it here, too: generate a bunch of layouts, score them, pick the best ones, mutate them, repeat.

For that we need corpus statistics, ratings for how comfortable the keys and transitions are, metrics and constraints. Let's see how to put all that together and run a search.

## From text to layout

Here's the whole process:

1.  Gather statistics
    *   [The corpus: `merge`](#the-corpus-merge)
    *   [Statistics: `stats`](#statistics-stats)
2.  Rank by effort
    *   [Ergonomics: `rank`](#ergonomics-rank)
3.  Define metrics and constraints
    *   [Metrics](#metrics)
    *   [Placement constraints](#placement-constraints)
4.  Use the genetic algorithm to find a layout
    *   [Finding a layout: `optimize`](#finding-a-layout-optimize)
5.  Analyze the results and improve the layout
    *   [Evaluation, analysis and tuning: `evaluate`](#evaluation-analysis-and-tuning-evaluate)

Now let's go through it step by step.

## The corpus: `merge`

The butterfly effect usually gets boiled down to this: a small cause can have big consequences.\
But meteorologist Edward Lorenz was interested in a different question: how far ahead can we predict the weather?\
In 1961 he repeated a calculation using rounded figures. At first the forecasts were almost identical. Then they diverged.\
The point isn't how hard a butterfly can flap its wings. It's that given enough time, even a tiny rounding error can make a forecast unreliable.

Looking for a keyboard layout isn't quite the same as modeling the weather, but the input matters here, too.\
I noticed that even a small change to the corpus affected the layout. The algorithm adapts to how often letter combinations occur in the particular texts we feed it.

To smooth out the quirks of individual texts and avoid skewing the results too much toward any one genre, I collected about 20 gigabytes (I could've collected more, but you've got to draw the line somewhere): Wikipedia and texts used, among other things, for [machine learning](https://www.statmt.org/wmt15/index.html).

Once you've put all the source files in `./data/samples`, you can run:

```sh
ikeya -m merge --merge.shuffle true --merge.input ./data/samples --merge.output ./data/samples/merged.txt
```

This merges the files into one and strips out everything but the words, leaving us with less data to process.

It also shuffles the words so you can no longer read the text as sentences. That makes no difference to the statistics. What matters to us is the order of the letters within words, not the order of the words themselves.

I leave out all punctuation and other symbols on purpose.

First, different keyboards have different ideas about where the extra symbols should go. And there's no reason to stick to the arrangement `QWERTY` gives us. Put all the punctuation on the right and you've got an uneven workload right off the bat. Besides, you can decide for yourself where you like those symbols.

Second, the only [bigrams](https://en.wikipedia.org/wiki/Bigram) we score are pairs of letters. As far as the model is concerned, any other character is a pause in the text. It doesn't form a pair with either letter next to it, and the letters on either side of it don't form a pair with each other. Typing a symbol often involves holding down `Shift` or reaching for the number row. That's no longer a transition from one letter to another.

## Statistics: `stats`

Running all 20 GB of text through every layout every time we want to score it would be spectacularly inefficient.
And there's no need to. We only have to gather the statistics once:

```sh
ikeya -m stats --stats.input ./data/samples/merged.txt --stats.output ./data/stats
```

You don't have to put together a corpus of your own to try this. Just use one of the two [synthetic samples](https://github.com/sgaliamov/ikeya/tree/post/data/synthesised) in place of the merged file.

The files we get back contain everything we need: frequencies of letters, bigrams, trigrams and the first letters of words. See the [description of the output files](https://github.com/sgaliamov/ikeya/blob/post/docs/modes/stats.md#output) for details.

Why not gather the statistics right in `merge`? I wanted to keep the steps separate so I could run just the one I needed.
That way I can gather statistics for each corpus separately.

For example, here are the letter frequencies and the 30 most common pairs of letters in the corpus I put together:

| Letter | Share of letters | Pair | Share of bigrams |
| ------ | ---------------- | ---- | ---------------- |
| e      | 11.87%           | er   | 3.72%            |
| t      | 8.76%            | ht   | 3.24%            |
| a      | 8.64%            | in   | 2.90%            |
| i      | 7.61%            | eh   | 2.75%            |
| o      | 7.50%            | an   | 2.52%            |
| n      | 7.43%            | it   | 2.29%            |
| s      | 6.57%            | no   | 2.18%            |
| r      | 6.48%            | or   | 2.05%            |
| h      | 4.64%            | es   | 2.04%            |
| l      | 4.23%            | en   | 2.04%            |
| d      | 3.80%            | at   | 1.94%            |
| c      | 3.31%            | de   | 1.93%            |
| u      | 2.76%            | ar   | 1.93%            |
| m      | 2.60%            | al   | 1.73%            |
| f      | 2.17%            | is   | 1.64%            |
| p      | 2.13%            | et   | 1.61%            |
| g      | 2.04%            | st   | 1.47%            |
| y      | 1.69%            | fo   | 1.43%            |
| w      | 1.68%            | ot   | 1.42%            |
| b      | 1.61%            | el   | 1.38%            |
| v      | 1.07%            | dn   | 1.30%            |
| k      | 0.74%            | as   | 1.19%            |
| j      | 0.23%            | il   | 1.19%            |
| x      | 0.19%            | em   | 1.14%            |
| z      | 0.13%            | ir   | 1.13%            |
| q      | 0.10%            | gn   | 1.09%            |
| \-     | \-               | ce   | 1.04%            |
| \-     | \-               | ev   | 1.04%            |
| \-     | \-               | am   | 0.99%            |
| \-     | \-               | co   | 0.99%            |

A letter's share is a percentage of all the letters in the corpus. A pair's share is a percentage of all the bigrams, counting both orders together: the 3.24% for `HT` includes both `HT` and `TH`.

The full tables: [letters](https://github.com/sgaliamov/ikeya/blob/post/data/stats/letters.csv), [aggregated bigrams](https://github.com/sgaliamov/ikeya/blob/post/data/stats/bigrams.aggregated.csv), [ordered bigrams](https://github.com/sgaliamov/ikeya/blob/post/data/stats/bigrams.csv) and [first letters of words](https://github.com/sgaliamov/ikeya/blob/post/data/stats/first-letters.csv). The statistics used to score layouts, including trigrams, are in [stats.json](https://github.com/sgaliamov/ikeya/blob/post/data/stats/stats.json).

## Ergonomics: `rank`

Corpus statistics alone won't tell us how good a layout is. They tell us which letters and combinations come up most often, but not how comfortable they are to type.

That depends on the keyboard.
On a regular keyboard, `B` and `N` sit almost symmetrically on either side of the center. But the bottom row is staggered: your left index finger has to reach farther from `F` to `B` than your right one does from `J` to `N`. On an ortholinear keyboard there's no stagger.

So before you go looking for a layout, you need to figure out which keys and transitions feel comfortable on your particular keyboard.

At first I tried rating the keys and transitions by feel. I spent days filling in this [matrix](https://github.com/sgaliamov/ikeya/blob/post/data/schema.ods) and then doing it all over again:

<p align="center">
  <img src="https://raw.githubusercontent.com/sgaliamov/ikeya/post/docs/attachments/matrix.png" alt="Matrix of transition comfort ratings I filled in by hand" width="50%">
</p>

But every time I came back to it, I found I didn't always agree with my earlier ratings. A combination feels comfortable one day and awkward the next.

So I decided to collect some statistics: take two transitions at a time and note which one feels easier. It's still subjective, but now the rating is based on a whole series of comparisons rather than a single impression. That's a bit more reliable. For this I added a ranking mode:

```sh
ikeya -m rank
```

<p align="center">
  <img src="https://raw.githubusercontent.com/sgaliamov/ikeya/post/docs/attachments/rank.png" alt="rank" width="50%">
</p>

The program gives you two pairs of keys, for example:

```text
1: TE[YI]   2: TD[YK]
```

The letters stand for key positions on `QWERTY`. In brackets are their mirror images for the right hand. I'd type both combinations and pick the easier one. If I couldn't feel a difference, I'd answer `=`. Each answer is saved immediately, so you can stop whenever you like.

After each answer, the [Bradley-Terry model](https://en.wikipedia.org/wiki/Bradley%E2%80%93Terry_model) updates the ratings using the entire history of comparisons. You don't have to compare every transition with every other transition. If my answer disagrees with the ratings, the program may ask me again.

Once every transition has either had enough answers or hit its limit on comparisons, the ranking is ready. You can stop there or keep checking it.

I rated 210 transitions between distinct keys on the left hand. For the right hand, the program just mirrors them. Half as many questions, but any differences between my hands get ignored. That's a reasonable simplification on an ortholinear keyboard. On a keyboard with staggered rows, the mirror image isn't quite as accurate.

I didn't rate the individual keys directly. The program works out a rating for each key from the ratings of the transitions it's involved in.

The program splits the resulting ranking into tiers and assigns each tier an effort value. The easier the transition, the less it costs when we score a layout.

Those values go into [data/keyboard.json](https://github.com/sgaliamov/ikeya/blob/post/data/keyboard.json) and the history of my answers goes into [data/rank-session.json](https://github.com/sgaliamov/ikeya/blob/post/data/rank-session.json). You can use the history to keep checking the ratings or to change the number of tiers and the effort scale without answering any more questions.

I spent several days ranking the transitions on my keyboard. There are about 3,500 answers in my session history. How many it'll take you depends on your settings and your answers.

If you do decide to come up with your own ranking, you don't have to start from scratch. You can take my session and add your own answers. Especially if you have an ortholinear keyboard, too.\
If you'd rather start from scratch, that's easy enough, too. Just delete `data\rank-session.json` or run:

```sh
ikeya -m rank -rank.session custom.json
```

For the full rundown on the mode, commands and settings, see the [`rank` documentation](https://github.com/sgaliamov/ikeya/blob/post/docs/modes/rank.md).

At some point it'd be nice to collect answers from different people and put together two sets of ratings: one for ortholinear keyboards and one for regular keyboards with staggered rows. You could use those as a starting point instead of my personal ratings.

## Metrics

That takes care of transitions. Now we need to find a layout that's easier to type on and still spreads the work evenly between our hands and fingers. We don't want to end up looking like fiddler crabs, do we? So I added a few metrics to keep track of how the work gets split up.

I'd originally hoped to get away with two metrics: how evenly the work is split between the hands and how often the fingers have to change rows. You'd think the more criteria you had, the harder it'd be to choose. For me it was the other way around. The more precisely I spelled out what I wanted from a layout, the less time I spent guessing which one to pick.

At first all I gave each metric was a weight. That told me which metric I cared about more, but not what value I'd end up with or what would happen to the others in the process.

So I gave each metric a target as well as a weight. Now I can say outright how often I'm willing to switch rows and use the weight to say how much I care. Adding new metrics got easier. Each one helped me pin down what I wanted from a layout instead of making the whole thing harder to configure.

To compare layouts, I boil effort and all those metrics down to one number - **fitness**. The program multiplies total effort by a penalty for missing the targets I've set. The smaller the product, the higher the fitness and the better the layout by my criteria. Let's take a look at which metrics I use and why.

For comparison and analysis, I put together [a sample of over 80 well-known layouts](https://github.com/sgaliamov/ikeya/blob/post/data/layouts.known.csv). Let's see how some of them score and what the placement of the letters has to do with it.

*   **Effort balance between hands (`effortsImbalance`)** - so one hand doesn't get stuck doing all the work. On `Whirl`, the left hand accounts for **49.95%** of the total effort and the right for **50.05%**. The right hand works a little harder than the left, but only by **0.21%**.

    ```text
    qgdfv zluoy
    nsthm _reai
    bcpwk xj___
    ```

*   **Keystroke balance between hands (`handPressImbalance`)** - equal effort doesn't mean an equal number of keystrokes. On `Graphite` the imbalance is **0.03%**. The vowels on the right and the frequent consonants on the left even out the keystroke count: **50.01% / 49.99%**. The effort, though, is split **51.31% / 48.69%**. The left hand does **5.40%** more work than the right.

    ```text
    bldwz _fouj
    nrtsg yhaei
    qxmcv kp___
    ```

*   **Row switches (`rowSwitchRatio`)** - so the fingers spend less time going up and down. `Recurva` does best here out of all the layouts in the sample: **0.53%**. The letters are arranged so that the most common transitions rarely require the same finger to change rows. Moving to the next row counts as one step, skipping over a row as two. Mind you, a lot of that comes down to having all the vowels on the right.

    ```text
    frdpv qjuoy
    sntcb _heai
    zxkgw ml___
    ```

*   **How the effort is split between fingers** - balancing the hands still won't save my pinkies. I can give them a smaller share of the total effort as a target so the search favors layouts where they do less work. The settings are `pinkyRatio`, `ringRatio`, `middleRatio`, `indexInnerRatio` and `indexOuterRatio`. The two index finger columns get separate settings. On `DNAT`, for instance, the pinkies account for **5.05% on the left and 3.50% on the right**. The frequent letters `E`, `T`, `A`, `I`, `O`, `N` all fall to other fingers.

    ```text
    zhigk _yolj
    dnat_ fserp
    qvwc_ _ubmx
    ```

*   **Effort balance between matching fingers** - in the `DNAT` example above, the pinkies get **5.05% on the left and 3.50% on the right**. I don't like that split. With `pinkyBalance`, `ringBalance`, `middleBalance`, `indexInnerBalance` and `indexOuterBalance` I can nudge the search toward layouts where matching fingers on the two hands do the same amount of work. On `Arensito-2`, for example, the pinkies put in almost exactly the same effort: **11.30% / 11.24%**. They've got two common letters, `A` on the left and `O` on the right. Nice balance, but if I want to take the load off my pinkies I still need to set their shares of the effort.

    ```text
    ql_p_ _fudk
    arenb gsito
    zw_hj vcymx
    ```

We can do the same thing with row switches. Besides the overall `rowSwitchRatio`, there's `pinkyRowSwitchRatio`, `ringRowSwitchRatio`, `middleRowSwitchRatio` and `indexRowSwitchRatio` to limit how often each finger changes rows. And `pinkyRowSwitchBalance`, `ringRowSwitchBalance`, `middleRowSwitchBalance` and `indexRowSwitchBalance` help even that out between the two hands. That way we can get the balance almost perfect, not just between hands but right down to each individual finger, for both effort and row switches.

*   **Hand alternation (`handSwitchRatio`)** - there are studies on [how pianists control their fingers independently](https://pmc.ncbi.nlm.nih.gov/articles/PMC3545004/) and [how accurately they play with one hand and with both](https://pmc.ncbi.nlm.nih.gov/articles/PMC6737297/). There's reason to think something similar goes on when we type. We're no pianists, of course, but we do press keys, too. So I use `handSwitchRatio` to nudge the search toward layouts where I switch hands less often. On `DNAT`, which we've already seen, it's **34.68%**. The vowels are split between the hands, and you can type common combinations like `AN`, `AT`, `IN` on the left and `ER` on the right without switching hands.

Layouts like `Dvorak`, built around frequent hand alternation, do worse than even `QWERTY` on this metric. Come on, it's handy having `E` and `R` next to each other on `QWERTY`, isn't it? But if you like the `Dvorak` approach, just set a higher target for `handSwitchRatio` with `type: target` and the algorithm will look for layouts where you switch hands more often.

*   **Direction of movement (`directionalOutwardRatio`)** - try drumming your fingers on the table. Which way do they go? Going from the pinky to the index finger feels more natural, and we can put that to use when typing, too. This setting lets you favor inward rolls by reducing the share of outward rolls. On `Breakl-43` that share is **21.75%**, the lowest in the sample. For example, `ST` and `ND` are both inward rolls on the right hand.

    ```text
    qhou_ glrfb
    jieay dtsnp
    xk___ vmcwz
    ```

*   **Coming back to the same finger (`sfsRatio`)** - you use a finger, hit one key with another finger, then use the first finger again. Bigrams miss that connection. I don't think it's as important, so I give it a small weight.

A good score on one metric doesn't make a good layout. You can balance the load on your pinkies perfectly and still overload both of them, as we saw with `Arensito-2`. So you have to look at the targets together and use weights to say which ones matter more.

Getting the effort down is easy enough - just switch hands more often. That's a quirk of my model. I only rated how comfortable it is to move between keys on the same hand. When you switch hands, the model counts the effort of pressing the next key as if you were pressing it in isolation. How often you do that is a separate metric, `handSwitchRatio`. So the layout that takes less effort doesn't necessarily win. If it's further off the other targets, its fitness may well be lower.

But fitness isn't an objective measure of comfort, either. If one layout scores 20% higher than another, that doesn't make it 20% more comfortable. Fitness lets you compare layouts within the model you've chosen, with the preferences you've set. It doesn't tell you how much more ergonomic one layout is than another in real life. You can't say `Colemak` is three times better than `Dvorak` on the strength of fitness alone. Much as I'd love to.

I've only covered the metrics I consider most important. The [documentation](https://github.com/sgaliamov/ikeya/blob/post/docs/evaluation/penalty.md) has the full list, formulas and settings, including the ones for individual fingers.

Metrics help us pick the better layouts, but they don't actually forbid us from putting a particular letter in a particular place. For that we need placement constraints. That's next.

## Placement constraints

We've got a lot of metrics, but we might have missed something important. And there are things we haven't come up with a metric for yet. Sometimes it has nothing to do with metrics at all. You just like having that letter right there. You don't have to put a number on it. Tell the algorithm where the letter belongs and let it figure out the rest.

*   **Allowed positions (`allowed`)** - say you haven't decided where `E` goes yet, but you know one thing for sure: it's not going in a corner. It comes up too often. With `Q` it's the other way around. It's so rare a corner will do just fine. Give `E` a few easy-to-reach keys and `Q` the corners, and let the algorithm pick a key from each group.

*   **Pinned letters (`frozen`)** - changing your layout doesn't mean you have to change all your shortcuts along with it. If you're used to hitting `Ctrl+X`, `Ctrl+C` and `Ctrl+V` with your left hand, you can pin `X`, `C` and `V` to their old keys and leave the rest of the letters to the algorithm.

*   **Blocked positions (`blocked`)** - we've got 30 keys and 26 letters, so we can set four keys aside for other things. You'll probably want two of them for the period and the comma. Which two depends on where you find it comfortable to type those on your keyboard. Or you could pick two mirror-image positions just because you like symmetry.

*   **Picking a hand (`left` / `right`)** - say you've got the mouse in your right hand and you want to copy and paste with your left. You don't have to keep `C` and `V` on their old keys for that. Just keep both letters on the left and let the algorithm find comfortable spots for them.

*   **Adjacent keys (`pairs`)** - back to bigrams. The more often two letters come one after the other, the more it matters how fast you can type the pair. In our corpus, `E` and `R`, and `T` and `H`, come up more often than any other pairs if we count both orders together. If you like typing those combinations with one hand, you can put the two letters of each pair next to each other in the same row, under different fingers. Let the algorithm decide which side each pair goes on.

*   **No sharing a column (`vertical`)** - you don't have to put the letters of a common bigram next to each other, but putting one right above the other is hardly going to help you type faster. You'll have to hit both keys with the same finger and change rows in the process. The corpus statistics already tell you which pairs are worth keeping in separate columns.

For a key map and example settings, see the [placement constraints documentation](https://github.com/sgaliamov/ikeya/blob/post/docs/placement-rules.md).

## Finding a layout: `optimize`

Now we know what we'll be typing, which transitions we like and where the letters can go. All that's left is to find a layout. That's where the genetic algorithm comes in. It works with several small groups of layouts called "islands". On each island it shuffles letters around within the constraints we've set and picks the layouts with the highest fitness for the next generation.

Let's run a search with the settings in `ikeya.yaml`:

```sh
ikeya -m optimize
```

<p align="center">
  <img src="https://raw.githubusercontent.com/sgaliamov/ikeya/post/docs/attachments/optimize.png" alt="Layout search progress in the console" width="50%">
</p>

You can watch the search right in the console: the generation number, the best layout so far, its fitness and its effort. When fitness hasn't gone up in a while, the algorithm ends the run. It might be stuck at a local optimum, so it's worth running the search a few more times and comparing what you get.

You can interrupt a run and come back to it later. Hit `Ctrl+C` and you won't get a final CSV, but the best layouts from each island are saved in `dump`. Next time you run the search, it'll start from those layouts.

There's a PowerShell script in the repository so you don't have to start each run by hand. This runs `optimize` ten times in a row:

```powershell
.\scripts\run.ps1 -m optimize -r 10
```

When a run finishes, I want to see not just the winner but some close variants, too. So `optimize` groups layouts by home row. All ten keys have to match, but the top and bottom rows can differ. `maxGroups` sets how many distinct home rows to keep and `itemsPerGroup` how many of the best layouts to keep for each one.

All the search settings are in the [`optimize` documentation](https://github.com/sgaliamov/ikeya/blob/post/docs/modes/optimize.md). For more on how the genetic algorithm works, see the [`darwin` repository](https://github.com/sgaliamov/darwin#readme) on GitHub.

## Evaluation, analysis and tuning: `evaluate`

Now let's compare layouts from different runs of `optimize` with each other and with well-known layouts. For that I added `evaluate` mode. It recalculates fitness for all of them using the same settings.

```sh
ikeya -m evaluate
```

Let's take one of the layouts `optimize` found, `ctoelsniau`, and compare it with five well-known layouts. First we'll see how much effort it takes to type the same text on each of them. Then we'll see how that effort is split between the fingers.

```text
jghvm xyrf_
ctoel sniau
zkp__ _dbqw
```

To make it easier to compare layouts by eye, you can set `--evaluate.eSide left`. That puts `E` on the left in every layout the program displays and saves. On `ctoelsniau` it's already on the left, and you can read the name straight off the home row: `ctoel sniau`.

The `_` marks a key with no letter on it. I replaced the punctuation on the well-known layouts with `_` as well, so we're only comparing letters. For all six layouts, `evaluate` uses the same corpus statistics, my effort ratings for an ortholinear keyboard and the same metric settings.

| Metric | CSV field | `ctoelsniau` | `Workman` | `Gallium (colstag)` | `Colemak-DH` | `Dvorak` | `QWERTY` |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Fitness | `fitness` | 42,401 | 14,609 | 13,850 | 10,510 | 3,667 | 2,179 |
| Total effort for the corpus, billions of arbitrary units | `effort` | 59.39 | 58.02 | 55.12 | 57.96 | 58.01 | 75.19 |
| Keystroke imbalance between hands | `hand_press_imbalance` | 3.00% | 6.73% | 0.03% | 5.37% | 30.03% | 40.55% |
| Outward movements as a share of all directional movements | `directional_outward_ratio` | 24.50% | 46.15% | 51.41% | 47.83% | 38.04% | 46.95% |
| Home row share of total effort | `home_row_effort_ratio` | 61.71% | 58.98% | 56.60% | 62.73% | 59.33% | 27.15% |

If we go by effort alone, `Gallium` comes out on top: 55.12 billion arbitrary units. All five vowels are on the right and the common consonants `N`, `R`, `S` and `T` are on the left. So in bigrams like `IN` and `ER`, the other hand gets the second letter. In my model that's like starting a word. All that counts is the effort of pressing the key itself, not the transition between the two keys. Then along comes fitness with the ugly truth. By my criteria, `Gallium` isn't first anymore. It's third, behind `ctoelsniau` and `Workman`.

Let's see how much of the work each finger gets stuck with.
In each cell the first number is the share of total effort that goes to that pair of fingers or columns (%). The second is the difference between the left and right shares in percentage points. The closer the second number is to zero, the better the balance.

| Finger or column | `ctoelsniau` | `Workman` | `Gallium (colstag)` | `Colemak-DH` | `Dvorak` | `QWERTY` |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Pinky | 10.21 / 1.71 | 20.78 / 2.56 | 21.46 / 2.60 | 20.82 / 2.48 | 25.71 / 5.37 | 12.15 / 6.35 |
| Ring | 19.56 / 0.26 | 19.77 / 0.99 | 24.66 / 3.21 | 21.02 / 3.72 | 20.81 / 8.37 | 17.53 / 4.19 |
| Middle | 26.42 / 0.34 | 21.22 / 3.95 | 24.06 / 0.40 | 20.63 / 1.29 | 15.04 / 4.83 | 23.07 / 9.69 |
| Index, inner column (`indexInner`) | 24.96 / 1.40 | 27.41 / 1.41 | 20.13 / 2.70 | 27.01 / 5.97 | 14.76 / 2.64 | 14.64 / 3.22 |
| Index, outer column (`indexOuter`) | 18.86 / 0.43 | 10.82 / 2.96 | 9.68 / 0.30 | 10.51 / 0.11 | 23.68 / 1.53 | 32.60 / 1.98 |

Take the middle fingers. On `QWERTY` the difference between their shares of the total effort is 9.69 percentage points. On `ctoelsniau` it's just 0.34. And that's no fluke. Even for the pinkies, where the gap is biggest, it's only 1.71 percentage points. `ctoelsniau` is clearly better balanced without sacrificing efficiency.

After ten runs of `optimize` you end up with quite a few layouts in [layouts.csv](https://github.com/sgaliamov/ikeya/blob/post/data/layouts.csv). Each run saves up to three home rows and up to ten variants of each. Do you have to take the one with the highest fitness? Of course not. Maybe you just like the way two letters sit next to each other and there's absolutely nothing about that in the metrics. And for the metrics we do have, nobody's handed us a table of the correct weights, either. So I look past the first line.
In the end you still have to pick one yourself. With your very own eyeballs.

For settings and the CSV format, see the [`evaluate` documentation](https://github.com/sgaliamov/ikeya/blob/post/docs/evaluation/evaluate.md).

## Bonus: languages, symbols and QMK

All I wanted to do was rearrange the English letters. Say I swap `A` and `S` in the firmware. I switch to Russian and now `Ф` and `Ы` have swapped places, too. You get the same problem in other languages like Greek and Hebrew. Having to learn to type all over again isn't even the point. For English we looked at which letters come up most often and which ones are easy to type one after the other. In other languages it's different letters that come up most often, in different combinations. And how did those letters end up where they are now? Not because they're any easier to type there, but because we moved the English ones around.

It started with one question: how do I get the letters back where I'm used to having them when I switch languages? Then one thing led to another. Where does `Ctrl+C` go? And what if all I need in the middle of a sentence in Russian is one lousy `#`? Here's how I set it up in QMK:

*   **A custom layout for English only.** I wanted to change English. So I changed English. For any other language I switch the keyboard to the `QWERTY` layer and type the way I always have.

*   **One key to switch languages.** So I switch to the `QWERTY` layer and I can type the way I always have? Almost. I still have to switch languages in the OS. Rather than do it in two steps, I put both actions on one key.

*   `QWERTY` **for typing, the English layer for shortcuts.** Here's where it gets a little tricky. I already know where `C` is on my new layout. I switch languages, go to copy some text and suddenly `Ctrl+C` wants the key where `C` is on `QWERTY`. That's what throws me off. I want the `QWERTY` layer so I can type in another language, not so I can go hunting for my shortcuts all over again. So as long as I'm holding down `Ctrl` or `Alt`, my new English layout is in effect. You could also set up a dedicated function key. Hold it down on any layer and all your shortcuts are right there, always in the same places. That's less convenient for me. I'd still have to decide which shortcut goes where.

*   **English for a moment.** Sometimes I don't need a shortcut. I just need one character. Say I'm typing in Russian and I need a `#`. With `TEMP_EN` I type the `#` and carry on, without switching languages back and forth. In Vim I use it the same way to hit `i` and get back into insert mode.

[Firmware repository](https://github.com/sgaliamov/qmk_fork/blob/personal/keyboards/0_custom_magic/readme.md)

## Conclusion

I can hear you now. "So how much time did you save? Several months of work just to shave a second off your typing time?" Assuming I even type any faster. If you measure success by how much of my own time I've saved, the whole thing was a pretty lousy idea.

But that's not the goal. The goal is to strive for perfection. You can't reach it, and that's a good thing. There's always room for improvement. A samurai has no goal. Only the Way.

So where's the perfect layout? I've got a few I like. But it'd be odd to post one of them here as the answer to the question the title raises. That was the whole point of the IKEA thing. You pick your layout. Not me.
