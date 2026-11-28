# Third-party notices

ECHOMANCER bench contains code and prompts taken from the benchmarks it runs.
Each entry says what was taken, where it is in this repository, what was
changed, and under which licence it is used. Dependencies installed from
package indexes (see `echomancer_bench/pyproject.toml` and
`echomancer_bench/uv.lock`) are not bundled in this repository and keep their own
licences.

**Part of this repository is licensed for non-commercial use only.** The
LOCOMO material below is under CC BY-NC 4.0. Anyone who uses, copies or
redistributes this repository has to respect that for those parts.

## Benchmark datasets: not included

The LongMemEval and LOCOMO datasets are not in this repository.
`uv run echomancer-bench download` fetches them from their publishers
(`echomancer_bench/src/echomancer_bench/datasets.py` holds the URLs); their own
terms apply to the downloaded files.

- `data/longmemeval_s_subset100.txt` is a list of 100 LongMemEval question
  ids (identifiers only, no question text).
- `echomancer_bench/tests/fixtures/mini_locomo.json` and
  `mini_longmemeval.json` are small hand-written fixtures in the two
  datasets' file formats. They are not excerpts of the datasets.

## LOCOMO (CC BY-NC 4.0, non-commercial)

- **What:** the benchmark's question-answering prompts and its lexical scorer.
- **Where:**
  - `echomancer_bench/src/echomancer_bench/answer.py`: `LOCOMO_QA_PROMPT`,
    `LOCOMO_QA_PROMPT_CAT_5` and `LOCOMO_ABSTENTION_LINE`, copied verbatim
    from `task_eval/gpt_utils.py`.
  - `echomancer_bench/src/echomancer_bench/grade.py`: the section "LOCOMO —
    official lexical scoring" (`normalize_answer`, `f1_score`, `f1_multi`,
    the per-category dispatch in `score_locomo_lexical`, the adversarial
    substring rule), ported from `task_eval/evaluation.py`.
- **Source:** LoCoMo, <https://github.com/snap-research/locomo>, by Adyasha
  Maharana, Dong-Ho Lee, Sergey Tulyakov, Mohit Bansal, Francesco Barbieri and
  Yuwei Fang (Snap Research), described in "Evaluating Very Long-Term
  Conversational Memory of LLM Agents" (arXiv:2402.17753).
- **Changes:** the prompts are unchanged. The scorer was rewritten as typed
  functions of this harness with the same scoring behaviour; BLEU-1 and the
  LLM judge next to it are not from LOCOMO.
- **Licence:** Creative Commons Attribution-NonCommercial 4.0 International
  (CC BY-NC 4.0), <https://creativecommons.org/licenses/by-nc/4.0/legalcode>.
  These parts may be used and shared for non-commercial purposes only, with
  this attribution. No warranty is given by the licensor.

## LongMemEval (MIT)

- **What:** the benchmark's judge prompts and its answer prompt.
- **Where:**
  - `echomancer_bench/src/echomancer_bench/grade.py`: `get_anscheck_prompt`, copied
    verbatim from `src/evaluation/evaluate_qa.py`, and the judge protocol
    around it (temperature 0, 10 output tokens, "yes" in the response).
  - `echomancer_bench/src/echomancer_bench/answer.py`: `LONGMEMEVAL_ANSWER_PROMPT`,
    copied verbatim from `src/generation/run_generation.py`.
- **Source:** LongMemEval, <https://github.com/xiaowu0162/LongMemEval>,
  described in "LongMemEval: Benchmarking Chat Assistants on Long-Term
  Interactive Memory" (arXiv:2410.10813).
- **Changes:** none to the prompt texts.
- **Licence:** MIT.

    MIT License

    Copyright (c) 2024 Di Wu

    Permission is hereby granted, free of charge, to any person obtaining a copy
    of this software and associated documentation files (the "Software"), to deal
    in the Software without restriction, including without limitation the rights
    to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
    copies of the Software, and to permit persons to whom the Software is
    furnished to do so, subject to the following conditions:

    The above copyright notice and this permission notice shall be included in all
    copies or substantial portions of the Software.

    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
    IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
    FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
    AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
    LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
    OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
    SOFTWARE.

## EMem (MIT)

- **What:** the memory-unit extraction prompt, printed in a design document.
- **Where:** `docs/extraction-design.md`, the section that prints the
  extraction prompt and its one-shot exemplar (the same prompt ships in
  ECHOMANCER as `_EXTRACTION_GUIDE` and its exemplar).
- **Source:** EMem, <https://github.com/KevinSRR/EMem>, described in
  "A Simple Yet Strong Baseline for Long-Term Conversational Memory of LLM
  Agents" (arXiv:2511.17208).
- **Changes:** adapted, not copied whole: the framing and the rules on
  self-contained units, reference resolution, coverage and absolute dates
  follow EMem's extraction prompt; the other rules and the output format were
  written for ECHOMANCER. The exemplar follows EMem's scenario.
- **Licence:** MIT.

    MIT License

    Copyright (c) 2025 Sizhe Zhou

    Permission is hereby granted, free of charge, to any person obtaining a copy
    of this software and associated documentation files (the "Software"), to deal
    in the Software without restriction, including without limitation the rights
    to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
    copies of the Software, and to permit persons to whom the Software is
    furnished to do so, subject to the following conditions:

    The above copyright notice and this permission notice shall be included in all
    copies or substantial portions of the Software.

    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
    IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
    FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
    AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
    LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
    OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
    SOFTWARE.

## mem0 memory-benchmarks (Apache-2.0)

- **What:** the binary CORRECT / WRONG judge prompt for LOCOMO answers.
- **Where:** `echomancer_bench/src/echomancer_bench/grade.py`: `LOCOMO_JUDGE_PROMPT`
  and the judge function that uses it.
- **Source:** mem0 memory-benchmarks,
  <https://github.com/mem0ai/memory-benchmarks>
  (`benchmarks/locomo/prompts.py`). Copyright 2025 Mem0.ai.
- **Changes:** the prompt is adapted from the mem0 judge prompt: the rules
  were reworded and shortened, and the answer format was changed to a single
  CORRECT or WRONG label. The source repository has no NOTICE file.
- **Licence:** Apache License, Version 2.0. A copy follows.

                                     Apache License
                               Version 2.0, January 2004
                            http://www.apache.org/licenses/

       TERMS AND CONDITIONS FOR USE, REPRODUCTION, AND DISTRIBUTION

       1. Definitions.

          "License" shall mean the terms and conditions for use, reproduction,
          and distribution as defined by Sections 1 through 9 of this document.

          "Licensor" shall mean the copyright owner or entity authorized by
          the copyright owner that is granting the License.

          "Legal Entity" shall mean the union of the acting entity and all
          other entities that control, are controlled by, or are under common
          control with that entity. For the purposes of this definition,
          "control" means (i) the power, direct or indirect, to cause the
          direction or management of such entity, whether by contract or
          otherwise, or (ii) ownership of fifty percent (50%) or more of the
          outstanding shares, or (iii) beneficial ownership of such entity.

          "You" (or "Your") shall mean an individual or Legal Entity
          exercising permissions granted by this License.

          "Source" form shall mean the preferred form for making modifications,
          including but not limited to software source code, documentation
          source, and configuration files.

          "Object" form shall mean any form resulting from mechanical
          transformation or translation of a Source form, including but
          not limited to compiled object code, generated documentation,
          and conversions to other media types.

          "Work" shall mean the work of authorship, whether in Source or
          Object form, made available under the License, as indicated by a
          copyright notice that is included in or attached to the work
          (an example is provided in the Appendix below).

          "Derivative Works" shall mean any work, whether in Source or Object
          form, that is based on (or derived from) the Work and for which the
          editorial revisions, annotations, elaborations, or other modifications
          represent, as a whole, an original work of authorship. For the purposes
          of this License, Derivative Works shall not include works that remain
          separable from, or merely link (or bind by name) to the interfaces of,
          the Work and Derivative Works thereof.

          "Contribution" shall mean any work of authorship, including
          the original version of the Work and any modifications or additions
          to that Work or Derivative Works thereof, that is intentionally
          submitted to Licensor for inclusion in the Work by the copyright owner
          or by an individual or Legal Entity authorized to submit on behalf of
          the copyright owner. For the purposes of this definition, "submitted"
          means any form of electronic, verbal, or written communication sent
          to the Licensor or its representatives, including but not limited to
          communication on electronic mailing lists, source code control systems,
          and issue tracking systems that are managed by, or on behalf of, the
          Licensor for the purpose of discussing and improving the Work, but
          excluding communication that is conspicuously marked or otherwise
          designated in writing by the copyright owner as "Not a Contribution."

          "Contributor" shall mean Licensor and any individual or Legal Entity
          on behalf of whom a Contribution has been received by Licensor and
          subsequently incorporated within the Work.

       2. Grant of Copyright License. Subject to the terms and conditions of
          this License, each Contributor hereby grants to You a perpetual,
          worldwide, non-exclusive, no-charge, royalty-free, irrevocable
          copyright license to reproduce, prepare Derivative Works of,
          publicly display, publicly perform, sublicense, and distribute the
          Work and such Derivative Works in Source or Object form.

       3. Grant of Patent License. Subject to the terms and conditions of
          this License, each Contributor hereby grants to You a perpetual,
          worldwide, non-exclusive, no-charge, royalty-free, irrevocable
          (except as stated in this section) patent license to make, have made,
          use, offer to sell, sell, import, and otherwise transfer the Work,
          where such license applies only to those patent claims licensable
          by such Contributor that are necessarily infringed by their
          Contribution(s) alone or by combination of their Contribution(s)
          with the Work to which such Contribution(s) was submitted. If You
          institute patent litigation against any entity (including a
          cross-claim or counterclaim in a lawsuit) alleging that the Work
          or a Contribution incorporated within the Work constitutes direct
          or contributory patent infringement, then any patent licenses
          granted to You under this License for that Work shall terminate
          as of the date such litigation is filed.

       4. Redistribution. You may reproduce and distribute copies of the
          Work or Derivative Works thereof in any medium, with or without
          modifications, and in Source or Object form, provided that You
          meet the following conditions:

          (a) You must give any other recipients of the Work or
              Derivative Works a copy of this License; and

          (b) You must cause any modified files to carry prominent notices
              stating that You changed the files; and

          (c) You must retain, in the Source form of any Derivative Works
              that You distribute, all copyright, patent, trademark, and
              attribution notices from the Source form of the Work,
              excluding those notices that do not pertain to any part of
              the Derivative Works; and

          (d) If the Work includes a "NOTICE" text file as part of its
              distribution, then any Derivative Works that You distribute must
              include a readable copy of the attribution notices contained
              within such NOTICE file, excluding those notices that do not
              pertain to any part of the Derivative Works, in at least one
              of the following places: within a NOTICE text file distributed
              as part of the Derivative Works; within the Source form or
              documentation, if provided along with the Derivative Works; or,
              within a display generated by the Derivative Works, if and
              wherever such third-party notices normally appear. The contents
              of the NOTICE file are for informational purposes only and
              do not modify the License. You may add Your own attribution
              notices within Derivative Works that You distribute, alongside
              or as an addendum to the NOTICE text from the Work, provided
              that such additional attribution notices cannot be construed
              as modifying the License.

          You may add Your own copyright statement to Your modifications and
          may provide additional or different license terms and conditions
          for use, reproduction, or distribution of Your modifications, or
          for any such Derivative Works as a whole, provided Your use,
          reproduction, and distribution of the Work otherwise complies with
          the conditions stated in this License.

       5. Submission of Contributions. Unless You explicitly state otherwise,
          any Contribution intentionally submitted for inclusion in the Work
          by You to the Licensor shall be under the terms and conditions of
          this License, without any additional terms or conditions.
          Notwithstanding the above, nothing herein shall supersede or modify
          the terms of any separate license agreement you may have executed
          with Licensor regarding such Contributions.

       6. Trademarks. This License does not grant permission to use the trade
          names, trademarks, service marks, or product names of the Licensor,
          except as required for reasonable and customary use in describing the
          origin of the Work and reproducing the content of the NOTICE file.

       7. Disclaimer of Warranty. Unless required by applicable law or
          agreed to in writing, Licensor provides the Work (and each
          Contributor provides its Contributions) on an "AS IS" BASIS,
          WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or
          implied, including, without limitation, any warranties or conditions
          of TITLE, NON-INFRINGEMENT, MERCHANTABILITY, or FITNESS FOR A
          PARTICULAR PURPOSE. You are solely responsible for determining the
          appropriateness of using or redistributing the Work and assume any
          risks associated with Your exercise of permissions under this License.

       8. Limitation of Liability. In no event and under no legal theory,
          whether in tort (including negligence), contract, or otherwise,
          unless required by applicable law (such as deliberate and grossly
          negligent acts) or agreed to in writing, shall any Contributor be
          liable to You for damages, including any direct, indirect, special,
          incidental, or consequential damages of any character arising as a
          result of this License or out of the use or inability to use the
          Work (including but not limited to damages for loss of goodwill,
          work stoppage, computer failure or malfunction, or any and all
          other commercial damages or losses), even if such Contributor
          has been advised of the possibility of such damages.

       9. Accepting Warranty or Additional Liability. While redistributing
          the Work or Derivative Works thereof, You may choose to offer,
          and charge a fee for, acceptance of support, warranty, indemnity,
          or other liability obligations and/or rights consistent with this
          License. However, in accepting such obligations, You may act only
          on Your own behalf and on Your sole responsibility, not on behalf
          of any other Contributor, and only if You agree to indemnify,
          defend, and hold each Contributor harmless for any liability
          incurred by, or claims asserted against, such Contributor by reason
          of your accepting any such warranty or additional liability.

       END OF TERMS AND CONDITIONS

       APPENDIX: How to apply the Apache License to your work.

          To apply the Apache License to your work, attach the following
          boilerplate notice, with the fields enclosed by brackets "[]"
          replaced with your own identifying information. (Don't include
          the brackets!)  The text should be enclosed in the appropriate
          comment syntax for the file format. We also recommend that a
          file or class name and description of purpose be included on the
          same "printed page" as the copyright notice for easier
          identification within third-party archives.

       Copyright [yyyy] [name of copyright owner]

       Licensed under the Apache License, Version 2.0 (the "License");
       you may not use this file except in compliance with the License.
       You may obtain a copy of the License at

           http://www.apache.org/licenses/LICENSE-2.0

       Unless required by applicable law or agreed to in writing, software
       distributed under the License is distributed on an "AS IS" BASIS,
       WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
       See the License for the specific language governing permissions and
       limitations under the License.
