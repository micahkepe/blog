+++
title = "Messing Around with Music Source Separation for Practicing"
date = 2026-12-31
draft = false

[taxonomies]
categories = ["programming", "music"]
tags = ["tools", "recreational"]

[extra]
toc = false
+++

I wrote a little Bash utility for my music practice routine.

<!-- more -->

_(It's been a long time since I've last written a blog piece oops, I've been
busy [building
chips](https://x.com/fab2/status/2046357551135232249?M5=KdyJZT-W4-xKhWkB16A))_

## Context

I've been playing saxophone since 6th grade and I love jazz. Often when I am
learning new (for me) standards, I look for original recordings and backing
tracks to play along to.

The problem is-- not every tune has backing tracks, and if they do exist, they
are not always the highest quality nor have good feel from real musicians
("pocket"). Ideally, I want to play with a "live" band, one where the band is
reacting to one another.

This led me to looking at some interesting papers[^1] [^2] on [music source
separation (MSS)](https://en.wikipedia.org/wiki/Music_source_separation). In
short, MSS is the problem domain of taking an audio input source and splitting
the underlying audio sources into _stems_ of the respective instruments.
Classically, this problem was tackled via signal processing via short-time
Fourier transforms and spectrograms over the waveforms. However, the dominant
modern method as of writing is using a mixture of experts approach where
different models are trained to recognize certain stems (e.g., piano, bass,
drums), leading to the respective stem output files.

My little idea is that I can get the isolated stems from recordings and use
these to practice "alongside" past masters for ultimate
[shedding](https://en.wikipedia.org/wiki/Woodshedding).

## Getting the Stems

Here's the input I was going to work with, a classic recording of "No Blues"
from [Smokin' at the Half Note
(1965)](https://en.wikipedia.org/wiki/Smokin'_at_the_Half_Note).

{{ <responsive src="./images/album.png" alt="Smokin' at the Half Note album cover" width={60} /> }}

To fetch the audio I used [yt-dlp](https://github.com/yt-dlp/yt-dlp):

```sh
yt-dlp -f bestaudio -x \
  --audio-format wav \
  -o '%(title)s.%(ext)s' \
  https://www.youtube.com/watch?v=BCKjFxn0xKY
```

For this little experiment I'll be using the "hybrid transformer" model
[`demucs`](https://github.com/adefossez/demucs), originally published in 2022.

{% <note header="Downloading `demucs`"> %}

I recommend installing `demucs` with `uv` if you want to try it out yourself:

```bash
uv tool install demucs --with numpy
```

{% </note> %}

With `demucs` installed, we can do:

```bash
demucs -d mps -n htdemucs_6s -o ~/Downloads/'No Blues.wav'
```

The results are...ok, but they'll do for now for this proof of concept.

Even with the fine tuned models (`-n htdemucs_ft`), I was still getting a lot of
bleed from the instruments (although I must admit this is not the most friendly
of input recordings since live jazz records of this era weren't recorded with
isolation booths, just live from the bandstand).

For example, listen to this snippet of the outputted `bass.wav` file; you can
hear how it cuts out intermittently and there's some bleed from the guitar:

{{ <audio source="./stems/bass-trimmmed.wav"/> }}

## Making the New Track

Moving on, with the stems, we can now mix them with
[`sox`](https://sourceforge.net/projects/sox/):

```bash
sox -m bass.wav drums.wav -b 24 output.wav gain -n -1
```

Boom! I can now jam (jankily) with [Jimmy
Cobb](https://en.wikipedia.org/wiki/Jimmy_Cobb) and [Paul
Chambers](https://en.wikipedia.org/wiki/Paul_Chambers)!

{{ <audio source="./stems/cobb-pc.wav"/> }}

> **NOTE**: Ran with the `htdemucs_ft` model(s) and then mixed and trimmed with
> `sox`.

---

## P.S. - Full Script

I did a little more work after my initial writeup for some more options and QoL
improvements in a Bash script:

{% <note header="MSS Bash script" hidden={true}> %}

{% raw %}

```bash
#!/usr/bin/env bash
#
# USAGE
#
# usage: shed [-m STEM | -s STEM ...] [file.mp3 | https://youtu.be/<ID>]
#             [-h | --help]
#
# 	 -m, --mute STEM   leave STEM out of the mix (repeatable, or comma list)
# 	 -s, --solo STEM   mix only STEM (repeatable, or comma list)
#
#    stems: drums bass guitar piano vocals other
#
#
# EXAMPLES
#
# shed https://youtu.be/BCKjFxn0xKY
# shed -m guitar https://youtu.be/BCKjFxn0xKY   # play-along without guitar
# shed -s drums,bass song.wav                   # rhythm section only
#
# CREATED:
#
# * Author:   Micah Kepe <micahkepe@gmail.com>
# * Date:     2026-12-30
# * License:  MIT (go ham idc)

STEMS="drums bass guitar piano vocals other"
MODEL="htdemucs_ft"
SEP_DIR="/tmp/separated"

MUTE=()  # -m/--mute
SOLO=()  # -s/--solo
KEEP=()  # (empty = no mix)
LABEL="" # e.g. "no guitar", "drums+bass only"

usage() {
  local cmd
  cmd="$(basename "$0")"
  printf "usage: %s [-m STEM | -s STEM ...] [file.mp3 | https://youtu.be/<ID>]\n" "$cmd"
  printf "            [-h | --help]\n"
  echo
  printf "\t -m, --mute STEM   leave STEM out of the mix (repeatable, or comma list)\n"
  printf "\t -s, --solo STEM   mix only STEM (repeatable, or comma list)\n"
  echo
  printf "\t stems: %s\n" "$STEMS"
}

in_list() {
  local x=$1 y
  shift
  for y in "$@"; do
    if [ "$x" = "$y" ]; then
      return 0
    fi
  done
  return 1
}

error() {
  echo "$*" >&2
}

_check-install() {
  local cmd=$1
  if ! command -v "$cmd" >/dev/null; then
    error "Install \`$cmd\` first${2:+: \`$2\`}"
    exit 1
  fi
}

_check-install "demucs" "uv tool install demucs --with numpy"
_check-install "yt-dlp" "brew install yt-dlp"
_check-install "sox" "brew install sox"

tmp=$(mktemp -d)
trap '/bin/rm -rf "$tmp"' EXIT

download_from_url() {
  local url=$1 dir=$2
  yt-dlp -f bestaudio -x \
    --audio-format wav \
    -o '%(title)s.%(ext)s' \
    --no-simulate \
    --no-playlist \
    -O after_move:filepath \
    -P "$dir" \
    "$url"
}

shedify() {
  local file="$1" mime
  if [ -z "$file" ]; then
    return
  fi

  if [[ $file =~ ^https?:// ]]; then
    if ! file=$(download_from_url "$file" "$tmp"); then
      error "failed to download $1"
      return 1
    fi
  fi

  mime=$(file -b --mime-type "$file")
  if [[ $mime != audio/* ]]; then # unquoted: glob match
    error "$file not an audio file, skipping..."
    return 1
  fi

  # separation bit: stems land in /tmp/separated/htdemucs_6s/<title>/
  if ! demucs -d mps -n "$MODEL" -o "$SEP_DIR" "$file"; then
    error "separation failed"
    return 1
  fi

  local name stem_dir out s inputs=()
  name=$(basename "${file%.*}")
  stem_dir="$SEP_DIR/$MODEL/$name"

  echo
  echo "stems:"
  for s in $STEMS; do echo "  $stem_dir/$s.wav"; done

  # mixing bit (only with -m/-s)
  if [ "${#KEEP[@]}" -eq 0 ]; then
    return 0
  fi

  out="$PWD/$name ($LABEL).wav"

  if [ "${#KEEP[@]}" -eq 1 ]; then
    sox "$stem_dir/${KEEP[0]}.wav" -b 24 "$out" gain -n -1
  else
    for s in "${KEEP[@]}"; do inputs+=(-v 0.5 "$stem_dir/$s.wav"); done
    sox -m "${inputs[@]}" -b 24 "$out" gain -n -1
  fi
  echo "mix: $out"
}

main() {
  local s list
  while [ "$#" -gt 0 ]; do
    case "$1" in
    -h | --help)
      usage
      exit 0
      ;;
    -m | --mute | -s | --solo)
      if [ -z "${2-}" ]; then
        error "$1 needs a stem (valid: $STEMS)"
        exit 2
      fi
      IFS=, read -ra list <<<"$2" # "guitar,piano" -> list=(guitar piano)
      for s in "${list[@]}"; do
        # shellcheck disable=SC2086 # intentional word splitting of $STEMS
        if ! in_list "$s" $STEMS; then
          error "unknown stem '$s' (valid: $STEMS)"
          exit 2
        fi
        case "$1" in
        -m | --mute) MUTE+=("$s") ;;
        *) SOLO+=("$s") ;;
        esac
      done
      shift 2
      ;;
    --)
      shift
      break
      ;;
    -*)
      printf 'Unknown option: %s\n' "$1" >&2
      usage >&2
      exit 2
      ;;
    *) break ;;
    esac
  done

  if [ "$#" -ne 1 ]; then
    usage >&2
    exit 2
  fi

  if [ "${#MUTE[@]}" -gt 0 ] && [ "${#SOLO[@]}" -gt 0 ]; then
    error "use --mute or --solo, not both"
    exit 2
  fi
  if [ "${#MUTE[@]}" -gt 0 ] || [ "${#SOLO[@]}" -gt 0 ]; then
    for s in $STEMS; do
      if [ "${#SOLO[@]}" -gt 0 ]; then
        in_list "$s" "${SOLO[@]}" || continue
      else
        in_list "$s" "${MUTE[@]}" && continue
      fi
      KEEP+=("$s")
    done
    if [ "${#KEEP[@]}" -eq 0 ]; then
      error "nothing left to mix (all stems muted)"
      exit 2
    fi
    if [ "${#SOLO[@]}" -gt 0 ]; then
      LABEL="$(
        IFS=+
        echo "${KEEP[*]}"
      ) only"
    else
      LABEL="no $(
        IFS=+
        echo "${MUTE[*]}"
      )"
    fi
  fi

  shedify "$1"
}

main "$@"
```

{% endraw %}

{% </note> %}

Some more ideas:

- Pitch shifting (to take tracks through the keys)
  - I use [Anytune](https://www.anytune.app/) to load audio tracks and set
    markers, create loops, slowdown sections, and **pitch shift** tracks without
    changing the tempo.
  - [`rubberband`](https://breakfastquay.com/rubberband/) is another option for pitch shifting.

- If I had a beefier machine or hosted models on better hardware, the following
  newer MSS models could be worth checking out:
  - [facebookresearch/DeFormer](https://github.com/facebookresearch/DeFormer),
    which is really new as of time of writing and promises the latest and
    greatest MSS.
  - [https://github.com/nomadkaraoke/python-audio-separator](https://github.com/nomadkaraoke/python-audio-separator).

_(If you have more ideas feel free to let me know in the comments.)_

---

## References

[^1]:
    Rouard, Simon, et al. “Hybrid Transformers for Music Source Separation.”
    arXiv:2211.08553, arXiv, 15 Nov. 2022. arXiv.org,
    [https://doi.org/10.48550/arXiv.2211.08553](https://doi.org/10.48550/arXiv.2211.08553).

[^2]:
    Tal, Or, and Yossi Adi. “DeFormer: Latent-Based Music Source Separation
    Beyond Four Stems.” arXiv:2612.27220, arXiv, 16 Dec. 2026. arXiv.org,
    [https://doi.org/10.48550/arXiv.2612.27220](https://doi.org/10.48550/arXiv.2612.27220).
