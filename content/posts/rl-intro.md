---
title: "Una (non così breve) Introduzione al Reinforcement Learning"
date: 2026-12-18
math: true
tags: ["reinforcement-learning"]
---

## Markov Decision Process

La funzione valore soddisfa l'equazione di Bellman:

$$V(s) = \max_a \sum_{s'} P(s' \mid s,a)\,[R(s,a,s') + \gamma V(s')]$$

Qui $\gamma$ è il fattore di sconto.