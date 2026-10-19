# How card authorization works (support & onboarding note)

> Written by back office. Describes what happens when a guest taps a card at a socket.
> This is the version we give to new support staff — it uses the words from the console.

When a guest taps their **camping card** at a **socket**, the pedestal asks the backend to
authorize. The backend runs the checks **in order** and the **first failing check wins**:

1. **Is the card valid right now?** (not expired, not blocked, accepted at this site) — if not,
   the card is refused.
2. **Is it a house card?** If yes, we let it through straight away — house cards are for staff and
   they skip the session and power-budget checks (that's the whole point of a house card).
3. **Is the socket already busy with this card?** If a session is already running, we show
   "socket occupied".
4. **Is there power left in the section?** We check the **power budget** of the section. If the
   section is already full, supply is refused with "unavailable".

If all checks pass, a **supply session** is created and the guest gets power.

## Things support should know

- A **house card** is a convenience: it means "this is us, don't bother with the limits". When a
  campsite complains that "the card always works even when the section is full", that's expected —
  it's a house card (see OPS-37).
- The **power budget** is checked at authorization time. It is an **advisory limit**: we look at
  the active sessions and decide. We do not hold or reserve anything.
- **Welcome cards** that a guest leaves behind can be **adopted** as a house card for that campsite
  (see CAMP-84).

*Note: the word "active" here means "a session is currently running". Elsewhere (reports, issuer
export) "active" can mean something else — ask back office if unsure.*
