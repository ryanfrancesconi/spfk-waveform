# SPFKWaveform

[![Version](https://img.shields.io/github/v/tag/ryanfrancesconi/spfk-waveform)](https://github.com/ryanfrancesconi/spfk-waveform/tags)
[![Swift](https://img.shields.io/endpoint?url=https%3A%2F%2Fswiftpackageindex.com%2Fapi%2Fpackages%2Fryanfrancesconi%2Fspfk-waveform%2Fbadge%3Ftype%3Dswift-versions)](https://swiftpackageindex.com/ryanfrancesconi/spfk-waveform)
[![Platforms](https://img.shields.io/endpoint?url=https%3A%2F%2Fswiftpackageindex.com%2Fapi%2Fpackages%2Fryanfrancesconi%2Fspfk-waveform%2Fbadge%3Ftype%3Dplatforms)](https://swiftpackageindex.com/ryanfrancesconi/spfk-waveform)

Waveform data for audio files: scanning audio into peaks, caching the result on disk, and rendering
peaks to images. It does not import AppKit or Metal.

## Features

- Scan a file through AVFoundation, or decoded audio from any `SequentialPCMSource`, into
  `WaveformData`
- A sharded disk cache keyed by file and audio track, with entries treated as stale once the file's
  modification date or size changes (`refreshFreshness(urls:)` updates them after a metadata write)
- A cache of reversed copies of audio files, under the same freshness rules
- Rendering of peaks to images (`WaveformImage`)

## Concurrency

Swift 6 language mode with strict concurrency checking. The parser and the peak data are `Sendable`
values, and a scan checks for cancellation as it reads, throwing `CancellationError`. Both disk
caches are actors, so reads and writes to one are serialized and awaited. `WaveformImage` reuses one
bitmap context and is not `Sendable`, so keep each instance in one task.

## About

[Spongefork](https://spongefork.com) is a small software studio in Portland, Oregon. Founded in [1999](https://spongefork.com/history/) by musician and developer [Ryan Francesconi](https://ryanfrancesconi.com/), Spongefork began as a live audio improvisation instrument of the same name. From 2026, it returns as a home for media tools and experiments for anyone curating collections of sound, photos or video. Alongside the apps, Spongefork shares open source components on [GitHub](https://github.com/ryanfrancesconi).
