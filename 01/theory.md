# 1. Information: Concept, Properties and Types

## Learning objectives

After this lesson you will be able to:

- explain what information is in everyday and scientific senses;
- distinguish between data, information and knowledge;
- classify information by perception and by representation;
- name and give examples of the main properties of information;
- describe the main information processes.

---

## Why do we study information?

Information is the most important resource of the modern world. Everything a computer does — storing, transforming, transmitting — deals with information. That is why a computer-science course begins not with the machine, but with the concept of information itself. Almost every other section of this course (encoding, number systems, programming) is built on top of a clear idea of what information is and how much of it exists.

Before computers were widespread, people spoke about information loosely. With the rise of computing it became necessary to make this notion **precise and measurable**. The result was a scientific definition of information introduced by the American engineer **Claude Shannon** in 1948 in his paper *A Mathematical Theory of Communication*. This is why the scientific study of information is also called *information theory*.

## Information in the everyday and in the scientific sense

**Everyday (broad) meaning.** In daily life, information is understood as any news, message or knowledge that a person receives from the world around them. "I received information about the schedule", "the information in the news was wrong" — these are everyday uses. This meaning is intuitive but too vague for science.

**Scientific (Shannon) meaning.** Information is the content of a message that **reduces the uncertainty** of the receiver about some object or event. Before receiving a message we may have several equally possible alternatives; receiving information removes some of them. The more alternatives a message removes, the more information it carries.

Consider a simple example. Before tossing a coin we do not know the result: there are two equally likely outcomes — heads or tails. A message "it came up heads" removes that uncertainty, so it carries information. If a friend tells you that the Sun rose in the east today, your uncertainty about this fact was already zero — the message adds no information for you, even though the sentence is true.

## Data, information and knowledge

Three closely related but distinct terms are often confused:

- **Data** — raw facts and figures without any context or interpretation. The number `35`, the symbol `A`, the reading `+12°C` are data.
- **Information** — data that has been placed into context and interpreted so that it becomes meaningful. "The outside temperature is +35°C" is information built from the data point `35` plus meaning.
- **Knowledge** — organized information that has been understood and can be used to make decisions and solve problems. Knowing that "+35°C" is hot and that one should drink more water is knowledge.

The path *data → information → knowledge* is the central movement of human and computer processing of information.

## Types of information

Information can be classified along different axes.

**By the way humans perceive it** (through the senses):
- **Visual** — what we see (text, images, colour);
- **Auditory** — what we hear (speech, music);
- **Tactile** — what we feel through the skin;
- **Olfactory** — what we smell;
- **Gustatory** — what we taste.

For a computer it is most convenient to work with information that can be represented as signals; that is why digital systems primarily store visual (text, graphics, video) and audio data.

**By the form of representation** (the way it is stored and transmitted):
- **Textual** — sequences of characters;
- **Numeric** — numbers and their exact values;
- **Graphic** — images and drawings;
- **Sound** — acoustic signals;
- **Video** — moving images combined with sound.

This classification matters because each form is encoded differently inside a computer (Section 5).

## Properties of information

For information to be useful, it must possess certain properties. The main ones are:

- **Reliability** — the information reflects the real state of affairs, contains no hidden errors. Reliable information helps to make correct decisions; unreliable information may cause harm.
- **Completeness** — the information is sufficient to make the correct decision. If only part of the data is available, conclusions may be wrong.
- **Timeliness (relevance)** — the information is current and not outdated. A weather forecast from a week ago is useless today.
- **Objectivity** — the information does not depend on anyone's opinion or bias; it describes reality as it is.
- **Accessibility** — the information can be understood and obtained by the receiver (the form must match the receiver's abilities).
- **Clarity** — the information is presented in a form that the receiver can understand without additional decoding.

One real-life example: an "objectively" correct temperature reading is reliable, complete and objective, but if it is printed in binary code for a non-specialist, it is not accessible or clear for that receiver. Usefulness of information depends on a combination of these properties, not on any single one.

## Information processes

Information rarely sits idle; it moves through a cycle of processes:

1. **Collection (gathering)** — obtaining data from the surrounding world or from other sources (a sensor reading a temperature, a person reading a book).
2. **Storage** — keeping information for future use on some carrier (paper, a hard disk, cloud storage, human memory).
3. **Processing** — transforming information into a more useful form (sorting a list, computing an average, translating a text). Processing always changes either the form or the content of information.
4. **Transmission** — moving information from a **source** to a **receiver** along a **channel** (a phone call, an email, a data cable). Transmission may introduce noise, which is why error handling matters.

These processes are exactly what a computer carries out, and later sections will show how each of them is performed in practice.

## Key takeaways

- Information reduces uncertainty; the scientific definition belongs to Claude Shannon.
- Data become information when given context, and become knowledge when understood and used.
- Types of information depend on perception (visual, auditory, ...) and on representation (text, number, image, sound, video).
- Useful information is reliable, complete, timely, objective, accessible and clear.
- The four main information processes are collection, storage, processing and transmission.

---

## Common mistakes

- confusing data and information — the number `35` alone is data, not information;
- forgetting that the same message carries different amounts of information for different receivers;
- believing that all information must be true — information can also be false, but then it is unreliable.

---

## Self-check questions

1. What is the scientific (Shannon) definition of information?
2. Give an example where a true but not timely message carries no useful information.
3. Convert the statement 'the number 42' from data to information in one sentence.
4. List four properties of information and give one counter-example where each is violated.
5. Name the four information processes and give one example of each from daily life.

---

Back to [Course plan](../README.md)
