# Formally Verified Rust Concurrent Data Structures

Formally verified Rust + Verus concurrent data structures (Treiber Stack & Sorted Linked List).

## About

As part of my Bachelor of Advanced Computing (Honours) at the Australian National University, I took [COMP4550 Computing Research Project](https://programsandcourses.anu.edu.au/2026/course/comp4550). This is an annual course that must be completed twice in consecutive semesters and accounts for 24 units (4 courses) of work. My thesis title was **Formally Verifying Concurrent Data Structures in Rust with Verus** and I was supervised by [Alex Potanin, PhD](https://comp.anu.edu.au/people/alex-potanin/). 

As a precursor to the artefact, the thesis covered the following topics:
 - Background and Modelling (Concurrency, Sequential Consistency and Linearisability)
 - Formal Methods and Rust (Separation Logic, Fractional Permissions and Resource Linearity)
 - Verus (Requires and Ensures, Modes and Types, Using Erased Code)
 - VerusSync (IronSync, Tokenised State Machines, Atomics and Synchronisation)

Finally, the thesis outlined the methodology used for formally verifying a lock-free Treiber stack up to partial correctness (with memory leakage). An adapted version of the stack described in the thesis can be found in this repository. Furthermore, as discussed in the thesis, I also verified a lock-based concurrent sorted linked-list; that implementation can also be found in this repo. Unfortunately, it is a mess, and hence, I did not explain the methodology of proof in the thesis, nor do I intend to do so here. As a supplement to the otherwise useless verified implementation, the code contains comments to help split the monstrosity into bite-sized chunks, although it is not for the faint of heart.

Both the submitted [thesis](docs/Thesis.pdf) and [research poster](docs/Poster.pdf) are now included in this repository — please enjoy the one year of my life that I have distilled into fewer than 10 files.

<p align="center">
  <img src="docs/Poster_Photo.jpg" alt="Billy Jaffray standing next to his ANU Honours research poster: Verifying Concurrent Data Structures in Rust with Verus" width="420" />
  <br />
  <em>Presenting the research poster at ANU — <a href="docs/Thesis.pdf">Read the Thesis (PDF)</a> · <a href="docs/Poster.pdf">View the Poster (PDF)</a></em>
</p>

## Project Guide (AI-Assisted)

*The repository structure, Verus setup instructions, and verification/compilation guide below were generated with AI assistance.*

### Repository Structure

- [`docs/Thesis.pdf`](docs/Thesis.pdf) — Submitted thesis (*Formally Verifying Concurrent Data Structures in Rust with Verus*; Chapter 6 walks through the Treiber Stack proof)
- [`docs/Poster.pdf`](docs/Poster.pdf) — Submitted research poster (*Verifying Concurrent Data Structures in Rust with Verus*)
- [`docs/Poster_Photo.jpg`](docs/Poster_Photo.jpg) — Photo from the poster presentation
- [`treiber_stack/treiber_stack.rs`](treiber_stack/treiber_stack.rs) — Lock-free Treiber Stack implementation and verification
- [`treiber_stack/treiber_stack_demo.rs`](treiber_stack/treiber_stack_demo.rs) — Runnable demo binary for the Treiber Stack
- [`sorted_linked_list/sorted_linked_list.rs`](sorted_linked_list/sorted_linked_list.rs) — Concurrent Sorted Linked List implementation and verification
- [`sorted_linked_list/sorted_linked_list_demo.rs`](sorted_linked_list/sorted_linked_list_demo.rs) — Runnable demo binary for the Sorted Linked List

### Setup: Downloading Verus

All files in this repository are verified with **Verus `0.2026.08.30.b432e82`** (which requires **Rust `1.97.1`**).

1. **Install Rust (`rustup`):** Install [`rustup`](https://rustup.rs/) if you don't already have it, then install the required Rust toolchain:
   ```bash
   rustup toolchain install 1.97.1
   ```
2. **Download Verus:** Go to the Verus release page:
   <https://github.com/verus-lang/verus/releases/tag/release%2F0.2026.08.30.b432e82>
3. **Extract and rename the folder:** Under **Assets**, download the `.zip` archive for your platform (Linux, macOS, or Windows). Drag/extract the **entire folder** out of the `.zip` into the root of this repository and rename it to `verus` (so the executable is at `verus/verus` or `verus/verus.exe`, and `.gitignore` ignores it). Keep all files together inside `verus/`—`verus` depends on the accompanying binaries and libraries (`rust_verify`, `z3`, `vstd`, etc.) in the same folder.
4. *(macOS only)* Allow the downloaded binaries past Gatekeeper by running the script inside the extracted folder:
   ```bash
   bash macos_allow_gatekeeper.sh
   ```

### Verifying and Compiling

Run the `verus` binary from the extracted folder (for example, `./verus/verus` or `path/to/verus`).

To **verify only** (without producing a binary):

```bash
./verus/verus treiber_stack/treiber_stack.rs
./verus/verus sorted_linked_list/sorted_linked_list.rs
```

To **verify and compile** a demo into an executable binary inside `target/` (which is ignored by `.gitignore`), pass `--compile --out-dir target`:

```bash
mkdir -p target

# Treiber Stack demo
./verus/verus --compile treiber_stack/treiber_stack_demo.rs --out-dir target
./target/treiber_stack_demo

# Sorted Linked List demo
./verus/verus --compile sorted_linked_list/sorted_linked_list_demo.rs --out-dir target
./target/sorted_linked_list_demo
```
