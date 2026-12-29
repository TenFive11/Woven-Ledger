Woven Census / Byzantine Audit — Every File in One Markdown Source
Generated 13 November 2026. The original PDF and PNG remain binary files in the ZIP; the PDF is represented below by page-by-page extracted text, PNG images by byte count and SHA-256. All other text, code, notebook JSON and proof sources are represented verbatim in separate fenced sections.
Status: This is an experimental quorum/certificate/state-verification programme, NOT a production Byzantine consensus implementation. Source manuscripts, prior V3 and policy V01 were not edited.
Archive entries: 62 (including this flat Markdown and manifest); source files: 60; manifest entries: 60.
File index
|# |Original relative path                           |Bytes |SHA-256                                                           |Representation     | |-:|-------------------------------------------------|-----:|------------------------------------------------------------------|-------------------| |1 |`README.md`                                      |3088  |`2dbb9770d801b3c7ff88089d89636d07fe231e38f58293e177eff59814a6b536`|Exact UTF-8 text   | |2 |`baseline_v3/requirements.txt`                   |88    |`01afc43af381f4c42cfd28b176541c88b0772d6e2c4581b54377376b323cab6c`|Exact UTF-8 text   | |3 |`baseline_v3/src/information_theory.py`          |2402  |`6d5f364e4eb1e3da92c18486ae31808ef6ef60d9e9c180c794834028a944ee1f`|Exact UTF-8 text   | |4 |`baseline_v3/src/math_analysis.py`               |4145  |`bf027a5b231a47a4581bb82d24844711001531cb9b3a6f66caa5ec2f4559b945`|Exact UTF-8 text   | |5 |`baseline_v3/src/wave_scheduler.py`              |1483  |`ba34463f86674963e6b4959c0d9d3b001e2efca2ea76e8de2a54b56e05c2b675`|Exact UTF-8 text   | |6 |`baseline_v3/src/woven_safe.py`                  |16919 |`c74e1f55d99a17e4dbbf48fb79e2009572f32495423e07db32cc55ec0df82474`|Exact UTF-8 text   | |7 |`baseline_v3/tests/test_adversarial_extended.py` |11072 |`83b996f0ae84f4eb6436da3860cc3156573e43c8de97d58747c5420bf1abc3f5`|Exact UTF-8 text   | |8 |`baseline_v3/tests/test_math_extensions.py`      |938   |`55c003aa1e82f949c6d58d7ab70b478fbef2f4f69572cd3af97d1148e64b5875`|Exact UTF-8 text   | |9 |`baseline_v3/tests/test_woven_safe.py`           |11054 |`138e912cfe47f6a741bf561c15d60a5a2f433566ddd150695fc9b51d0a4fa6f6`|Exact UTF-8 text   | |10|`docs/ADVERSARIAL_CLAIM_LEDGER.csv`              |13811 |`641090c48244e51f599e4801ebdd503dc6ca3559ba68b15ec87eeedebcf6c390`|Exact UTF-8 text   | |11|`docs/ENGINEERING_DEFECT_AND_REPAIR_LOG.md`      |6039  |`7ba6ceb5cd0a68f1ebe0c8ec3418fcc334a719ed5cfac37ff86e52ee68628bfa`|Exact UTF-8 text   | |12|`docs/REPRODUCE.md`                              |3946  |`7e343a904840617a7551c39ebd7c7702482ea7bcbcb3bcf486a0eb2194b20119`|Exact UTF-8 text   | |13|`docs/WOVEN_CENSUS_THEOREM_PAPER.md`             |27810 |`827db0a28fce5091c77635ff699c91167f8c7d8b3cd31cd2f6cb07e13f586811`|Exact UTF-8 text   | |14|`docs/WOVEN_CENSUS_THEOREM_PAPER.pdf`            |230695|`4ff6ecad091dd51ac4a82fa63c283bb7ac4ed1975c356c342fc1fe4855bf049f`|PDF page text      | |15|`figures/EXACT_KEY_OVERLAP_THRESHOLD.png`        |59061 |`f8906eb4cbeb56f7ec79bd3e9145d7232c7c882f4e89a7eb89cce7cc9b52f18c`|Image metadata only| |16|`figures/EXACT_MODEL_RISK_CURVES.png`            |80357 |`2afee30b11f7fbf7cf20a9c18510900ad92361e9227c593ec5d3e8a8c0b71c46`|Image metadata only| |17|`logs/BASELINE_V3_57_TESTS.txt`                  |99    |`27a3532517b41555165d1114d5b264ec01240a451f7eb5a7dd29746606f6145d`|Exact UTF-8 text   | |18|`logs/EXPERIMENTS_CONSOLE.txt`                   |1025  |`736ab2613bc12df8d257a37b8b9a4498ab1d28d19419223de9e7a50893c0ce25`|Exact UTF-8 text   | |19|`logs/FIGURE_RENDER.txt`                         |167   |`6451940565e0b161d8c6cd6f7a658c775af73fe48e38ea255ee84db8f290b60f`|Exact UTF-8 text   | |20|`logs/NEW_CENSUS_BRIDGE_TESTS.txt`               |340   |`130125d2d12c4fcf8210a2ea73a74865c8aa167f8264a7f6969c7241ed31fd0e`|Exact UTF-8 text   | |21|`logs/ORIGINAL_V3_BASELINE_TESTS.txt`            |99    |`eab0a78a2394fa2371381ea7f95321315948a5c245341aaa97e4c06fe05c794a`|Exact UTF-8 text   | |22|`logs/PDF_STDERR.txt`                            |0     |`e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855`|Exact UTF-8 text   | |23|`logs/PDF_STDOUT.txt`                            |0     |`e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855`|Exact UTF-8 text   | |24|`logs/VERIFY_SIGNED_FORK_EVIDENCE.txt`           |769   |`f9f3d0146bac6ca727beabf9f9b4deba94c477e6b1bea1d6138cb41dda65500c`|Exact UTF-8 text   | |25|`notebook/WOVEN_CENSUS_EXECUTED.ipynb`           |13432 |`4a3e78bb45bc6e1ea21cd811c723bbc2d3a1f0603efe7934685a5893d2efb23d`|Exact UTF-8 text   | |26|`qa/PDF_CONTACT.png`                             |801063|`0288f201db9c2fc9d419b1a99ea26b3d9745dc346268aeebcb90c0580a60189b`|Image metadata only| |27|`requirements.txt`                               |83    |`2b84612254ccced91a1cfc52dbb1bf8b5e155929bca23c3bfdc6736de9b950a8`|Exact UTF-8 text   | |28|`results/ACTUAL_SIGNED_FORK_COUNTEREXAMPLES.json`|21504 |`94c0c494b2ffe3893f5f17c146cd210d291379fc7b65f43da01bc619e98ce994`|Exact UTF-8 text   | |29|`results/ADVERSARIAL_SUMMARY.json`               |923   |`4802a9559df35160c0cce5566b7c72179029592b46bc7f8f67161bc0087a44d8`|Exact UTF-8 text   | |30|`results/BASELINE_V3_TESTS_JUNIT.xml`            |6560  |`aa167996b99d8c99d0251df8a717ffd3b22a724f6b4db4fae0ed9d1606a852ed`|Exact UTF-8 text   | |31|`results/EXACT_QUORUM_CENSUS.json`               |2663  |`52ef823bfb279fe5e66a0ab6be93db934cd3a29e7bca99f4b94a955a61fa54dc`|Exact UTF-8 text   | |32|`results/EXECUTION_SUMMARY.json`                 |1024  |`5040f455d5b0780bace2d7741722cad143a4e2a501d639fbc797a7ebd2ef5829`|Exact UTF-8 text   | |33|`results/FINAL_VERIFICATION_SUMMARY.json`        |1367  |`88cc85ef05e6bb32dec78a657b1e77c602e05a4ffde68a28c467300d08a53742`|Exact UTF-8 text   | |34|`results/NOTEBOOK_EXECUTION.json`                |99    |`02f55223e2586be5993b1d8951a9a00f041b17cee970037529800b6ede2fbef1`|Exact UTF-8 text   | |35|`results/PROVENANCE.json`                        |578   |`24bfe4d46368d5dd761601077d2aa255628feb89fe1bd96462269cf03900f38c`|Exact UTF-8 text   | |36|`results/SINGLE_PROCESS_EXECUTION_TRACE.json`    |10338 |`b4583074f0d1d475cc94456eb940806b88bb6d18bd558bb5e61f3462d5fbdca7`|Exact UTF-8 text   | |37|`results/V4_NEW_TESTS_JUNIT.xml`                 |26903 |`aea7b21cc331a320e83034e337d9b2ca28445e69b4669aebd938f75f178bd01f`|Exact UTF-8 text   | |38|`source_unchanged/woven_policy_v01.py`           |12311 |`1ba1e94dcb11270c4b81ae65e5f25c19ccfeac3983cb5b7b6c41d2b6ec7ad21d`|Exact UTF-8 text   | |39|`source_unchanged/woven_safe_v3.py`              |16919 |`c74e1f55d99a17e4dbbf48fb79e2009572f32495423e07db32cc55ec0df82474`|Exact UTF-8 text   | |40|`src/build_attack_matrix.py`                     |7893  |`04a2d3fd4ce770d71bc73f4fcfd1be5ec13c02e58a626363c3d55ee64b9fb062`|Exact UTF-8 text   | |41|`src/build_notebook.py`                          |5784  |`b280c9000170d04d9f7c1d81a84ced775ae5188376bbf1c86ae11950839903d7`|Exact UTF-8 text   | |42|`src/census_math.py`                             |4575  |`8ba0c69e44d39957259395208201191758e43206e63122d560092609c7f4fcb7`|Exact UTF-8 text   | |43|`src/delivery_simulator.py`                      |4678  |`7bd59225bb72969fdb673bd0f8e9c51750733e60d0d91a961ebc452aa88bd71a`|Exact UTF-8 text   | |44|`src/experiments.py`                             |4850  |`e60fd599fccb8b2f478de3acf6ef35bbd668e77e583ff1ea16777c1e55f99a2a`|Exact UTF-8 text   | |45|`src/operator_census.py`                         |1789  |`b1fb778b511ed91e2fb080cebbf740e710f7bf9ed11b6cc5f080e0247ba49126`|Exact UTF-8 text   | |46|`src/pack_release.py`                            |5093  |`1c80533b794229964e5261c28a683f2189dc15e5fc6371e4cc089a4193165cb9`|Exact UTF-8 text   | |47|`src/plot_figures.py`                            |1539  |`c62f74ff01d0c4a33117b0b638d1639a389bcf6e287812d3a38f0693c891ffb6`|Exact UTF-8 text   | |48|`src/produce_release.py`                         |3350  |`57781d37868182b4496cdda05a5324f263958a261042c33533bde92f8810bbea`|Exact UTF-8 text   | |49|`src/verify_signed_evidence.py`                  |2027  |`dfd761ab47b4a5bb46c1f6a6f8db0f24ae40a7a06ed26cbd7cb5f4afd4add006`|Exact UTF-8 text   | |50|`src/weighted_census.py`                         |2932  |`661c111284b1f304077fc9ab89fd9d66b9cfbafb14078a667758906bb1df4cab`|Exact UTF-8 text   | |51|`src/woven_census_bridge.py`                     |10672 |`7c5a1d44b9288f38e9ced568a7242668ed6ae864aba6236bcbc9c37d1cb97b6a`|Exact UTF-8 text   | |52|`tests/conftest.py`                              |171   |`68adc4ab11a2f36af618c740fa4ff26b9a22613a5cc4fdeb6518767161b8d7b6`|Exact UTF-8 text   | |53|`tests/test_bridge.py`                           |9035  |`4d097f02f2dabbdeda35508b63ef1486d322615c3ea05e85dd0005f583fd8025`|Exact UTF-8 text   | |54|`tests/test_byzantine_counterexamples.py`        |9219  |`a3fe52a86254f6dbfe111acc01448a61301ec6f0726bc63cae565252741b28eb`|Exact UTF-8 text   | |55|`tests/test_census_math.py`                      |3603  |`e5cfea4b3e8ba2012ee01f56e0cb901bae590110b32adafff06ba37fcce07fd1`|Exact UTF-8 text   | |56|`tests/test_epoch_without_handoff.py`            |1526  |`4f514619a2cabe7f51961db4ccddd502cb7ab21145eb444fce43fcf5065f267f`|Exact UTF-8 text   | |57|`tests/test_operator_census.py`                  |1293  |`65a06c0be090022e6d74693b5d7b67f758217c73177e6b5b9e7a8e62d77c5055`|Exact UTF-8 text   | |58|`tests/test_randomized_attacks.py`               |3924  |`91697aa2ec14c76a130953f0255de94f74e6df7abe3af0f081b393013f1bbb3a`|Exact UTF-8 text   | |59|`tests/test_simulated_network.py`                |3334  |`14588ea199c47e212fc250a8f3b2db47f68063a150433417c23d5a6f1a433379`|Exact UTF-8 text   | |60|`tests/test_weighted_census.py`                  |1782  |`d15a94e0cab80e7a557e88fe906ef8dcf16462c6df04368eae7c0044cac94508`|Exact UTF-8 text   | |61|`MANIFEST_SHA256.csv`                            |6820  |`0d1de7881339153b7ccaab883ac41849d0fbdab47fe2a64a605ef6f751b2b418`|Exact UTF-8 text   |
￼
Full file representations
File 01 — README.md
Original byte size: 3088 Original SHA-256: 2dbb9770d801b3c7ff88089d89636d07fe231e38f58293e177eff59814a6b536 Representation: Exact UTF-8 text
# Woven Ledger Census — Proof, Counterproof, and Executable State-Machine Audit

**13 November 2026.** Self-contained research package, not a production blockchain or authorized manuscript revision. This project is a bounded successor to the earlier V3 certificate verifier and geometric policy interpreter, both included unchanged.

## Direct entry points

- **Mathematical paper:** `docs/WOVEN_CENSUS_THEOREM_PAPER.md` and matching 10-page PDF (26 numbered equations, twelve T-results).
- **Executable V4 reference:** `src/woven_census_bridge.py`, `source_unchanged/woven_safe_v3.py`, `source_unchanged/woven_policy_v01.py`.
- **Exact census tools:** `src/census_math.py`, `src/weighted_census.py`, `src/operator_census.py`.
- **Limited network simulator:** `src/delivery_simulator.py` (not an asynchronous BFT protocol).
- **Reproduction commands:** `docs/REPRODUCE.md`.
- **Adversarial source tests:** `tests/`, `baseline_v3/tests/`, full logs in `logs/`, XML in `results/`.
- **Raw signed equivocation evidence and independent verifier:** `results/ACTUAL_SIGNED_FORK_COUNTEREXAMPLES.json`, `src/verify_signed_evidence.py`, `logs/VERIFY_SIGNED_FORK_EVIDENCE.txt`.
- **Executed notebook:** `notebook/WOVEN_CENSUS_EXECUTED.ipynb`.
- **Error and correction ledger:** `docs/ENGINEERING_DEFECT_AND_REPAIR_LOG.md`.
- **Hypothesis/attack index:** `docs/ADVERSARIAL_CLAIM_LEDGER.csv` (61 tests/challenges organized into 12 claim groups).
- **Single copy-and-paste flat Markdown:** `WOVEN_CENSUS_ALL_SOURCES_FLAT.md` (all source/document text plus descriptions of binary images/PDF).

## The decisive findings

| Claim | Disposition |
|---|---|
| Static per-axis quorum intersection | **Proved** by sets; rechecked exhaustively |
| Exact dual-axis minimum corrupted signing-key census | **Proved** with a sharp construction; verified by enumeration |
| Actual two conflicting QCs above the bound | **Demonstrated** with real signed evidence; does not contradict theorem |
| Distinct keys imply distinct operators | **Disproved** by one-operator, four-key counterexample |
| Weighted overlap lower bound is always attainable | **Disproved** by `(4,1,1,1)` quorum-5 example |
| Deterministic typed resource and geometry application | **Executed** with 24 valid signed successive waves |
| A census of signed votes alone guarantees termination | **Disproved** by all-honest vote split |
| V3 supports Byzantine view change and epochs | **Not implemented**; remains a blocking defect |
| Agreement on legal rights or physical thread dynamics | **Not proved** |

## Exact verified source preservation

The manuscript and frozen Chapter 15 remain unchanged. The Woven Ledger V3 archive remains unchanged, including its `src/woven_safe.py` source; the new V4 bridge is separate. See `docs/REPRODUCE.md` and `results/PROVENANCE.json` for checksum values.

**Disposition:** GO for mathematical publication clearly labeled *conditional certificate safety*; **NO-GO** for a public statement that this is a finished eventually terminating BFT consensus protocol or a production financial/rights ledger.
File 02 — baseline_v3/requirements.txt
Original byte size: 88 Original SHA-256: 01afc43af381f4c42cfd28b176541c88b0772d6e2c4581b54377376b323cab6c Representation: Exact UTF-8 text
cryptography>=42
pytest>=8
matplotlib>=3.8
nbformat>=5.9
nbclient>=0.10
ipykernel>=6.20
File 03 — baseline_v3/src/information_theory.py
Original byte size: 2402 Original SHA-256: 6d5f364e4eb1e3da92c18486ae31808ef6ef60d9e9c180c794834028a944ee1f Representation: Exact UTF-8 text
"""Finite-distribution mutual-information counterexample and sufficient condition.
All probabilities are synthetic mathematical examples, not empirical measurements.
"""
from math import log2
from itertools import product, combinations
import json

def H(outcomes):
    return -sum(p*log2(p) for p in outcomes.values() if p>0)

def marginal(dist,coords):
    out={}
    for point,p in dist.items():
        k=tuple(point[i] for i in coords);out[k]=out.get(k,0)+p
    return out

def information(dist,X,Y):
    X=tuple(X);Y=tuple(Y)
    return H(marginal(dist,X))+H(marginal(dist,Y))-H(marginal(dist,X+Y))

def conditional_MI(dist,X,Y,Z):
    X=tuple(X);Y=tuple(Y);Z=tuple(Z)
    return H(marginal(dist,X+Z))+H(marginal(dist,Y+Z))-H(marginal(dist,Z))-H(marginal(dist,X+Y+Z))

def xor_example():
    # Point order: X1, X2, Y. Independent fair inputs, Y = XOR.
    d={(x1,x2,x1^x2):.25 for x1,x2 in product((0,1),repeat=2)}
    r={'I_X1_Y':information(d,[0],[2]),'I_X2_Y':information(d,[1],[2]),
       'I_X1_X2_Y':information(d,[0,1],[2]),'I_X2_Y_given_X1':conditional_MI(d,[1],[2],[0])}
    assert abs(r['I_X1_Y'])<1e-12 and abs(r['I_X2_Y_given_X1']-1)<1e-12
    return r

def independent_noisy_signals(error=0.2,n=3):
    # Y fair; Xi=Y XOR independent Bernoulli(error) noises; point order Xi...,Y.
    d={}
    for x in product((0,1),repeat=n):
        for y in (0,1):
            p=.5
            for xi in x:p*=error if xi!=y else (1-error)
            d[x+(y,)]=p
    def info(sub):return information(d,sub,[n])
    checks=[]
    for i in range(n):
        others=[j for j in range(n) if j!=i]
        for size in range(n):
            for A in combinations(others,size):
                inc_A=info(tuple(A)+(i,))-info(A)
                for size2 in range(size+1,n):
                    for B in combinations(others,size2):
                        if set(A)<=set(B):
                            inc_B=info(tuple(B)+(i,))-info(B)
                            checks.append(inc_A+1e-12>=inc_B)
    assert all(checks)
    return {'error':error,'signals':n,'I_each':info((0,)),'I_all':info(tuple(range(n))),
            'diminishing_returns_inequalities_tested':len(checks),'all_hold':all(checks),
            'premise':'signals conditionally independent given target Y'}

if __name__=='__main__':print(json.dumps({'XOR':xor_example(),'conditional_independence':independent_noisy_signals()},indent=2))
File 04 — baseline_v3/src/math_analysis.py
Original byte size: 4145 Original SHA-256: bf027a5b231a47a4581bb82d24844711001531cb9b3a6f66caa5ec2f4559b945 Representation: Exact UTF-8 text
"""Exact combinatorial Woven Ledger safety/availability bounds.
No consensus protocol is executed; probabilities apply only to the declared
committee sampling model. Disjoint and identical committees are distinct.
"""
from __future__ import annotations
from fractions import Fraction
from math import comb
import itertools,json

def C(n,k):
    return comb(n,k) if 0<=k<=n else 0

def f_of(n):
    if n<1:raise ValueError('committee size')
    return (n-1)//3

def q_of(n):return n-f_of(n)

def bounds(n,f,q):
    """q votes are available if at least q responsive signers. Intersection lower bound."""
    return {'n':n,'f':f,'q':q,'min_intersection':max(0,2*q-n),
            'fork_free_with_honest_no_double_sign':2*q-n>f,
            'worst_case_silent_faults_allow_commit':n-f>=q,
            'unanimity_required':q==n}

def hypergeom(N,B,n,x):
    if not (0<=B<=N and 0<=n<=N): raise ValueError('population constraints')
    return Fraction(C(B,x)*C(N-B,n-x),C(N,n))

def disjoint_risk(N,B,nw,ne):
    """Fixed B Byzantine out of N; two ordered committees sampled WITHOUT replacement, disjoint."""
    if not (0<=B<=N and nw>0 and ne>0 and nw+ne<=N):raise ValueError('sampling requirements')
    fw,fe=f_of(nw),f_of(ne)
    p_w_bad=Fraction(0);p_e_bad=Fraction(0);p_both_bad=Fraction(0);p_both_good=Fraction(0)
    weights=[]
    for x in range(nw+1):
        first=hypergeom(N,B,nw,x)
        for y in range(ne+1):
            second=hypergeom(N-nw,B-x,ne,y) if 0<=B-x<=N-nw else Fraction(0)
            prob=first*second
            if prob==0:continue
            weights.append((x,y,prob))
            if x>fw:p_w_bad+=prob
            if y>fe:p_e_bad+=prob
            if x>fw and y>fe:p_both_bad+=prob
            if x<=fw and y<=fe:p_both_good+=prob
    assert sum((p for _,_,p in weights),Fraction(0))==1
    assert p_w_bad==sum((hypergeom(N,B,nw,x) for x in range(fw+1,nw+1)),Fraction(0))
    p_any_bad=p_w_bad+p_e_bad-p_both_bad
    assert p_both_good+p_any_bad==1
    return {'N':N,'B':B,'nw':nw,'ne':ne,'fw':fw,'fe':fe,'qw':q_of(nw),'qe':q_of(ne),
            'single_warp_unsafe':float(p_w_bad),'single_weft_unsafe':float(p_e_bad),
            'both_unsafe_fork_possible_upper_event':float(p_both_bad),
            'any_unsafe_orthogonal_availability_fails_worst_case':float(p_any_bad),
            'both_healthy_orthogonal_quorum_possible':float(p_both_good),
            'caution':'Unsafe count is a capability condition, not an actual fork; quorum possible is not progress.'}

def identical_risk(N,B,n):
    # Exact same committee used twice: no independence gained.
    f=f_of(n);pbad=sum((hypergeom(N,B,n,x) for x in range(f+1,n+1)),Fraction(0))
    return {'N':N,'B':B,'n':n,'both_unsafe_same_as_single':float(pbad),
            'both_healthy':float(1-pbad),'same_physical_keys':'No independent two-axis security.'}

def enumerate_fault_certs(n,f,q):
    """For all f-or-fewer equivocators, are there two conflicting signer quorums?"""
    quorums=[set(t) for t in itertools.combinations(range(n),q)]
    maxbad=0;witness=None
    for i,one in enumerate(quorums):
        for two in quorums[i:]:
            intersection=one&two
            maxbad=max(maxbad,len(intersection))
            if len(intersection)<=f:
                witness=(sorted(one),sorted(two),sorted(intersection));break
        if witness:break
    return {'n':n,'f':f,'q':q,'quorums':len(quorums),'safe_under_fault_bound':witness is None,
            'counterexample':witness,'theorem_min_intersection':max(0,2*q-n)}

def distribution_grid(N=60,nw=10,ne=10):
    return [disjoint_risk(N,B,nw,ne) for B in range(N+1)]

if __name__=='__main__':
    configurations=[(30,8,10,10),(100,25,10,10),(50,15,10,10),(20,6,10,10)]
    report={'point_cases':[disjoint_risk(*v) for v in configurations],
        'identical':[identical_risk(N,B,nw) for N,B,nw,ne in configurations],
        'quorum':[bounds(n,f_of(n),q_of(n)) for n in (1,4,7,10,20)],
        'undersized_quorum':[enumerate_fault_certs(4,1,2),enumerate_fault_certs(7,2,4)],
        'exhaustive':[enumerate_fault_certs(n,f_of(n),q_of(n)) for n in (4,7,10)]}
    print(json.dumps(report,indent=2))
File 05 — baseline_v3/src/wave_scheduler.py
Original byte size: 1483 Original SHA-256: ba34463f86674963e6b4959c0d9d3b001e2efca2ea76e8de2a54b56e05c2b675 Representation: Exact UTF-8 text
"""Deterministic, conflict-free grouping of signed intents. Not a consensus protocol.
The returned lanes define batches that MAY be proposed in consecutive waves.
No claim is made that greedy coloring is globally optimal or fair under censorship.
"""
from __future__ import annotations

def touched(intent):
    return frozenset(t.resource for t in intent.transfers)

def first_fit_lanes(intents):
    items=sorted(intents,key=lambda it:it.digest())
    if len({it.digest() for it in items})!=len(items):raise ValueError('duplicate intents')
    lanes=[]; used=[]
    for item in items:
        touches=touched(item)
        for i,occupied in enumerate(used):
            if not (touches & occupied):
                lanes[i].append(item);used[i] |= set(touches);break
        else:
            lanes.append([item]);used.append(set(touches))
    return tuple(tuple(group) for group in lanes)

def conflict_graph(intents):
    items=tuple(sorted(intents,key=lambda x:x.digest()))
    edges=[]
    for i in range(len(items)):
        for j in range(i+1,len(items)):
            if touched(items[i])&touched(items[j]):edges.append((i,j))
    return {'vertices':len(items),'edges':edges,'edge_count':len(edges)}

def validate_lane(lane):
    occupied=set()
    for item in lane:
        r=touched(item)
        if occupied&r:return False
        occupied|=r
    return True

if __name__=='__main__': print('Deterministic first-fit scheduler; certificates needed for actual commitment.')
File 06 — baseline_v3/src/woven_safe.py
Original byte size: 16919 Original SHA-256: c74e1f55d99a17e4dbbf48fb79e2009572f32495423e07db32cc55ec0df82474 Representation: Exact UTF-8 text
"""WovenLedger V3: certificate/authorization verification reference, NOT a live BFT protocol.

BFT safety is conditional on <1/3 Byzantine *per committee*, durable per-slot
honest no-double-sign, trusted static genesis/keys, correct cryptography, and
validated parent certificates. It does not implement leader election, networking,
view change, cross-shard 2PC, key custody, or unconditional liveness.
"""
from __future__ import annotations
from dataclasses import dataclass, asdict
from types import MappingProxyType
from typing import Mapping, Sequence
from pathlib import Path
import hashlib, json, sqlite3
from cryptography.hazmat.primitives.asymmetric.ed25519 import Ed25519PrivateKey, Ed25519PublicKey
from cryptography.exceptions import InvalidSignature

PROTOCOL = 'WOVEN_SAFE_V3_STATIC_EPOCH'

class InvalidMove(ValueError): pass
class InvalidCertificate(ValueError): pass
class DoubleVote(ValueError): pass

def canonical(x):
    return json.dumps(x, sort_keys=True, separators=(',', ':'), ensure_ascii=False, allow_nan=False).encode('utf-8')

def sha(label, x):
    return hashlib.sha256(label.encode('ascii')+b'\0'+canonical(x)).hexdigest()

def public_hex(private):
    from cryptography.hazmat.primitives import serialization
    return private.public_key().public_bytes(encoding=serialization.Encoding.Raw, format=serialization.PublicFormat.Raw).hex()

def demo_private(seed):
    """DETERMINISTIC TEST FIXTURE ONLY: NEVER production or monetary keys."""
    return Ed25519PrivateKey.from_private_bytes(hashlib.sha256(('WOVEN_TEST_ONLY:'+seed).encode()).digest())

def crypto_verify(pubhex, msg, sighex):
    try:
        Ed25519PublicKey.from_public_bytes(bytes.fromhex(pubhex)).verify(bytes.fromhex(sighex), msg)
        return True
    except (ValueError, InvalidSignature, TypeError):
        return False

def owner_message(network, intent_hash, owner):
    return canonical({'protocol':PROTOCOL,'type':'OWNER_APPROVAL','network':network,'intent_hash':intent_hash,'owner':owner})

def vote_message(network, axis, epoch, height, wave_hash):
    return canonical({'protocol':PROTOCOL,'type':'COMMIT_VOTE','network':network,'axis':axis,'epoch':epoch,'height':height,'wave_hash':wave_hash})

@dataclass(frozen=True)
class Transfer:
    resource: str
    from_owner: str
    to_owner: str
    expected_version: int

    def __post_init__(self):
        if not all(type(x) is str and x for x in (self.resource,self.from_owner,self.to_owner)):
            raise ValueError('transfer fields')
        if type(self.expected_version) is not int or self.expected_version<0:
            raise ValueError('transfer version')

@dataclass(frozen=True)
class Intent:
    network: str
    request_id: str
    expires_at_height: int
    transfers: tuple[Transfer, ...]

    def __post_init__(self):
        if type(self.transfers) is not tuple or any(type(t) is not Transfer for t in self.transfers):
            raise TypeError('intent transfers must be an immutable tuple of Transfer')

    def digest(self):
        return sha('WOVEN_INTENT_V3', asdict(self))

@dataclass(frozen=True)
class OwnerApproval:
    intent_hash: str
    owner: str
    signature: str

@dataclass(frozen=True)
class Wave:
    network: str
    epoch: int
    height: int
    parent: str
    intents: tuple[Intent, ...]

    def __post_init__(self):
        if type(self.intents) is not tuple or any(type(x) is not Intent for x in self.intents):
            raise TypeError('wave intents must be immutable tuple of Intent')
        if type(self.epoch) is not int or type(self.height) is not int:
            raise ValueError('epoch/height must be integers')

    def digest(self):
        return sha('WOVEN_WAVE_V3', asdict(self))

@dataclass(frozen=True)
class Vote:
    axis: str
    signer: str
    wave_hash: str
    signature: str

@dataclass(frozen=True)
class Certificate:
    wave: Wave
    approvals: tuple[OwnerApproval, ...]
    warp_votes: tuple[Vote, ...]
    weft_votes: tuple[Vote, ...]

    def __post_init__(self):
        if type(self.wave) is not Wave or any(type(x) is not tuple for x in (self.approvals,self.warp_votes,self.weft_votes)):
            raise TypeError('certificate fields must be immutable')
        if any(type(x) is not OwnerApproval for x in self.approvals):raise TypeError('approvals not OwnerApproval')
        if any(type(x) is not Vote for x in (*self.warp_votes,*self.weft_votes)):raise TypeError('votes not Vote')

@dataclass(frozen=True)
class Resource:
    owner: str
    version: int = 0
    recipient_must_sign: bool = False

    def __post_init__(self):
        if type(self.owner) is not str or type(self.version) is not int or self.version<0 or type(self.recipient_must_sign) is not bool:
            raise ValueError('resource field types')

class Genesis:
    __slots__=('_frozen','network','epoch','warp_keys','weft_keys','owner_keys','resources','hash')

    def __setattr__(self,name,value):
        if getattr(self,'_frozen',False):raise AttributeError('trusted genesis is frozen')
        object.__setattr__(self,name,value)

    def __init__(self, network, warp_keys, weft_keys, owner_keys, resources, epoch=0):
        self._frozen=False
        if not isinstance(network,str) or not network or not network.isascii(): raise ValueError('network id')
        if epoch!=0: raise ValueError('static initial epoch only')
        for name,keys in [('warp',warp_keys),('weft',weft_keys),('owner',owner_keys)]:
            if not keys or len(keys)!=len(set(keys.values())): raise ValueError(name+' duplicate committee public keys')
            if any(not isinstance(k,str) or not k or not isinstance(v,str) or len(v)!=64 for k,v in keys.items()):
                raise ValueError(name+' public key representation')
            try:
                for v in keys.values(): Ed25519PublicKey.from_public_bytes(bytes.fromhex(v))
            except ValueError as exc: raise ValueError(name+' malformed public key') from exc
        if any(not isinstance(v,Resource) or v.owner not in owner_keys or v.version<0 for v in resources.values()):
            raise ValueError('invalid genesis resource')
        self.network=network
        self.epoch=0
        self.warp_keys=MappingProxyType(dict(warp_keys))
        self.weft_keys=MappingProxyType(dict(weft_keys))
        self.owner_keys=MappingProxyType(dict(owner_keys))
        self.resources=MappingProxyType(dict(resources))
        self.hash=sha('WOVEN_GENESIS_V3', {'network':network,'epoch':0,'warp':dict(self.warp_keys),'weft':dict(self.weft_keys),'owner':dict(self.owner_keys),'resources':{k:asdict(v) for k,v in self.resources.items()}})
        self._frozen=True

    def committee(self,axis):
        if axis=='warp':return self.warp_keys
        if axis=='weft':return self.weft_keys
        raise ValueError('axis must be warp or weft')

    def tolerance(self,axis):
        n=len(self.committee(axis));return (n-1)//3

    def quorum(self,axis):
        n=len(self.committee(axis));return n-self.tolerance(axis)

    def overlap(self):
        # Actual identity/key intersection; membership in both roles is not independence.
        return len(set(self.warp_keys.values())&set(self.weft_keys.values()))


def validate_intent(intent, genesis, state, height, seen_requests, touched):
    if intent.network!=genesis.network:raise InvalidMove('intent wrong network')
    if not intent.request_id or intent.request_id in seen_requests:raise InvalidMove('duplicate/replayed request ID')
    if not isinstance(intent.expires_at_height,int) or height>intent.expires_at_height:raise InvalidMove('expired intent')
    if not intent.transfers or len(intent.transfers)>64:raise InvalidMove('empty/oversized intent')
    if not isinstance(intent.request_id,str) or not 1<=len(intent.request_id)<=128:raise InvalidMove('invalid request id')
    if tuple(sorted(intent.transfers,key=lambda x:x.resource))!=intent.transfers:
        raise InvalidMove('intent transfers must be resource-sorted')
    required=set()
    for op in intent.transfers:
        if not op.resource or not op.to_owner or op.to_owner not in genesis.owner_keys:raise InvalidMove('bad recipient')
        if op.resource in touched:raise InvalidMove('two transfers touch same resource in wave')
        if op.resource not in state:raise InvalidMove('unknown resource')
        old=state[op.resource]
        if old.owner!=op.from_owner or old.version!=op.expected_version:raise InvalidMove('wrong owner/version')
        if type(op.expected_version) is not int or op.expected_version<0:raise InvalidMove('invalid version')
        touched.add(op.resource)
        required.add(op.from_owner)
        if old.recipient_must_sign: required.add(op.to_owner)
    return required


def _apply_wave(wave, approvals, genesis, state, seen_requests):
    if wave.network!=genesis.network or wave.epoch!=genesis.epoch:raise InvalidMove('wrong network/epoch')
    if type(wave.height) is not int or wave.height<1 or wave.height>=2**64:raise InvalidMove('bad wave height')
    if not wave.intents or len(wave.intents)>128:raise InvalidMove('empty/oversized wave')
    if tuple(sorted(wave.intents,key=lambda x:x.digest()))!=wave.intents:raise InvalidMove('wave intents not hash-sorted')
    if len({x.digest() for x in wave.intents})!=len(wave.intents):raise InvalidMove('repeated intent hash')
    next_state=dict(state);next_seen=set(seen_requests);touched=set();requirements=set()
    for intent in wave.intents:
        owners=validate_intent(intent,genesis,state,wave.height,next_seen,touched)
        requirements.update((intent.digest(),owner) for owner in owners)
        next_seen.add(intent.request_id)
    proofmap={}
    for p in approvals:
        key=(p.intent_hash,p.owner)
        if key in proofmap:raise InvalidMove('duplicate owner proof')
        proofmap[key]=p.signature
    if proofmap.keys()!=requirements:raise InvalidMove('missing/extraneous owner authorization')
    for (ih,owner),signature in proofmap.items():
        if not crypto_verify(genesis.owner_keys[owner],owner_message(genesis.network,ih,owner),signature):
            raise InvalidMove('invalid owner signature')
    for intent in wave.intents:
        for tr in intent.transfers:
            old=next_state[tr.resource]
            next_state[tr.resource]=Resource(tr.to_owner, old.version+1, old.recipient_must_sign)
    return next_state,next_seen


def _check_votes(axis, votes, wave, genesis):
    committee=genesis.committee(axis); wave_hash=wave.digest(); seen=set()
    for vote in votes:
        if vote.axis!=axis or vote.wave_hash!=wave_hash:raise InvalidCertificate('vote domain/digest mismatch')
        if vote.signer in seen:raise InvalidCertificate('duplicate validator vote')
        if vote.signer not in committee:raise InvalidCertificate('unknown validator')
        seen.add(vote.signer)
        if not crypto_verify(committee[vote.signer],vote_message(genesis.network,axis,wave.epoch,wave.height,wave_hash),vote.signature):
            raise InvalidCertificate('forged/invalid vote signature')
    if len(seen)<genesis.quorum(axis):raise InvalidCertificate('insufficient '+axis+' quorum')


def verify_chain(genesis,chain):
    """Verifies an entire certified chain and returns snapshot. Does not trust claimed counters."""
    state=dict(genesis.resources);seen=set();parent=genesis.hash;h=1
    for cert in chain:
        wave=cert.wave
        if wave.height!=h or wave.parent!=parent:raise InvalidCertificate('wrong height or parent')
        state,seen=_apply_wave(wave,cert.approvals,genesis,state,seen)
        _check_votes('warp',cert.warp_votes,wave,genesis)
        _check_votes('weft',cert.weft_votes,wave,genesis)
        parent=wave.digest();h+=1
    return state,parent,seen


def prepare_wave(genesis,chain,wave,approvals):
    state,parent,seen=verify_chain(genesis,chain)
    if wave.network!=genesis.network or wave.epoch!=genesis.epoch:raise InvalidMove('wrong network/epoch')
    if wave.height!=len(chain)+1 or wave.parent!=parent:raise InvalidMove('proposal does not extend trusted committed head')
    return _apply_wave(wave,approvals,genesis,state,seen)

class HonestSigner:
    """Crash-restart persistent vote guard. Assumes SQLite and private keys remain safe."""
    def __init__(self, genesis, signer, axis, private_key, db_file):
        self.genesis=genesis;self.signer=signer;self.axis=axis;self.key=private_key
        if genesis.committee(axis).get(signer)!=public_hex(private_key):raise ValueError('unrecognized signing identity')
        self.db_file=str(db_file)
        Path(self.db_file).parent.mkdir(parents=True,exist_ok=True)
        with sqlite3.connect(self.db_file) as db:
            db.execute('PRAGMA journal_mode=WAL')
            db.execute('PRAGMA synchronous=FULL')
            db.execute('CREATE TABLE IF NOT EXISTS votes(network TEXT, axis TEXT, epoch INTEGER, height INTEGER, wave_hash TEXT, signature TEXT, PRIMARY KEY(network,axis,epoch,height))')
            db.commit()

    def vote(self, wave, approvals, committed_prefix):
        prepare_wave(self.genesis,committed_prefix,wave,approvals)
        msg=vote_message(wave.network,self.axis,wave.epoch,wave.height,wave.digest())
        with sqlite3.connect(self.db_file,timeout=10.0,isolation_level=None) as db:
            db.execute('PRAGMA synchronous=FULL')
            db.execute('BEGIN IMMEDIATE')
            row=db.execute('SELECT wave_hash,signature FROM votes WHERE network=? AND axis=? AND epoch=? AND height=?',
                (wave.network,self.axis,wave.epoch,wave.height)).fetchone()
            if row is not None:
                if row[0]!=wave.digest():
                    db.execute('ROLLBACK')
                    raise DoubleVote('durable no-double-sign rule forbids conflicting wave')
                db.execute('COMMIT')
                return Vote(self.axis,self.signer,wave.digest(),row[1])
            sig=self.key.sign(msg).hex()
            db.execute('INSERT INTO votes VALUES(?,?,?,?,?,?)',(wave.network,self.axis,wave.epoch,wave.height,wave.digest(),sig))
            db.execute('COMMIT')
        return Vote(self.axis,self.signer,wave.digest(),sig)


def approve_intent(genesis,intent,owner,owner_private):
    if genesis.owner_keys.get(owner)!=public_hex(owner_private):raise InvalidMove('owner key not pinned')
    if not any(t.from_owner==owner or t.to_owner==owner for t in intent.transfers):raise InvalidMove('not an affected party')
    return OwnerApproval(intent.digest(),owner,owner_private.sign(owner_message(genesis.network,intent.digest(),owner)).hex())


def check_certificate(genesis,committed_prefix,cert):
    prepare_wave(genesis,committed_prefix,cert.wave,cert.approvals)
    _check_votes('warp',cert.warp_votes,cert.wave,genesis)
    _check_votes('weft',cert.weft_votes,cert.wave,genesis)
    return True


def build_demo_genesis(nw=4,ne=4,shared=0):
    """Return (genesis, all private TEST-ONLY keys) for tests, never production."""
    if not (0<=shared<=min(nw,ne)):raise ValueError('shared committee count')
    wp={f'w{i}':demo_private(f'warp:{i}') for i in range(nw)}
    ep={f'e{i}':wp[f'w{i}'] if i<shared else demo_private(f'weft:{i}') for i in range(ne)}
    owners={name:demo_private('owner:'+name) for name in ['alice','bob','carol','dave']}
    g=Genesis('weave-research-testnet', {k:public_hex(v) for k,v in wp.items()},
      {k:public_hex(v) for k,v in ep.items()}, {k:public_hex(v) for k,v in owners.items()},
      {'red':Resource('alice',0),'blue':Resource('bob',0),'green':Resource('carol',0),'gold':Resource('alice',0)})
    return g,wp,ep,owners


def make_cert(genesis,chain,wave,approvals,warp_signers,weft_signers):
    w=tuple(s.vote(wave,approvals,chain) for s in warp_signers)
    e=tuple(s.vote(wave,approvals,chain) for s in weft_signers)
    c=Certificate(wave,tuple(approvals),w,e)
    check_certificate(genesis,chain,c)
    return c

if __name__=='__main__':
    print('WovenSafe V3 is a certificate-checking reference, not a running consensus network.')

def equivocation_evidence(genesis, prefix, left, right):
    """Verifiable evidence when two *valid* conflicting certificates share a height.

    Returns both votes for each signer who endorsed both wave hashes in an axis.
    The output is accountability material, not automatic slashing or identity proof.
    """
    check_certificate(genesis, prefix, left)
    check_certificate(genesis, prefix, right)
    x,y=left.wave,right.wave
    if x.network!=y.network or x.epoch!=y.epoch or x.height!=y.height or x.digest()==y.digest():
        raise ValueError('certificates do not conflict at one fixed slot')
    result={}
    for axis in ('warp','weft'):
        a={v.signer:v for v in getattr(left,axis+'_votes')}
        b={v.signer:v for v in getattr(right,axis+'_votes')}
        result[axis]={signer:{'left':asdict(a[signer]),'right':asdict(b[signer])} for signer in sorted(a.keys()&b.keys())}
    return result
File 07 — baseline_v3/tests/test_adversarial_extended.py
Original byte size: 11072 Original SHA-256: 83b996f0ae84f4eb6436da3860cc3156573e43c8de97d58747c5420bf1abc3f5 Representation: Exact UTF-8 text
import sys, json, random, itertools, concurrent.futures
from pathlib import Path
from dataclasses import replace
import pytest
sys.path.insert(0,str(Path(__file__).resolve().parents[1]/'src'))
from woven_safe import *
from wave_scheduler import first_fit_lanes, conflict_graph, validate_lane
from math_analysis import disjoint_risk, identical_risk, enumerate_fault_certs, bounds, f_of, q_of

@pytest.fixture
def s(tmp_path):
    g,w,e,o=build_demo_genesis(4,4)
    warp=[HonestSigner(g,n,'warp',p,tmp_path/f'w_{n}.sqlite') for n,p in w.items()]
    weft=[HonestSigner(g,n,'weft',p,tmp_path/f'e_{n}.sqlite') for n,p in e.items()]
    return g,w,e,o,warp,weft,tmp_path

def tx(g,ownerkeys,request,resource,fr,to,version=0):
    i=Intent(g.network,request,20,(Transfer(resource,fr,to,version),))
    return i,approve_intent(g,i,fr,ownerkeys[fr])

def single(s,resource='red',request='one',dst='bob'):
    g,w,e,o,wp,ep,_=s
    i,a=tx(g,o,request,resource,'alice',dst)
    wave=Wave(g.network,0,1,g.hash,(i,))
    return wave,(a,)

def test_destination_acceptance_optional_by_default(s):
    g,w,e,o,wp,ep,_=s
    move,approvals=single(s)
    assert prepare_wave(g,(),move,approvals)[0]['red']==Resource('bob',1)
    assert {p.owner for p in approvals}=={'alice'}

def test_destination_required_by_trusted_resource_policy(s):
    g,w,e,o,wp,ep,_=s
    resources=dict(g.resources);resources['red']=Resource('alice',0,True)
    revised=Genesis(g.network,g.warp_keys,g.weft_keys,g.owner_keys,resources)
    i=Intent(g.network,'requires-both',20,(Transfer('red','alice','bob',0),))
    wa=Wave(g.network,0,1,revised.hash,(i,))
    alice=approve_intent(revised,i,'alice',o['alice'])
    bob=approve_intent(revised,i,'bob',o['bob'])
    with pytest.raises(InvalidMove,match='authorization'):prepare_wave(revised,(),wa,(alice,))
    state,_=prepare_wave(revised,(),wa,(alice,bob))
    assert state['red']==Resource('bob',1,True)

def test_lazy_commit_partial_then_recover(s):
    g,w,e,o,wp,ep,_=s;wave,ap=single(s)
    partial=Certificate(wave,ap,tuple(z.vote(wave,ap,()) for z in wp[:3]),tuple(z.vote(wave,ap,()) for z in ep[:2]))
    with pytest.raises(InvalidCertificate):check_certificate(g,(),partial)
    assert verify_chain(g,())[0]['red'].owner=='alice'
    recovered=replace(partial,weft_votes=partial.weft_votes+(ep[2].vote(wave,ap,()),))
    assert check_certificate(g,(),recovered)
    assert verify_chain(g,[recovered])[0]['red'].owner=='bob'

def test_no_view_change_liveness_counterexample(s):
    g,w,e,o,wp,ep,_=s
    first,ap=single(s,request='first',dst='bob')
    second,ap2=single(s,request='second',dst='carol')
    # Byzantine leader partitions honest votes into two different candidates.
    assert first.digest()!=second.digest()
    wa=(wp[0].vote(first,ap,()),wp[1].vote(first,ap,()))
    wb=(wp[2].vote(second,ap2,()),)
    ea=(ep[0].vote(first,ap,()),ep[1].vote(first,ap,()))
    eb=(ep[2].vote(second,ap2,()),)
    assert len(wa)<g.quorum('warp') and len(wb)<g.quorum('warp')
    assert len(ea)<g.quorum('weft') and len(eb)<g.quorum('weft')
    with pytest.raises(InvalidCertificate):check_certificate(g,(),Certificate(first,ap,wa,ea))
    with pytest.raises(InvalidCertificate):check_certificate(g,(),Certificate(second,ap2,wb,eb))
    assert verify_chain(g,())[0]['red']==Resource('alice',0)

def test_concurrent_different_proposals_same_signer_guard(s):
    g,w,e,o,wp,ep,tmp=s
    first,ap=single(s,request='first',dst='bob')
    other,ap2=single(s,request='second',dst='carol')
    signer=HonestSigner(g,'w0','warp',w['w0'],tmp/'race.sqlite')
    parallel=HonestSigner(g,'w0','warp',w['w0'],tmp/'race.sqlite')
    with concurrent.futures.ThreadPoolExecutor(max_workers=2) as pool:
        f1=pool.submit(signer.vote,first,ap,())
        f2=pool.submit(parallel.vote,other,ap2,())
        successes=[];failure=[]
        for future in (f1,f2):
            try:successes.append(future.result())
            except Exception as ex:failure.append(ex)
    assert len(successes)==len(failure)==1 and isinstance(failure[0],DoubleVote)

def test_wrong_parent_chain_replay(s):
    g,w,e,o,wp,ep,_=s;move,ap=single(s)
    cert=make_cert(g,(),move,ap,wp[:3],ep[:3])
    with pytest.raises(InvalidCertificate):verify_chain(g,[cert,cert])

def test_duplicate_transfer_within_intent_conflict(s):
    g,w,e,o,wp,ep,_=s
    i=Intent(g.network,'dup',20,(Transfer('red','alice','bob',0),Transfer('red','alice','carol',0)))
    # Sorting does not change double-spend detection: duplicate touched resource rejected.
    move=Wave(g.network,0,1,g.hash,(i,));ap=(approve_intent(g,i,'alice',o['alice']),)
    with pytest.raises(InvalidMove):prepare_wave(g,(),move,ap)

def test_stale_epoch_refused(s):
    g,w,e,o,wp,ep,_=s;wave,ap=single(s)
    with pytest.raises(InvalidMove):prepare_wave(g,(),replace(wave,epoch=14),ap)

def test_malicious_signer_roles_do_not_expand_membership(s):
    g,w,e,o,wp,ep,_=s;wave,ap=single(s)
    v=wp[0].vote(wave,ap,())
    cross=replace(v,axis='weft')
    with pytest.raises(InvalidCertificate):check_certificate(g,(),Certificate(wave,ap,(v,v,v),(cross,cross,cross)))

def test_unknown_minted_resource_not_accepted(s):
    g,w,e,o,wp,ep,_=s
    i=Intent(g.network,'mint',20,(Transfer('new','alice','bob',0),))
    wave=Wave(g.network,0,1,g.hash,(i,));ap=(approve_intent(g,i,'alice',o['alice']),)
    with pytest.raises(InvalidMove,match='unknown resource'):prepare_wave(g,(),wave,ap)

def test_nonce_type_and_height_type_rejected(s):
    g,w,e,o,wp,ep,_=s
    with pytest.raises(ValueError,match='transfer version'):
        Transfer('red','alice','bob',True)
    wave2,ap=single(s)
    with pytest.raises(ValueError,match='integers'):
        replace(wave2,height=True)

def test_quorum_no_single_signer_requirement():
    assert bounds(4,1,3)['fork_free_with_honest_no_double_sign']
    assert bounds(4,1,3)['worst_case_silent_faults_allow_commit']
    assert not bounds(4,1,3)['unanimity_required']

def test_math_exact_safety_and_non_safety():
    for n in (4,7,10):
        p=enumerate_fault_certs(n,f_of(n),q_of(n));assert p['safe_under_fault_bound']
    for n,f,q in [(4,1,2),(7,2,4)]:
        p=enumerate_fault_certs(n,f,q);assert not p['safe_under_fault_bound'] and p['counterexample']

def test_hypergeometric_exact_probabilities():
    z=disjoint_risk(30,8,10,10);h=identical_risk(30,8,10)
    assert z['both_unsafe_fork_possible_upper_event']<h['both_unsafe_same_as_single']
    assert z['any_unsafe_orthogonal_availability_fails_worst_case']>h['both_unsafe_same_as_single']
    assert abs(z['both_healthy_orthogonal_quorum_possible']+z['any_unsafe_orthogonal_availability_fails_worst_case']-1)<1e-12

def test_randomized_scheduler_500_cases(s):
    g,w,e,o,wp,ep,_=s
    rng=random.Random(1201)
    for attempt in range(500):
        intents=[];n=rng.randint(1,24)
        for i in range(n):
            res=rng.choice(list(g.resources))
            owner=g.resources[res].owner
            intents.append(Intent(g.network,f't{attempt}_{i}',20,(Transfer(res,owner,'dave',0),)))
        lanes=first_fit_lanes(intents)
        assert sum(len(v) for v in lanes)==len(intents)
        assert all(validate_lane(lane) for lane in lanes)
        assert first_fit_lanes(list(reversed(intents)))==lanes
        assert all(len(lane)<=len(g.resources) for lane in lanes)

def test_independents_one_wave_conflicts_separate(s):
    g,w,e,o,*_=s
    i=[Intent(g.network,f'z{i}',20,(Transfer(resource,owner,'dave',0),)) for i,(resource,owner) in enumerate([('red','alice'),('blue','bob'),('green','carol')])]
    assert len(first_fit_lanes(i))==1
    c=[Intent(g.network,f'd{i}',20,(Transfer('red','alice','dave',0),)) for i in range(3)]
    assert len(first_fit_lanes(c))==3
    assert conflict_graph(c)['edge_count']==3

def test_scheduler_does_not_replace_consent(s):
    g,w,e,o,*_=s;i=Intent(g.network,'noowner',20,(Transfer('red','alice','bob',0),))
    (lane,)=first_fit_lanes([i]);wave=Wave(g.network,0,1,g.hash,lane)
    with pytest.raises(InvalidMove):prepare_wave(g,(),wave,())

def test_explicit_accountable_fork_above_fault_limit(s):
    g,w,e,o,wp,ep,_=s
    a,ap=single(s,'red','aa','bob')
    b,bp=single(s,'red','bb','carol')
    def byz(vote_axis, signer, priv, wave):
        return Vote(vote_axis,signer,wave.digest(),priv.sign(vote_message(g.network,vote_axis,0,1,wave.digest())).hex())
    def qc(wave,proofs,axis,keys,honest,honest_id):
        votes=[byz(axis,x,keys[x],wave) for x in (('w0','w1') if axis=='warp' else ('e0','e1'))]
        votes.append(honest[honest_id].vote(wave,proofs,()))
        return tuple(votes)
    hwp={z.signer:z for z in wp};hep={z.signer:z for z in ep}
    first=Certificate(a,ap,qc(a,ap,'warp',w,hwp,'w2'),qc(a,ap,'weft',e,hep,'e2'))
    second=Certificate(b,bp,qc(b,bp,'warp',w,hwp,'w3'),qc(b,bp,'weft',e,hep,'e3'))
    proof=equivocation_evidence(g,(),first,second)
    assert sorted(proof['warp'])==['w0','w1']
    assert sorted(proof['weft'])==['e0','e1']
    assert len(proof['warp'])==len(proof['weft'])==g.tolerance('warp')+1
    for axis in ('warp','weft'):
        for signer,record in proof[axis].items():
            assert crypto_verify(g.committee(axis)[signer],vote_message(g.network,axis,0,1,a.digest()),record['left']['signature'])
            assert crypto_verify(g.committee(axis)[signer],vote_message(g.network,axis,0,1,b.digest()),record['right']['signature'])


def test_vote_log_loss_breaks_the_honest_signing_assumption(s):
    g,w,e,o,wp,ep,tmp=s
    a,ap=single(s,'red','aa','bob');b,bp=single(s,'red','bb','carol')
    old=wp[0].vote(a,ap,())
    # Controlled failure-injection: erase a durable vote record, as if stable storage were rolled back.
    import sqlite3
    with sqlite3.connect(tmp/'w_w0.sqlite') as db:db.execute('DELETE FROM votes');db.commit()
    reboot=HonestSigner(g,'w0','warp',w['w0'],tmp/'w_w0.sqlite')
    new=reboot.vote(b,bp,())
    assert old.wave_hash!=new.wave_hash  # This is a NEGATIVE test, demonstrating a broken assumption.


def test_group_owner_authorization_multi_owners(s):
    g,w,e,o,wp,ep,_=s
    i=Intent(g.network,'twoperson',20,(Transfer('blue','bob','alice',0),Transfer('red','alice','bob',0)))
    wa=Wave(g.network,0,1,g.hash,(i,))
    alice=approve_intent(g,i,'alice',o['alice']);bob=approve_intent(g,i,'bob',o['bob'])
    with pytest.raises(InvalidMove):prepare_wave(g,(),wa,(alice,))
    state,_=prepare_wave(g,(),wa,(alice,bob))
    assert state['red']==Resource('bob',1) and state['blue']==Resource('alice',1)


def test_two_epoch_proposals_fail_closed(s):
    g,w,e,o,wp,ep,_=s
    with pytest.raises(ValueError):Genesis(g.network,g.warp_keys,g.weft_keys,g.owner_keys,g.resources,epoch=1)


def test_committee_key_overlap_not_same_as_operator_independence(s):
    g,w,e,o,wp,ep,_=s
    assert g.overlap()==0 # distinct keys; cannot infer disjoint operators or failure domains

def test_genesis_trust_root_not_reassignable(s):
    g,*_=s
    with pytest.raises(AttributeError):g.hash='a'*64
    with pytest.raises(AttributeError):g.warp_keys={}
    with pytest.raises(AttributeError):g.network='evilnet'
File 08 — baseline_v3/tests/test_math_extensions.py
Original byte size: 938 Original SHA-256: 55c003aa1e82f949c6d58d7ab70b478fbef2f4f69572cd3af97d1148e64b5875 Representation: Exact UTF-8 text
import sys
from pathlib import Path
sys.path.insert(0,str(Path(__file__).resolve().parents[1]/'src'))
from information_theory import xor_example,independent_noisy_signals
from math_analysis import disjoint_risk,identical_risk

def test_xor_submodularity_is_false():
 r=xor_example();assert r['I_X1_Y']==0 and r['I_X2_Y']==0 and r['I_X1_X2_Y']==1
 assert r['I_X2_Y_given_X1']==1

def test_conditional_independence_sufficient_example():
 for err in (.05,.1,.2,.3,.49):
  result=independent_noisy_signals(error=err,n=3)
  assert result['all_hold'] and result['I_all']>=result['I_each']

def test_disjoint_sampling_fixed_total_faults_is_not_independence():
 for N,B,n in [(30,8,10),(100,25,10),(50,15,10)]:
  a=disjoint_risk(N,B,n,n);b=identical_risk(N,B,n)
  assert a['both_unsafe_fork_possible_upper_event']<=b['both_unsafe_same_as_single']
  assert a['any_unsafe_orthogonal_availability_fails_worst_case']>=b['both_unsafe_same_as_single']
File 09 — baseline_v3/tests/test_woven_safe.py
Original byte size: 11054 Original SHA-256: 138e912cfe47f6a741bf561c15d60a5a2f433566ddd150695fc9b51d0a4fa6f6 Representation: Exact UTF-8 text
import sys, tempfile, json, itertools, random, sqlite3
from pathlib import Path
from dataclasses import replace
import pytest
sys.path.insert(0,str(Path(__file__).resolve().parents[1]/'src'))
from woven_safe import *

@pytest.fixture
def lab(tmp_path):
    g,w,e,owners=build_demo_genesis()
    warp=[HonestSigner(g,n,'warp',key,tmp_path/f'warp_{n}.sqlite') for n,key in w.items()]
    weft=[HonestSigner(g,n,'weft',key,tmp_path/f'weft_{n}.sqlite') for n,key in e.items()]
    return g,w,e,owners,warp,weft,tmp_path

def fixture_wave(lab,changes=(('red','alice','bob',0),),request_id='one',prefix=(),height=None):
    g,w,e,owners,warp,weft,tmp_path=lab
    _,parent,seen=verify_chain(g,prefix)
    transfers=tuple(sorted((Transfer(*c) for c in changes),key=lambda x:x.resource))
    intent=Intent(g.network,request_id,999,transfers)
    approvals=tuple(approve_intent(g,intent,who,owners[who]) for who in sorted({t.from_owner for t in transfers}))
    wave=Wave(g.network,0,height or len(prefix)+1,parent,(intent,))
    return wave,approvals

def commit(lab,prefix=(),changes=(('red','alice','bob',0),),request_id='one'):
    g,w,e,owners,warp,weft,_=lab
    wave,ap=fixture_wave(lab,changes,request_id,prefix)
    return make_cert(g,prefix,wave,ap,warp[:g.quorum('warp')],weft[:g.quorum('weft')])

def test_honest_certificate_and_state(lab):
    g,*_=lab;c=commit(lab);state,head,seen=verify_chain(g,[c]);assert state['red']==Resource('bob',1)
    assert head==c.wave.digest() and 'one' in seen

def test_second_certified_wave_chained(lab):
    g,*_=lab;c1=commit(lab);c2=commit(lab,[c1],(('red','bob','carol',1),),'two')
    state,head,seen=verify_chain(g,[c1,c2]);assert state['red']==Resource('carol',2)

def test_two_independent_intents_one_wave_atomic(lab):
    g,w,e,owners,warp,weft,_=lab
    i1=Intent(g.network,'r1',99,(Transfer('red','alice','bob',0),))
    i2=Intent(g.network,'r2',99,(Transfer('blue','bob','carol',0),))
    intents=tuple(sorted((i1,i2),key=lambda z:z.digest()))
    wave=Wave(g.network,0,1,g.hash,intents)
    a=tuple(approve_intent(g,x,x.transfers[0].from_owner,owners[x.transfers[0].from_owner]) for x in intents)
    cert=make_cert(g,(),wave,a,warp[:3],weft[:3]);s,_,_=verify_chain(g,[cert]);assert (s['red'].owner,s['blue'].owner)==('bob','carol')

def test_one_bad_move_aborts_entire_wave(lab):
    g,w,e,owners,warp,weft,_=lab
    i1=Intent(g.network,'r1',99,(Transfer('red','alice','bob',0),))
    i2=Intent(g.network,'r2',99,(Transfer('red','alice','carol',0),))
    wave=Wave(g.network,0,1,g.hash,tuple(sorted((i1,i2),key=lambda x:x.digest())))
    a=[approve_intent(g,i1,'alice',owners['alice']),approve_intent(g,i2,'alice',owners['alice'])]
    with pytest.raises(InvalidMove,match='two transfers'):prepare_wave(g,(),wave,a)
    s,_,_=verify_chain(g,());assert s['red']==Resource('alice',0)

def test_missing_owner_approval_fails(lab):
    g,*_=lab;wave,ap=fixture_wave(lab)
    with pytest.raises(InvalidMove,match='authorization'):prepare_wave(g,(),wave,())

def test_wrong_owner_signature_fails(lab):
    g,w,e,owners,*_=lab;wave,ap=fixture_wave(lab)
    forged=replace(ap[0],signature=owners['bob'].sign(owner_message(g.network,ap[0].intent_hash,'alice')).hex())
    with pytest.raises(InvalidMove,match='owner signature'):prepare_wave(g,(),wave,(forged,))

def test_owner_replay_identity_binding(lab):
    g,w,e,owners,*_=lab
    i=Intent(g.network,'multiple',99,(Transfer('gold','alice','bob',0),Transfer('red','alice','carol',0)))
    a=approve_intent(g,i,'alice',owners['alice'])
    q=replace(a,owner='bob')
    with pytest.raises(InvalidMove):prepare_wave(g,(),Wave(g.network,0,1,g.hash,(i,)),(q,))

def test_resource_tamper_invalidates_owner_approval(lab):
    g,*_=lab;w,a=fixture_wave(lab)
    intent=replace(w.intents[0],transfers=(Transfer('red','alice','carol',0),))
    with pytest.raises(InvalidMove):prepare_wave(g,(),replace(w,intents=(intent,)),a)

def test_unknown_validator_id_rejected(lab):
    g,w,e,owners,warp,weft,_=lab;wave,ap=fixture_wave(lab);cert=commit(lab)
    bad=Vote('warp','stranger',wave.digest(),w['w0'].sign(vote_message(g.network,'warp',0,1,wave.digest())).hex())
    fake=replace(cert,warp_votes=cert.warp_votes[:2]+(bad,))
    with pytest.raises(InvalidCertificate,match='unknown validator'):check_certificate(g,(),fake)

def test_forged_vote_rejected(lab):
    g,w,e,owners,warp,weft,_=lab;cert=commit(lab)
    forged=replace(cert.warp_votes[0],signature=w['w3'].sign(vote_message(g.network,'warp',0,1,cert.wave.digest())).hex())
    with pytest.raises(InvalidCertificate,match='signature'):check_certificate(g,(),replace(cert,warp_votes=(forged,)+cert.warp_votes[1:]))

def test_duplicate_vote_rejected(lab):
    g,*_=lab;cert=commit(lab)
    with pytest.raises(InvalidCertificate,match='duplicate'):check_certificate(g,(),replace(cert,warp_votes=(cert.warp_votes[0],)*3))

def test_axis_signature_not_replayable(lab):
    g,w,e,owners,warp,weft,_=lab;cert=commit(lab)
    forged=replace(cert.weft_votes[0],signature=cert.warp_votes[0].signature)
    with pytest.raises(InvalidCertificate,match='signature'):check_certificate(g,(),replace(cert,weft_votes=(forged,)+cert.weft_votes[1:]))

def test_certificate_requires_both_axes(lab):
    g,*_=lab;cert=commit(lab)
    with pytest.raises(InvalidCertificate,match='insufficient weft'):check_certificate(g,(),replace(cert,weft_votes=cert.weft_votes[:2]))
    with pytest.raises(InvalidCertificate,match='insufficient warp'):check_certificate(g,(),replace(cert,warp_votes=cert.warp_votes[:2]))

def test_immutable_snapshot_objects(lab):
    g,*_=lab;cert=commit(lab)
    with pytest.raises(Exception):cert.wave.intents[0].request_id='overwrite'
    with pytest.raises(TypeError):g.resources['red']=Resource('bob',1)
    assert verify_chain(g,[cert])[0]['red']==Resource('bob',1)

def test_same_request_id_replay_rejected(lab):
    g,*_=lab;c1=commit(lab)
    wave,ap=fixture_wave(lab,(('blue','bob','carol',0),),'one',(c1,))
    with pytest.raises(InvalidMove,match='replayed'):prepare_wave(g,[c1],wave,ap)

def test_stale_resource_version_rejected(lab):
    g,*_=lab;c1=commit(lab)
    wave,ap=fixture_wave(lab,(('red','alice','carol',0),),'another',(c1,))
    with pytest.raises(InvalidMove,match='owner/version'):prepare_wave(g,[c1],wave,ap)

def test_bad_parent_rejected(lab):
    g,*_=lab;wave,ap=fixture_wave(lab)
    with pytest.raises(InvalidMove,match='extend'):prepare_wave(g,(),replace(wave,parent='f'*64),ap)

def test_wrong_network_rejected(lab):
    g,*_=lab;wave,ap=fixture_wave(lab)
    with pytest.raises(InvalidMove,match='network'):prepare_wave(g,(),replace(wave,network='foreign'),ap)

def test_wrong_epoch_rejected(lab):
    g,*_=lab;wave,ap=fixture_wave(lab)
    with pytest.raises(InvalidMove,match='epoch'):prepare_wave(g,(),replace(wave,epoch=1),ap)

def test_expired_intent_rejected(lab):
    g,*_=lab;wave,ap=fixture_wave(lab)
    # owner signs an intentionally expired intent; cannot be voted into a wave
    old=replace(wave.intents[0],expires_at_height=0)
    a=approve_intent(g,old,'alice',lab[3]['alice'])
    with pytest.raises(InvalidMove,match='expired'):prepare_wave(g,(),replace(wave,intents=(old,)),(a,))

def test_validator_vote_durable_double_vote_refused(lab):
    g,w,e,owners,warp,weft,tmp=lab;wave,ap=fixture_wave(lab)
    original=warp[0].vote(wave,ap,())
    assert warp[0].vote(wave,ap,())==original
    restart=HonestSigner(g,'w0','warp',w['w0'],tmp/'warp_w0.sqlite')
    with pytest.raises(DoubleVote):restart.vote(replace(wave,intents=(Intent(g.network,'diff',99,(Transfer('red','alice','carol',0),)),)),
           (approve_intent(g,Intent(g.network,'diff',99,(Transfer('red','alice','carol',0),)),'alice',owners['alice']),),())

def test_unavailable_quorum_cannot_commit_even_if_axis_warp_ready(lab):
    g,w,e,owners,warp,weft,_=lab;wave,ap=fixture_wave(lab)
    wvote=tuple(s.vote(wave,ap,()) for s in warp[:3]);evote=tuple(s.vote(wave,ap,()) for s in weft[:2]);cert=Certificate(wave,ap,wvote,evote)
    with pytest.raises(InvalidCertificate):check_certificate(g,(),cert)

def test_nonparticipant_owner_need_not_sign(lab):
    g,*_=lab;cert=commit(lab);assert {p.owner for p in cert.approvals}=={'alice'}
    assert g.owner_keys['carol']!=g.owner_keys['alice']

def test_duplicate_public_key_membership_rejected(lab):
    g,w,e,owners,*_=lab
    duplicate={name:public_hex(w['w0']) for name in ['fake0','fake1','fake2','fake3']}
    with pytest.raises(ValueError,match='duplicate committee'):Genesis(g.network,duplicate,g.weft_keys,g.owner_keys,g.resources)

def test_commitment_cannot_be_reparented(lab):
    g,*_=lab;cert=commit(lab)
    with pytest.raises(InvalidCertificate):verify_chain(g,[replace(cert,wave=replace(cert.wave,parent='0'*64))])

def test_quorum_safety_exhaustive():
    for n in (4,7,10):
        f=(n-1)//3;q=n-f
        quorums=list(itertools.combinations(range(n),q))
        for Q1,Q2 in itertools.product(quorums,repeat=2):
            assert len(set(Q1)&set(Q2))>=f+1
            for bad in itertools.combinations(range(n),f):
                assert not (set(Q1)&set(Q2)).issubset(set(bad))

def test_quorum_n4_fault_threshold_sharp():
    n=4;f=1;q=3
    Q1=set([0,1,2]);Q2=set([0,1,3]);assert len(Q1&Q2)==2>f
    bad={0,1};assert Q1&Q2<=bad  # with f+1 faulty, conflict certificates become possible

def test_no_unanimity_required(lab):
    g,*_=lab;cert=commit(lab)
    assert (len(cert.warp_votes),len(cert.weft_votes))==(3,3)
    assert len(g.warp_keys)==4 and len(g.weft_keys)==4
    assert verify_chain(g,[cert])[0]['red'].owner=='bob'

def test_no_cross_committee_independence_assumed():
    g,wp,ep,owners=build_demo_genesis(nw=4,ne=4,shared=3)
    assert g.overlap()==3  # disjoint hypergeometric calculation is INVALID for this deployment

def test_revocation_by_mutating_owner_list_not_possible(lab):
    g,*_=lab
    with pytest.raises(TypeError):g.warp_keys['w0']='bad'

def test_malicious_dual_certificate_at_f_plus_1_is_possible(lab):
    # Construct two conflicting *valid* QCs only after violating the f=1 limit in BOTH axes.
    g,w,e,owners,warp,weft,_=lab
    wa,pa=fixture_wave(lab,(('red','alice','bob',0),),'A')
    wb,pb=fixture_wave(lab,(('red','alice','carol',0),),'B')
    byzantine={'w0','w1'}; evils={'e0','e1'}
    def malicious(axis, priv, signer, wave):
        return Vote(axis,signer,wave.digest(),priv.sign(vote_message(g.network,axis,0,1,wave.digest())).hex())
    def qc(wave,proofs,who,evil_ids,priv,good_ids,good_signers):
        bad=tuple(malicious('warp' if priv is w else 'weft',priv[j],j,wave) for j in evil_ids)
        good=tuple(s.vote(wave,proofs,()) for s in good_signers if s.signer in good_ids)
        return bad+good
    aw=qc(wa,pa,None,('w0','w1'),w,{'w2'},warp)
    bw=qc(wb,pb,None,('w0','w1'),w,{'w3'},warp)
    ae=qc(wa,pa,None,('e0','e1'),e,{'e2'},weft)
    be=qc(wb,pb,None,('e0','e1'),e,{'e3'},weft)
    c1=Certificate(wa,pa,aw,ae);c2=Certificate(wb,pb,bw,be)
    assert check_certificate(g,(),c1) and check_certificate(g,(),c2)
    assert c1.wave.digest()!=c2.wave.digest()
File 10 — docs/ADVERSARIAL_CLAIM_LEDGER.csv
Original byte size: 13811 Original SHA-256: 641090c48244e51f599e4801ebdd503dc6ca3559ba68b15ec87eeedebcf6c390 Representation: Exact UTF-8 text
claim,attack_n,attack,source_test,observed_status,interpretation
Q1 Exact unweighted census,1,vary committee n=3..6 and overlaps,test_exact_min_attack_matches_enumeration,SURVIVES,Tested in new deterministic suite; does not certify production or arbitrary adversarial coverage
Q1 Exact unweighted census,2,mixed committee sizes,test_mixed_size_min_cost,SURVIVES,Tested in new deterministic suite; does not certify production or arbitrary adversarial coverage
Q1 Exact unweighted census,3,bound tightness by exhaustive corruption sets,test_quorum_bad_identity_threshold_tight,SURVIVES,Tested in new deterministic suite; does not certify production or arbitrary adversarial coverage
Q1 Exact unweighted census,4,nonintersecting submajority quorums,test_improper_quorum_no_intersection,FAILS_OUTSIDE_ASSUMPTIONS,Tested in new deterministic suite; does not certify production or arbitrary adversarial coverage
Q1 Exact unweighted census,5,invalid membership shapes,test_roster_shape_invalid,REJECTS,Tested in new deterministic suite; does not certify production or arbitrary adversarial coverage
Q2 Signed dual-QC safety,1,four corrupted keys across disjoint axes,test_overlimit_fork_exists_both_axes_disjoint,COUNTEREXAMPLE_OVER_THRESHOLD,Tested in new deterministic suite; does not certify production or arbitrary adversarial coverage
Q2 Signed dual-QC safety,2,two shared corrupted keys,test_overlimit_fork_exists_shared_operators,COUNTEREXAMPLE_OVER_THRESHOLD,Tested in new deterministic suite; does not certify production or arbitrary adversarial coverage
Q2 Signed dual-QC safety,3,one key corrupted per axis,test_only_one_bad_cannot_form_both_qcs,SURVIVES,Tested in new deterministic suite; does not certify production or arbitrary adversarial coverage
Q2 Signed dual-QC safety,4,verify raw evidence of signatures and equivocation,test_double_voting_is_provable_signed_equivocation,SURVIVES,Tested in new deterministic suite; does not certify production or arbitrary adversarial coverage
Q2 Signed dual-QC safety,5,single compromised axis blocked by other axis,test_one_axis_breach_still_fork_barrier,SURVIVES,Tested in new deterministic suite; does not certify production or arbitrary adversarial coverage
Q3 Key vs operator failure independence,1,four independent key identities but one real operator,test_disjoint_signing_keys_can_share_one_operator,COUNTEREXAMPLE_OPERATOR_COST,Tested in new deterministic suite; does not certify production or arbitrary adversarial coverage
Q3 Key vs operator failure independence,2,each key independently operated,test_unique_operators_equal_keys,SURVIVES_CONDITIONAL,Tested in new deterministic suite; does not certify production or arbitrary adversarial coverage
Q3 Key vs operator failure independence,3,identical keys reused across both axes,test_shared_key_identity_same_operator,COUNTEREXAMPLE_CORRELATION,Tested in new deterministic suite; does not certify production or arbitrary adversarial coverage
Q3 Key vs operator failure independence,4,all keys at one operator,test_all_signing_keys_controlled_by_one_operator,COUNTEREXAMPLE_OPERATOR_COST,Tested in new deterministic suite; does not certify production or arbitrary adversarial coverage
Q3 Key vs operator failure independence,5,operator provenance missing,test_partial_operator_mapping_rejected,REJECTS,Tested in new deterministic suite; does not certify production or arbitrary adversarial coverage
Q4 Owner and witness authorization,1,missing old crossing witness,test_geometry_move_under_old_cross_witness_requires_witness,REJECTS,Tested in new deterministic suite; does not certify production or arbitrary adversarial coverage
Q4 Owner and witness authorization,2,missing endpoint owner on crossing change,test_crossing_change_without_endpoint_owner_fails,REJECTS,Tested in new deterministic suite; does not certify production or arbitrary adversarial coverage
Q4 Owner and witness authorization,3,wrong/missing owner approval,test_unauthorized_owner_rejected,REJECTS,Tested in new deterministic suite; does not certify production or arbitrary adversarial coverage
Q4 Owner and witness authorization,4,cryptographic signature tampered,test_unauthenticated_policy_sig_rejected,REJECTS,Tested in new deterministic suite; does not certify production or arbitrary adversarial coverage
Q4 Owner and witness authorization,5,duplicate owner approval,test_duplicate_approval_rejected,REJECTS,Tested in new deterministic suite; does not certify production or arbitrary adversarial coverage
Q5 Geometry invariants,1,occupied coordinate collision,test_occupied_coordinate_rejected,REJECTS,Tested in new deterministic suite; does not certify production or arbitrary adversarial coverage
Q5 Geometry invariants,2,out-of-range constrained gap,test_outside_gap_rejected,REJECTS,Tested in new deterministic suite; does not certify production or arbitrary adversarial coverage
Q5 Geometry invariants,3,legitimate crossing policy unbinding,test_crossing_contract_change_requires_both_owners_and_old_witness,SURVIVES_AUTHORIZED,Tested in new deterministic suite; does not certify production or arbitrary adversarial coverage
Q5 Geometry invariants,4,legitimate tightening of owner-approved gap,test_added_gap_claim_requires_both_owners,SURVIVES_AUTHORIZED,Tested in new deterministic suite; does not certify production or arbitrary adversarial coverage
Q5 Geometry invariants,5,30 randomized invalid out-of-range moves,test_random_out_of_range_positions_never_mutate_state,SURVIVES_ALL_CASES,Tested in new deterministic suite; does not certify production or arbitrary adversarial coverage
Q6 Composite finality & roots,1,changed state receipt after signed V3 wave,test_tamper_after_valid_cert_changes_receipt_and_is_rejected,REJECTS,Tested in new deterministic suite; does not certify production or arbitrary adversarial coverage
Q6 Composite finality & roots,2,missing sidecar despite V3 signatures,test_missing_receipt_rejected,REJECTS,Tested in new deterministic suite; does not certify production or arbitrary adversarial coverage
Q6 Composite finality & roots,3,rewritten anchored proposal,test_swapped_policy_sidecar_rejected,REJECTS,Tested in new deterministic suite; does not certify production or arbitrary adversarial coverage
Q6 Composite finality & roots,4,missing quorum despite policy-approved change,test_policy_only_claim_does_not_skip_v3_signatures,REJECTS,Tested in new deterministic suite; does not certify production or arbitrary adversarial coverage
Q6 Composite finality & roots,5,missing V3 owner signature despite geometry approval,test_owner_v3_signature_dropped_with_valid_geometry_rejected,REJECTS,Tested in new deterministic suite; does not certify production or arbitrary adversarial coverage
Q6 Composite finality & roots,6,24 consecutive signed versions (experiment trace),test_multiple_heights_preserve_linked_roots,SURVIVES_BOUNDED,Tested in new deterministic suite; does not certify production or arbitrary adversarial coverage
Q7 Durable no-double-sign,1,restart from intact SQLite journal,test_same_validator_db_reboot_does_not_double_sign,SURVIVES,Tested in new deterministic suite; does not certify production or arbitrary adversarial coverage
Q7 Durable no-double-sign,2,lost database permits key re-signing,test_db_rollback_can_double_sign_demonstration,COUNTEREXAMPLE_STORAGE_ROLLBACK,Tested in new deterministic suite; does not certify production or arbitrary adversarial coverage
Q7 Durable no-double-sign,3,one key attempts both wave hashes,test_only_one_bad_cannot_form_both_qcs,SURVIVES_DURABLE_STORE,Tested in new deterministic suite; does not certify production or arbitrary adversarial coverage
Q7 Durable no-double-sign,4,foreign signer attempted vote,test_mutated_pinned_roster_quorum_cannot_sign_accidentally,REJECTS,Tested in new deterministic suite; does not certify production or arbitrary adversarial coverage
Q8 Network timing and availability,1,delayed honest packets,test_all_quorum_after_delays,SURVIVES_CONDITIONAL,Tested in new deterministic suite; does not certify production or arbitrary adversarial coverage
Q8 Network timing and availability,2,up to one silent validator per axis,test_up_to_one_silent_validator_per_axis_still_commits,SURVIVES_CONDITIONAL,Tested in new deterministic suite; does not certify production or arbitrary adversarial coverage
Q8 Network timing and availability,3,two silent voters in one axis,test_two_silent_validators_on_warp_stall,COUNTEREXAMPLE_AVAILABILITY,Tested in new deterministic suite; does not certify production or arbitrary adversarial coverage
Q8 Network timing and availability,4,no proposer solicitation,test_proposal_omission_cannot_commit,COUNTEREXAMPLE_LIVENESS,Tested in new deterministic suite; does not certify production or arbitrary adversarial coverage
Q8 Network timing and availability,5,zero-fault split votes,test_honest_split_votes_stall_without_byzantines,COUNTEREXAMPLE_LIVENESS,Tested in new deterministic suite; does not certify production or arbitrary adversarial coverage
Q8 Network timing and availability,6,duplicate vote packets falsely increase counted votes,test_dup_packets_do_not_count_twice,REJECTS,Tested in new deterministic suite; does not certify production or arbitrary adversarial coverage
Q9 Weighted variants,1,generic overlap weight bound may be loose,test_weighted_lower_bound_can_be_strict,COUNTEREXAMPLE_TIGHTNESS,Tested in new deterministic suite; does not certify production or arbitrary adversarial coverage
Q9 Weighted variants,2,same keys on two weighted axes,test_shared_weighted_4_of_4_min_cost_2,SURVIVES_WEIGHTED_EXACT,Tested in new deterministic suite; does not certify production or arbitrary adversarial coverage
Q9 Weighted variants,3,disjoint weighted axes,test_disjoint_weighted_4_of_4_min_cost_4,SURVIVES_WEIGHTED_EXACT,Tested in new deterministic suite; does not certify production or arbitrary adversarial coverage
Q9 Weighted variants,4,operator-specific compromise cost,test_weighted_attack_cost_not_same_as_identity_count,COUNTEREXAMPLE_NAIVE_COUNT,Tested in new deterministic suite; does not certify production or arbitrary adversarial coverage
Q9 Weighted variants,5,quorum less than half permits no intersection,test_weighted_no_intersection_when_quorum_below_half,COUNTEREXAMPLE_NO_INTERSECTION,Tested in new deterministic suite; does not certify production or arbitrary adversarial coverage
Q10 Epoch / domains,1,two incompatible epoch genesis choices,test_unrelated_genesis_rosters_can_each_certify_conflicting_slot,COUNTEREXAMPLE_NO_HANDOFF,Tested in new deterministic suite; does not certify production or arbitrary adversarial coverage
Q10 Epoch / domains,2,foreign trusted genesis root,test_foreign_genesis_does_not_accept_signatures,REJECTS,Tested in new deterministic suite; does not certify production or arbitrary adversarial coverage
Q10 Epoch / domains,3,cross-axis replay despite key reuse,test_cross_axis_replay_of_vote_forbidden,REJECTS,Tested in new deterministic suite; does not certify production or arbitrary adversarial coverage
Q10 Epoch / domains,4,height replay despite same signer,test_height_replay_signature_domain,REJECTS,Tested in new deterministic suite; does not certify production or arbitrary adversarial coverage
Q10 Epoch / domains,5,parent mismatch in signed wave,test_tamper_cert_parent_breaks_signature,REJECTS,Tested in new deterministic suite; does not certify production or arbitrary adversarial coverage
Q11 Serializer/simulator integrity,1,bool accepted as int by V3 historical code,test_bool_expiry_rejected_even_though_v3_accepts_python_bool,BLOCKED_IN_BRIDGE_ONLY,Tested in new deterministic suite; does not certify production or arbitrary adversarial coverage
Q11 Serializer/simulator integrity,2,tampered delivery signature,test_fake_signature_packet_is_discarded,REJECTS,Tested in new deterministic suite; does not certify production or arbitrary adversarial coverage
Q11 Serializer/simulator integrity,3,foreign packet identity,test_foreign_roster_packet_is_discarded,REJECTS,Tested in new deterministic suite; does not certify production or arbitrary adversarial coverage
Q11 Serializer/simulator integrity,4,bad wavehash packet,test_bad_hash_packet_is_discarded,REJECTS,Tested in new deterministic suite; does not certify production or arbitrary adversarial coverage
Q11 Serializer/simulator integrity,5,delays 0–10 produce correct delivery frontier,test_delay_bounds,SURVIVES_SIMULATED,Tested in new deterministic suite; does not certify production or arbitrary adversarial coverage
Q12 Demographic/probabilistic semantics,1,exact rational mass normalization across populations,test_multivariate_distribution_exact,SURVIVES,Tested in new deterministic suite; does not certify production or arbitrary adversarial coverage
Q12 Demographic/probabilistic semantics,2,known fixed 30/8/10/10 example,test_archived_example_exact_values,SURVIVES,Tested in new deterministic suite; does not certify production or arbitrary adversarial coverage
Q12 Demographic/probabilistic semantics,3,key-overlap changes attack cost even if size fixed,test_overlap_can_reduce_fork_cost_without_changing_quorum_size,COUNTEREXAMPLE_UNIFORM_ASSUMPTION,Tested in new deterministic suite; does not certify production or arbitrary adversarial coverage
Q12 Demographic/probabilistic semantics,4,safety and availability can diverge,test_both_axes_availability_different_from_safety,COUNTEREXAMPLE_SAFETY_EQ_AVAILABILITY,Tested in new deterministic suite; does not certify production or arbitrary adversarial coverage
Q12 Demographic/probabilistic semantics,5,corruption monotonicity under worst-case placements,test_corruption_monotone,SURVIVES_SMALL_ENUMERATION,Tested in new deterministic suite; does not certify production or arbitrary adversarial coverage
File 11 — docs/ENGINEERING_DEFECT_AND_REPAIR_LOG.md
Original byte size: 6039 Original SHA-256: 7ba6ceb5cd0a68f1ebe0c8ec3418fcc334a719ed5cfac37ff86e52ee68628bfa Representation: Exact UTF-8 text
# Woven Census V4 — adversarial defect/repair ledger

**Date:** 13 November 2026. The source of prior V3 and geometry V01 modules was copied without alteration; all fixes below are in new V4 code, new test expectations or network-delivery simulator. No edits to R23/Chapter 15.

| ID | Discovery / failed check | Reproduction | Correction | Status |
|---|---|---|---|---|
| D-01 | Constructor checked only matching `Thread.id` and `Resource` keys, not ownership. An altered genesis state could attribute one thread to Bob while V3 required Alice. | First V4 bridge suite: test expected ownership rejection but received an earlier missing-signature error; mismatch not rejected at construction. | Reject geometry/v3 owner mismatch immediately in `CensusLedger.__init__`, before any signable proposal can be prepared. | **Repaired**, regression passes. |
| D-02 | One test expected the owner-transfer boundary error after it had mutated the V3 wave and invalidated the sidecar's wave digest. | The checker properly rejected the digest first; test's expected error was wrong. | Change test input to recompute *only* the sidecar `wave_hash` for targeted owner-preserving assertion. The checker still independently rejects unbound state-root fields. | **Test repaired**; both guards exercised. |
| D-03 | V3 `validate_intent` accepts Python `True` as an `int` expiry because `bool` subclasses `int` in Python. | New boolean-expiry adversarial test creates an otherwise valid V3 intent and demonstrates acceptance by V3's internal `_apply_wave`. | New V4 bridge enforces `type(expires_at_height) is int` and value ≥ height, so that malformed cross-interpreter intent is rejected. Existing V3 source deliberately left unchanged. | **Bridge hardened; V3 historical type quirk remains**. |
| D-04 | Simulator marked messages delivered, then called its advance routine again in the receiver, which saw an empty queue; 14 network tests failed and the CLI demo raised `NoneType` when trying to finalize. | First simulator run: 14 failures among 205 tests. | Introduced explicit delivered-mailbox draining (`link.delivered`), leaving ready messages in the receiver queue until consumed. Fixed a delay=1 test that incorrectly expected a packet at tick=0. | **Repaired**, simulator and all tests pass. |
| D-05 | A misleading genesis version mismatch was possible: geometry thread version 2 could be declared while V3 resource version was 0. | Additional adversarial constructor checks. | V4 rejects mismatch at genesis and rejects a nonempty preloaded geometry request list. | **Repaired**. |
| D-06 | Ledger no-double-sign durability is conditional: destroying/rolling back the SQLite vote record allows an honest key to sign a second candidate at the same height. | `test_db_rollback_can_double_sign_demonstration`, preserving both valid signed messages. | **Not repaired as a production guarantee.** Requires anti-rollback state or a verified remote witness/HSM protocol; V4 explicitly remains NO-GO for custody/consensus deployment. | **Open high-severity assumption**. |
| D-07 | Three-of-four quorum can be split into two-of-four votes for competing proposals with no faulty signers; one-vote-per-height prevents recovery. | `test_honest_split_votes_stall_without_byzantines`. | **Not repaired:** would need proved round change / locking / pacemaker (e.g., integrate with a known BFT implementation), not merely retime votes. | **Open blocking liveness defect**. |
| D-08 | Full dual certificates can conflict once sufficient signing keys are compromised, including when two axes share keys. | `test_overlimit_fork_exists_both_axes_disjoint` and `_shared_operators`; raw signed proof preserved in `results/ACTUAL_SIGNED_FORK_COUNTEREXAMPLES.json`. | This is outside the theorem's fault bound, so do not conceal or alter. | **Expected adversarial counterexample**. |
| D-09 | Unique Ed25519 keys do not imply unique independent operators. One operator can hold four critical keys across two disjoint rosters. | `test_disjoint_signing_keys_can_share_one_operator`, exact operator witness. | Added separate operator-census model and explicit governance/failure-domain assumptions. No real operator authentication implemented. | **Assumption sharpened; governance unresolved**. |
| D-10 | A signed V3 wave hash can anchor a geometry proposal digest but V3 alone does not execute geometry or pin its implementation version in genesis. | `test_policy_only_claim_does_not_skip_v3_signatures`, `test_swapped_policy_sidecar_rejected`. | V4 now independently validates geometry for every accepted state and recomputes composite roots. A V3-only client remains geometry-unaware. | **Research application integrated; native network integration still open**. |
| D-11 | Stateless epoch switching admits inconsistent trusted roots, each with honest local signatures. | `test_unrelated_genesis_rosters_can_each_certify_conflicting_slot`. | Require future certified epoch handoff and state-root transfer; intentionally not implemented. | **Open blocking epoch-rotation gap**. |
| D-12 | Weighted overlap bound `2Q−W` can be non-tight when weights are indivisible. | `test_weighted_lower_bound_can_be_strict` with (4,1,1,1). | Add exhaustive weighted census; forbid publishing uniform-signature threshold as a weighted-vote theorem. | **Math corrected**. |
| D-13 | No meaningful ledger performance measurement can be derived from synchronous local fixtures with O(h²) history replay. | `results/SINGLE_PROCESS_EXECUTION_TRACE.json`, 24 local waves. | Report elapsed time only as an instrumentation result. No claims of throughput advantage or latency under WAN/Byzantine faults. | **Claim bounded, optimization open**. |

**Security status:** Conditional static one-slot certificate safety and owner/witness-approved state-machine execution: **GO for further research**. A standalone Byzantine consensus protocol: **NO-GO**. Security of HSMs, real operator registries, legal rights, cross-shard execution, and network synchronization are not demonstrated.
File 12 — docs/REPRODUCE.md
Original byte size: 3946 Original SHA-256: 7e343a904840617a7551c39ebd7c7702482ea7bcbcb3bcf486a0eb2194b20119 Representation: Exact UTF-8 text
# Reproduction and chain of custody

This package is executable offline with Python 3.11+ and the libraries in `requirements.txt`. No network requests occur during the tests. All signing keys are predictable demo fixtures; **never use them for value, identity, or real contracts**.

## Source hierarchy

- `source_unchanged/woven_safe_v3.py`: byte-identical to Woven V3 `src/woven_safe.py`, SHA-256 `c74e1f55d99a17e4dbbf48fb79e2009572f32495423e07db32cc55ec0df82474`.
- `source_unchanged/woven_policy_v01.py`: byte-identical to the prior typed geometry engine, SHA-256 `1ba1e94dcb11270c4b81ae65e5f25c19ccfeac3983cb5b7b6c41d2b6ec7ad21d`.
- `baseline_v3/`: independently re-extracted original V3 sources and original tests; no modifications.
- `src/census_math.py`, `src/weighted_census.py`, `src/operator_census.py`: newly written mathematical census tools.
- `src/woven_census_bridge.py`: new composite policy/state verifier wrapping V3.
- `src/delivery_simulator.py`: deterministic delivery harness, **not a live network or consensus pacemaker**.
- `src/experiments.py`: regenerates exact counts, raw signed conflicting QC artifacts, and 24-wave execution trace.
- `tests/`: new adversarial exercises (includes deliberately constructed attacks *above* the fault assumptions).

## Commands from the extracted ZIP root

```bash
python -m pip install -r requirements.txt
PYTHONPATH=src:source_unchanged python -m pytest -q tests
cd baseline_v3 && PYTHONPATH=src python -m pytest -q tests && cd ..
PYTHONPATH=src:source_unchanged python src/census_math.py
PYTHONPATH=src:source_unchanged python src/weighted_census.py
PYTHONPATH=src:source_unchanged python src/operator_census.py
PYTHONPATH=src:source_unchanged python src/woven_census_bridge.py
PYTHONPATH=src:source_unchanged python src/delivery_simulator.py
PYTHONPATH=src:source_unchanged python src/experiments.py
python src/build_attack_matrix.py
```

In Jupyter, run `notebook/WOVEN_CENSUS_EXECUTED.ipynb` with its working directory set to this package root. The notebook includes exact quorum calculations, signed V4 demonstration and verification code. The signed evidence in `results/ACTUAL_SIGNED_FORK_COUNTEREXAMPLES.json` can be independently reverified using the distributed V3 verifier.

## Interpreting the test results

Passing pytest tests means the implemented observations matched expected results in those fixtures. It does **not** amount to formal verification of all possible asynchronous message schedules, arbitrary signed JSON parsing, or adaptive corruption. Counterexample construction is expected to return *success* when the hypothesized unconditional claim has been refuted.

`results/EXACT_QUORUM_CENSUS.json`: trusted uniform-key combinatorics and fixed-corruption sampling model.

`results/ACTUAL_SIGNED_FORK_COUNTEREXAMPLES.json`: **two contrary V3 certs at one height under a fault budget above the theorem bound**; includes raw vote signatures, owners' approvals and double-sign evidence. Not a fork within assumptions.

`results/SINGLE_PROCESS_EXECUTION_TRACE.json`: 24 owner-approved V4 geometry changes plus all signed-wave/state-root identifiers. No real-world performance claim.

`results/ADVERSARIAL_SUMMARY.json` and `docs/ADVERSARIAL_CLAIM_LEDGER.csv`: attack coverage by hypothesis and source test.

`docs/WOVEN_CENSUS_THEOREM_PAPER.md`: full mathematical assumptions, theorems, counterexamples, equation numbers and original literature references.

## Source and manuscript preservation

Original Woven V3 ZIP SHA-256: `5657a669e5c8bde62a184ff028c0ad3b6527cbce5e69a0ad75d90eba78ae95e1`.

Original R23 SHA-256: `efce8412ca72f7bea6bdc134686161cd016ddc9f80b21b2ce530417362240534`.

Frozen Chapter 15 span SHA-256: `b8a662009a2f0a82e944102de69aaa0baeef2ea52426c27a934a93ab6fadc054`.

The research package includes neither the R23 book nor its protected Chapter 15. Both were read for checksum verification only. No file was written to their original paths.
File 13 — docs/WOVEN_CENSUS_THEOREM_PAPER.md
Original byte size: 27810 Original SHA-256: 827db0a28fce5091c77635ff699c91167f8c7d8b3cd31cd2f6cb07e13f586811 Representation: Exact UTF-8 text
---
title: "The Woven Ledger Census: Exact Fork Bounds, Typed Contracts, and the Liveness Boundary"
subtitle: "Source-based formalization, constructive attacks, executable state-machine refinement, and falsification record"
author: "Independent technical research supplement to We Come Apart"
date: "13 November 2026"
---

# Status and findings

**Research classification:** PROVED *conditional combinatorial theorems*; EXECUTED *cryptographic and geometric research verifier*; REFUTED *unrestricted standalone Byzantine consensus and liveness claims*; UNRESOLVED *production security, network consensus, epochs, stable failure-domain independence, data availability, privacy, legal enforceability, and economic performance*.

**Scientific answer:** The theoretical papers can be authored now, but a publication advertising a *finished Byzantine consensus protocol* cannot. The current program is an authenticated certificate and deterministic contract-verification engine, not a live, independently verified implementation of PBFT, Tendermint/CometBFT, or HotStuff. A full adversarial node-to-node consensus specification would need a proved view-change/pacemaker/locking design or a rigorous refinement to an existing consensus engine. This document distinguishes mathematical truth from runnable fixtures and from unsupported production claims.

## 1. What Census means, and what it does not

There are two separate notions in the user's research history. The earlier **Census → Prime → Regime → Colony → Guild** line observes schemas, drift, effective sample size, witness identifiability and evidence under constraints; RGT's exact algebraic census is likewise an enumerative/mathematical program. Neither is a Byzantine decision procedure merely by producing an exact count. The Woven Ledger program below creates a **different, explicitly defined census of authenticated validator keys, quorum votes and resource/policy dependencies**. Its connection to the earlier Census idea is methodological—exact enumeration of a constrained state space—not an inherited blockchain safety proof. GAE, Brigade, RGT, Novelty Engine, and the source-code research systems are NOT invoked by any of the tests here.

Let a trusted genesis fix a network domain `d`, epoch `e`, two signing-key populations `V_w,V_e`, their public keys, the current owner-key registry and the initial application state. The census is

$$
\mathcal C_0=(d,e,V_w,V_e,K_{\mathrm{owner}},S_0,\operatorname{Hash}(\mathrm{code\ version})). \tag{1}
$$

In the historical V3 source the hash of the *code version* is **not** a native genesis field; in the new V4 research application the policy domain is pinned by verifier configuration but not securely negotiated over a network. Equation (1) is the desired production specification, NOT a statement that original V3 already implemented code-version governance.

An observed vote multiset is not consensus:

$$
\mathcal V_{a,h} =\{(i,H(m),\sigma_i): i\in V_a,\ \operatorname{Verify}_{K_i}(m,\sigma_i)=1\},\quad a\in\{w,e\}. \tag{2}
$$

Counting distinct authenticated public keys proves only a count of **authorized signing keys**. Whether they have independent administrators, real human identities, network reachability, uncompromised keys or honest behavior is outside that count. A byzantine-proposer counterexample with zero faulty validators is constructed in the test suite: all four honestly sign *different* proposals and lock the height; neither candidate achieves the quorum of three.

## 2. The exact safety claim

For an axis `a` with fixed committee size `n_a`, threshold `q_a`, and a single certificate slot `(network,epoch,height,axis)`, define a QC for wave `x` by

$$
QC_a(x)=\{(i,\sigma_i): i\in V_a,\ |QC_a|\ge q_a,\ \operatorname{Verify}(i,\sigma_i,x,a,e,h)=1\}. \tag{3}
$$

Honest signer invariant: no correct member signs two distinct `wave_hash` values for the same `(network,axis,epoch,height)`. This is a *stateful assumption*; the V3 SQLite vote guard enforces it while durable storage and keys survive, but an adversarial test erases/rolls back that log and demonstrates a real double signature.

### T1 — Quorum intersection (proved)

For any two subsets of a population of size `n_a` with cardinalities at least `q_a`, the pigeonhole principle gives

$$
|Q_a\cap Q'_a|=|Q_a|+|Q'_a|-|Q_a\cup Q'_a| \ge 2q_a-n_a \equiv\delta_a. \tag{4}
$$

When `2q_a>n_a`, `δ_a>0`; otherwise, two disjoint valid quorums may exist with **zero** equivocation, so an unconditional same-slot safety assertion is false. Equation (4) is a combinatorial identity, not a new consensus primitive. See Malkhi and Reiter, *Byzantine quorum systems* (1997).

For V3's static committee rule `f_a=floor((n_a-1)/3)` and `q_a=n_a-f_a`, we have

$$
\delta_a=n_a-2f_a,\qquad q_a=n_a-f_a. \tag{5}
$$

For `n=3f+1` this simplifies to `q=2f+1`, `δ=f+1`. Its simple symmetric version does not apply automatically to weighted stakes, overlapping operator domains, membership rotation, or mutable validator registries.

### T2 — One-axis safety (proved conditionally)

If fewer than `δ_a` signing keys can equivocate inside axis `a`, two conflicting *valid* same-slot `QC_a` certificates cannot exist. **Proof:** T1 requires at least `δ_a` common signers across two conflicting quorums. Correct signers cannot sign both, so all members in the common intersection must be faulty. Contradiction when the faulty cardinality is smaller. The existence of a QC requires data validation separately; signatures alone do not establish state-transition validity.

$$
B_a < \delta_a\quad\Longrightarrow\quad \neg\exists x\ne y:\ QC_a(x)\land QC_a(y). \tag{6}
$$

### T3 — Dual-axis safety as an OR barrier (proved conditionally)

The Woven certificate requires the **same wave digest** to pass both axes:

$$
QC_{w\land e}(x)=QC_w(x)\land QC_e(x). \tag{7}
$$

Two distinct dual QCs at one slot require each axis to equivocate beyond its intersection bound. Thus:

$$
\bigl(B_w<\delta_w\ \lor\ B_e<\delta_e\bigr)\quad\Longrightarrow\quad
\neg\exists x\ne y:\ QC_{w\land e}(x)\land QC_{w\land e}(y). \tag{8}
$$

The **AND** on commitment supplies an **OR** safety barrier, but an AND availability requirement: every required axis must deliver `q_a` valid signed votes. This asymmetry is a consequence of set intersection, not a claim of better consensus performance.

### T4 — Exact minimum compromised **key identities** for two dual-QC forks (proved; enumerated)

Let the axis key sets share exactly `s=|V_w∩V_e|` identical public-key identities. Define `δ_w=max(0,2q_w-n_w)` and similarly `δ_e`. Under a single-slot signing model, the minimum number of distinct key identities needing to equivocate in order for two contradictory dual QCs to *exist* is

$$
\boxed{b_{\mathrm{key,min}}=\delta_w+\delta_e-\min(s,\delta_w,\delta_e)}. \tag{9}
$$

**Lower bound:** T1 requires a bad-signing set of size `δ_w` on warp and size `δ_e` on weft. At most `min(s,δ_w,δ_e)` members can satisfy both requirements with the same public key. Their union has at least the boxed cardinality.

**Achievability:** Select two smallest-intersection quorums of size `q_a` on each axis, whose intersection has exactly `δ_a`, by partitioning the remaining `n_a-δ_a=2(n_a-q_a)` keys between the alternatives. Pick the two forced intersections to share as many of the `s` cross-axis identities as possible. Give those shared and remaining forced-intersection identities to a Byzantine controller, and have all other signers vote once on one side. The constructed two QCs exist. This is an *existential attack under compromised keys*; it is **not** a guarantee that an attacker can induce a fork on demand with a network, clients, owner authorizations and correct protocol locks.

For two independent 4-key rosters with `q_w=q_e=3`:

| Shared exact signing keys `s` | Theoretical `b_key,min` | Exhaustive enumeration |
|---:|---:|---:|
| 0 | 4 | 4 |
| 1 | 3 | 3 |
| 2 | 2 | 2 |
| 3 | 2 | 2 |
| 4 | 2 | 2 |

The `src/census_math.py` exhaustive solver enumerates each pair of q-subsets on each axis and returns the minimal union of their mandatory double-signers. This re-verifies equation (9) for tested committee sizes 3–6 and mixed committee sizes, independently of the closed-form calculation. The `tests/test_byzantine_counterexamples.py` source builds **two actual V3 certificate objects**, each satisfying Ed25519 signature verification and valid owner authorization, at a common height and parent, for both `s=0` and `s=2`. A `signed_double_vote_evidence` map contains both raw signature bytes for each equivocal key.

### T5 — Key census is not an independent-operator census (counterexample, refutes naive resilience)

Let `o:V_w∪V_e→Operators` assign each public key to its controlling failure domain. The actual compromise cost, when compromising one operator reveals all its keys, is

$$
 b_{\mathrm{operator,min}}=
 \min_{Q_w,Q'_w,Q_e,Q'_e}\left|
 \left\{o(k): k\in (Q_w\cap Q'_w)\cup(Q_e\cap Q'_e)\right\}\right|. \tag{10}
$$

For disjoint four-key committees equation (9) yields `b_key,min=4`; place the four required keys under **one operator** and (10) becomes **one operator**. The `operator_census.py` exhaustively constructs a signed-key witness. Therefore the headline “four independent Byzantine corruptions” is **false without genuine failure-domain independence**, even if the public keys are unique and share no bytes across axes. Real-world independence needs governance and observability, not a hash or an aesthetic grid.

## 3. Weighted census: the linear lower bound can be loose

For a weighted committee with total signing weight `W_a`, threshold `Q_a`, any two weight-quorums satisfy

$$
 w(Q_a\cap Q'_a)\ge\max\{0,2Q_a-W_a\}. \tag{11}
$$

This is necessary, not always tight with indivisible keys. Counterexample: weights `(4,1,1,1)`, `W=7`, `Q=5`: equation (11) gives **3**, but any certified quorum must contain the weight-4 identity; the exact minimum intersection weight is **4**. The `weighted_census.py` solver enumerates all feasible quorums and returns the actual overlap and operator-cost witness. An arbitrary stake-weighted V3 implementation was **not** built; weighted census remains a mathematical extension only. If committee weights are continuously mutable or keys can be split, the trust model changes.

## 4. Full state transition validity is separate from certificates

The experimental typed-geometry application stores a sparse lattice occupancy map

$$
 O_h: C_w\times C_e\rightharpoonup Resources,\qquad
 \mathrm{Unique}(O_h)\iff \forall c,\ |O_h(c)|\le 1. \tag{12}
$$

Uniqueness applies to a full coordinate pair `(c_w,c_e)`; an individual warp or weft axis coordinate may appear in many crossings. The policy interpreter represents `UNBOUND`, `ANNOTATION`, `CROSS_WITNESS` and `PIN` as explicitly distinct modes; a projected crossing is not automatically a mechanical or authorization edge. The installed `Gap` rules constrain specified endpoints by integer Manhattan distance, and *do not assert preservation of all continuous physical distances*.

For an owner-authorized proposal `p` with affected set `D(p)`, the new bridge imposes an application dependency requirement:

$$
 D(p)= \{\mathrm{V3\ resource\ IDs\ touched\ by\ the\ sole\ intent}\},\tag{13}
$$

and every V3 touch must be an **owner-preserving version advance** in this research bridge. Proposals modifying coordinates, bindings or spacing constraints require the owner/witness approvals declared by `woven_policy_v01.py`. They are bound to the exact proposal hash and to the signed V3 wave by

$$
 requestID_{V3}=\mathrm{``geo\mbox{-}v01\mbox{-}''}\parallel H_{G}(p). \tag{14}
$$

The signed wave digest includes the intent and its anchored request ID. The supplemental receipt describes the full pre/post composite root

$$
 R_h=H(\mathtt{V4\_COMPOSITE},G,\mathrm{head}_h,
      H(S_{\mathrm{V3},h}),H(S_{\mathrm{geometry},h}),\mathrm{seen}_h,\mathrm{policy\ domain}). \tag{15}
$$

The verifier **recomputes** this root from the signed wave, verified policy approvals, resource state and deterministic geometry execution. A forged, altered, stale or missing receipt is rejected. A V3 certificate alone is **not** enough to claim valid geometry finality; V3 has no native geometry interpreter, so an ordinary V3-only client has not performed this validation.

### T6 — Atomic same-ledger geometry transitions (proved under interpreter correctness)

Let the validators use identical deterministic policy/code versions and initial state. Define the transition

$$
 \delta(S_h,p)=
 \begin{cases}
  S_{h+1} & \text{if owner/witness signatures, versions, occupancy, gaps and dependency census all pass},\\
  \bot & \text{otherwise}.
 \end{cases} \tag{16}
$$

The bridge computes the next V3 resource state and next geometry state *without mutating the current ledger*, verifies both, then appends the complete certificate/receipt. By induction on `h`, the initial unique-occupancy condition and every checked gap/policy invariant remain true in each accepted state. Rejection leaves the prior committed state unchanged. This is a **state-machine safety proof**, not proof of distributed transaction atomicity across separate shards or contractual legal effect. The tests execute 24 consecutive signed state transitions with verifiable state roots.

### T7 — Valid finality is stronger than a raw certificate (definitional and executed)

$$
 \mathrm{Final}_h = QC_w(h)\land QC_e(h)\land
  \mathrm{OwnerAuth}(h)\land\mathrm{PolicyValid}(h)
  \land\mathrm{ParentValid}(h)\land\mathrm{VersionValid}(h). \tag{17}
$$

Hence `Final ⇒ OwnerAuth`, `Final ⇒ QC_w∧QC_e`. The converse implications are **false**: an owner signature is not a quorum, and six signed validator votes on an invalid geometry receipt are not a valid composite transition. This corrects the earlier overstatement that none of five distinct relationships implies any other. **Connection, mechanical influence, communication, authorization and finality are different predicates, with explicit dependency implications when valid finality is defined as a conjunction.**

### T8 — Certified prefix agreement (conditional proof)

Assume every correct verifier starts with the same genesis, verifies *every* parent and application transition, and at least one axis meets T2 at every occupied height of the fixed epoch. If two accepted histories differ, select the first height `h` at which their certified wave digests differ. Both would then have two valid QCs at that height for the same parent, contradicting T3. Therefore accepted histories are prefix-comparable.

$$
 \mathrm{SameTrustedGenesis}\land\mathrm{SafeQC}\land\mathrm{DeterministicApply}
 \implies H_1\preceq H_2\ \lor\ H_2\preceq H_1. \tag{18}
$$

This does not prove that the system will ever produce an accepted history, that there is a single socially legitimate genesis, that state will be available after pruning, or that an epoch change without a certified transition is safe.

## 5. What the census does **not** establish: liveness and Byzantine consensus

### T9 — Both-axis availability (proved counting fact, not progress)

If `b_a` validators on axis `a` refuse to sign, there can be enough **nonfaulty responsive** votes to reach a quorum only if

$$
 n_a-b_a\ge q_a\quad\text{for both }a\in\{w,e\}. \tag{19}
$$

Under a valid proposal and eventually delivered responsive honest votes, this condition suffices for the *single-candidate delivery simulator* to commit. It does NOT suffice for arbitrary leader schedules, conflicting locked states, Byzantine invalid proposals, network partitions or a real asynchronous protocol. The simulator uses integer delivery ticks; it does not model cryptographic TLS channels, independently running processes or a Tendermint/HotStuff pacemaker.

### T10 — All-honest indefinite stall in the current V3 rules (constructive counterexample)

Take `n_w=n_e=4`, `q_w=q_e=3`, with **zero Byzantine validators**. For each axis, have two honest voters sign wave `A` and the other two honest voters sign authorized competing wave `B` at the same height. Their durable per-height vote record forbids a second signature. Both wave hashes have at most two votes on each axis; neither has a certificate. Timeouts or repeated census counting do not free the previous votes. The V3 code has no view-change or lock-transfer proof.

$$
 |Q_w(A)|=|Q_w(B)|=|Q_e(A)|=|Q_e(B)|=2<3,
 \quad \mathrm{Progress}=\mathrm{False}. \tag{20}
$$

This disproves the unconditional “census implies progress” conjecture even *without* faulty validators. A new live protocol must implement a proved round-change mechanism; simply adding `round` to the vote domain and allowing free re-signing can destroy safety. Tendermint/CometBFT prevote/precommit and lock justification, or HotStuff chained QCs and view-change rules, are appropriate existing bases, not components the Woven Ledger has already recreated. The FLP theorem also rules out deterministic guaranteed termination in a fully asynchronous model with even one process failure.

### T11 — Conditional single-candidate completion (proved in restricted simulator)

Assume a correct proposer sends exactly one valid candidate, no conflicting signatures were emitted at this height, the owner approvals exist, and at least `q_a` honest validators on both axes deliver valid votes within bounded delay `D_a`. By tick `max(D_w,D_e)` the aggregator can assemble both QCs, independently verify the composite transition and append the single wave. The executable simulator confirms this under delays, duplicate packets and up to one silent validator on each four-member axis. This is a **restricted completion lemma**, not Byzantine liveness.

### T12 — Across-epoch safety fails without certified handoff (counterexample)

Two disjoint trusted-genesis roots with independent validator rosters can each certify conflicting height-one transitions while every validator signs only one message. Clients trusting different genesis roots then accept different histories. These are **not two valid histories from the same trust root**; the result demonstrates why a new epoch's membership must be selected by a transition certified under the old trusted chain, rather than by independently asserted rosters. See `tests/test_epoch_without_handoff.py`. Equation (18) cannot be applied across arbitrary roots.

## 6. Exact committee-risk census (not a real attack-rate estimate)

Suppose `N` distinct **independently corruptible** operators exist, exactly `K` are corrupted, two committee slots of sizes `n_w,n_e` are disjoint, and the corrupted positions are uniformly random. The exact joint distribution is multivariate hypergeometric:

$$
 P(B_w=i,B_e=j)=
 \frac{\binom{n_w}{i}\binom{n_e}{j}\binom{N-n_w-n_e}{K-i-j}}{\binom NK}. \tag{21}
$$

Therefore the probability the **necessary committee corruption threshold** is met on both axes is

$$
 P_{\mathrm{both\ unsafe}}=\sum_{i\ge\delta_w}\sum_{j\ge\delta_e}
 P(B_w=i,B_e=j), \tag{22}
$$

and the probability at least one axis loses that threshold is

$$
 P_{\mathrm{either\ unsafe}}=P(B_w\ge\delta_w\ \lor\ B_e\ge\delta_e). \tag{23}
$$

With `N=30`, `K=8`, `n_w=n_e=10`, `q_w=q_e=7`, `δ_w=δ_e=4`, exact rational arithmetic gives

$$
 P_{\mathrm{both\ unsafe}}=\frac{196}{26013}=0.007534694\ldots,\tag{24}
$$

$$
 P_{\mathrm{either\ unsafe}}=\frac{302}{667}=0.452773613\ldots,\tag{25}
$$

and the probability that both have enough honest voters to form q-signature certificates if all Byzantine voters are silent is

$$
 P_{\mathrm{both\ honest\ quorum}}=\frac{365}{667}=0.547226387\ldots.\tag{26}
$$

![Small exact census: minimum compromised signing identities versus shared keys](figures/EXACT_KEY_OVERLAP_THRESHOLD.png){width=80%}

![Necessary corruption thresholds under the fixed, uniform placement model](figures/EXACT_MODEL_RISK_CURVES.png){width=80%}

The first probability is **not** the probability that an actual Byzantine fork occurs. It is a probability that the *membership corruption necessary for a fork* is reached under the artificial sampling model. Real operators are not uniformly corrupted, committees may share operators who control distinct keys, adversaries may corrupt after viewing committee assignment, and no adversarial network/process simulation has certified a deployment's risks. The conditional safety/availability distinction is independent of these probabilistic numbers.

## 7. Test programme: how the proof was attacked

The package includes three test groups:

1. **Original V3 reference regression:** the original source and tests are included without modification in `baseline_v3/`; `pytest -q baseline_v3/tests` executed independently. These tests check signatures, domain separation, prefix consistency, resource validity and known assumption-breaking counterexamples.
2. **New census & V4 bridge suite:** `pytest -q tests`, covering set-intersection exact enumeration, weighted quorums, operator aggregation, real signed conflicting QCs, crash persistence, policy owner/witness requirements, occupancy uniqueness, gap contracts, 24-wave hash-linked execution and simulated packet delays.
3. **Independent adversarial and executable evidence:** `results/ACTUAL_SIGNED_FORK_COUNTEREXAMPLES.json` records both mutually conflicting valid quorum certificates, their signers' signatures and verifiable double-sign evidence; `results/EXACT_QUORUM_CENSUS.json` contains exact rational risk calculations; `results/SINGLE_PROCESS_EXECUTION_TRACE.json` records every signed wave's composite state root and vote count.

At least three distinct antagonistic approaches attack each positive claim in `docs/ADVERSARIAL_CLAIM_LEDGER.csv`: (i) variation of assumptions and intersection cardinalities; (ii) forged/conflicting authenticated signatures; (iii) state-machine and transport schedule counterexamples. The suite's passing result **does not certify a software implementation against all possible unmodelled attacks**. Known failures discovered during this iteration are retained in `docs/ENGINEERING_DEFECT_AND_REPAIR_LOG.md` with the original failing conditions and the modifications made.

## 8. Efficiency, complexity, and niche uses

The current reference is intentionally inefficient: a full history of length `h` is replayed on every `CensusLedger.audit` call. If each historical height contains constant bounded work, one append costs at least `Ω(h)` and a full `h`-wave run incurs `Ω(h²)` cumulative replay. Cryptographic signature verification and policy evaluation costs increase with signers and affected dependencies. The measured 24-wave single-process time in the trace is useful only to confirm execution; it is **not** throughput, latency or consensus performance, and not comparable to any published BFT benchmark.

A potentially useful niche is **typed cross-domain consent**: independently run services could insist that two constituencies sign the same exact state transition, while affected owners/witnesses authorize only their own resources. Another is **source-critical provenance**: documentary and rights-bearing records use pinned, hash-addressed receipts and explicit accountability evidence. Those designs may be valuable even when slower than a single-committee BFT ledger. No comparative advantage has been measured.

The cost of mandatory dual-axis voting is at least two independent quorum collections. Optional annotations and projected crossings are not validator votes. The geometry is not a network topology, and a mechanical ripple is not a protocol message or instant finality. Equation (17), not a woven picture, defines accepted agreement.

## 9. Security boundary and what must be implemented next

| Property | Present result | Unresolved gate |
|---|---|---|
| Certificate safety | Proven conditional quorum intersection | Honest no-double-sign; trusted static roster; operator registry |
| Owner authorization | Verified Ed25519 owner/witness approvals | Legal authority, coercion, key custody, recovery |
| Typed contract correctness | Deterministic V4 application checks | Native integration with all validators and protocol/code hash governance |
| Prefix finality | Conditional same-root induction | State availability, verified checkpoint/pruning, epoch transition |
| Fork accountability | Actual signed equivocation evidence above bound | Misattribution/stolen keys, slashing and appeal rules |
| Liveness | Restricted single-candidate completion only | Proven Byzantine locks, view change, pacemaker, synchrony assumptions |
| Real network | Deterministic delayed-packet simulator only | Independent processes, authenticated transport, gossip, partitions |
| Privacy | None | Encryption and access control without destroying necessary auditability |
| Economic or computational improvement | None | Matched benchmark against existing consensus cores and workloads |
| Continuous geometry/topology | Not claimed | Exact no-passage semantics, robust spatial index and collision closure |
| Cross-shard atomicity | Not claimed | Explicit transactional commit/abort/timeout protocol |
| Production security | NO-GO | Independent code audit, fuzzing, hardened parsing, replay/snapshot recovery |

The closest paper-ready statement is therefore: *A dual-axis typed-resource certificate system has a precise, computable minimum-fork-key census and authenticated, deterministic state-validation semantics under pinned rosters and no-equivocation assumptions. It is not, in isolation, an eventually terminating Byzantine consensus algorithm.*

## 10. Original sources and attribution

- Dahlia Malkhi and Michael Reiter, **Byzantine quorum systems** (1997). ACM STOC, DOI `10.1145/258533.258650`. Core quorum intersection predates this design. https://doi.org/10.1145/258533.258650
- Dahlia Malkhi, Michael K. Reiter, and Avishai Wool, **The Load and Availability of Byzantine Quorum Systems** (2000), *SIAM Journal on Computing* 29(6). The adversarial masking/availability tradition predates this design. https://users.ece.cmu.edu/~reiter/papers/2000/JoC.pdf
- Michael J. Fischer, Nancy A. Lynch, and Michael S. Paterson, **Impossibility of Distributed Consensus with One Faulty Process** (1985), *JACM* 32(2). https://groups.csail.mit.edu/tds/papers/Lynch/jacm85.pdf
- Cynthia Dwork, Nancy Lynch, and Larry Stockmeyer, **Consensus in the Presence of Partial Synchrony** (1988), *JACM*. https://research.ibm.com/publications/consensus-in-the-presence-of-partial-synchrony
- Maofan Yin, Dahlia Malkhi, Michael K. Reiter, Guy Golan Gueta, and Ittai Abraham, **HotStuff: BFT Consensus in the Lens of Blockchain** (2019), arXiv:1803.05069. https://arxiv.org/abs/1803.05069
- CometBFT formal consensus and signing specifications. https://github.com/cometbft/cometbft/blob/main/spec/consensus/consensus.md and https://github.com/cometbft/cometbft/blob/main/spec/consensus/signing.md
- George Danezis, Eleftherios Kokoris Kogias, Alberto Sonnino, and Alexander Spiegelman, **Narwhal and Tusk** (2022), *EuroSys*. https://doi.org/10.1145/3492321.3519594
- Simon Josefsson and Ilari Liusvaara, **RFC 8032: Edwards-Curve Digital Signature Algorithm (EdDSA)** (2017). https://www.rfc-editor.org/rfc/rfc8032.html
- Joshua Endsley Klein, earlier Woven Ledger Interlude IV drafts and V3 research archive (2026). These are the *local project sources*, not independent consensus literature. Both original V3 and typed policy V01 reference implementations are included unchanged with hashes.

No technical correctness claim in this paper depends on the missing, incorrectly presumed ten-section manuscript chapter. No claim is made that GAE, Brigade, RGT, or the Novelty Engine produced a Byzantine proof. Nothing in R23 or frozen Chapter 15 was edited.
File 14 — docs/WOVEN_CENSUS_THEOREM_PAPER.pdf
Original byte size: 230695 Original SHA-256: 4ff6ecad091dd51ac4a82fa63c283bb7ac4ed1975c356c342fc1fe4855bf049f Representation: PDF page text
Extracted PDF page 1 / 10
 The Woven Ledger Census: Exact Fork Bounds, Typed
         Contracts, and the Liveness Boundary

   Source-based formalization, constructive attacks, executable state-machine
                      refinement, and falsification record


        Independent technical research supplement to We Come Apart


                         13 November 2026


Status and findings

Research classification: PROVED conditional combinatorial theorems; EXECUTED crypto-
graphic and geometric research verifier; REFUTED unrestricted standalone Byzantine consensus
and liveness claims; UNRESOLVED production security, network consensus, epochs, stable failure-
domain independence, data availability, privacy, legal enforceability, and economic performance.

Scientific answer: The theoretical papers can be authored now, but a publication advertising a
finished Byzantine consensus protocol cannot. The current program is an authenticated certificate
and deterministic contract-verification engine, not a live, independently verified implementation of
PBFT, Tendermint/CometBFT, or HotStuff. A full adversarial node-to-node consensus specification
would need a proved view-change/pacemaker/locking design or a rigorous refinement to an existing
consensus engine.  This document distinguishes mathematical truth from runnable fixtures and
from unsupported production claims.


1. What Census means, and what it does not

There are two separate notions in the user’s research history. The earlier Census →Prime →
Regime →Colony →Guild line observes schemas, drift, effective sample size, witness identi-
fiability and evidence under constraints; RGT’s exact algebraic census is likewise an enumera-
tive/mathematical program. Neither is a Byzantine decision procedure merely by producing an
exact count. The Woven Ledger program below creates a different, explicitly defined census of
authenticated validator keys, quorum votes and resource/policy dependencies. Its connec-
tion to the earlier Census idea is methodological—exact enumeration of a constrained state space—
not an inherited blockchain safety proof. GAE, Brigade, RGT, Novelty Engine, and the source-code
research systems are NOT invoked by any of the tests here.

Let a trusted genesis fix a network domain d, epoch e, two signing-key populations V_w,V_e, their
public keys, the current owner-key registry and the initial application state. The census is

                   𝒞0 = (𝑑, 𝑒, 𝑉𝑤, 𝑉𝑒, 𝐾owner, 𝑆0, Hash(code version)).                       (1)

In the historical V3 source the hash of the code version is not a native genesis field; in the new V4
research application the policy domain is pinned by verifier configuration but not securely negoti-
ated over a network. Equation (1) is the desired production specification, NOT a statement that
original V3 already implemented code-version governance.

An observed vote multiset is not consensus:

           𝒱𝑎,ℎ= {(𝑖, 𝐻(𝑚), 𝜎𝑖) ∶𝑖∈𝑉𝑎, Verify𝐾𝑖(𝑚, 𝜎𝑖) = 1},  𝑎∈{𝑤, 𝑒}.              (2)


                                       1
Extracted PDF page 2 / 10
Counting distinct authenticated public keys proves only a count of authorized signing keys.
Whether they have independent administrators, real human identities, network reachability, un-
compromised keys or honest behavior is outside that count. A byzantine-proposer counterexample
with zero faulty validators is constructed in the test suite: all four honestly sign different proposals
and lock the height; neither candidate achieves the quorum of three.


2. The exact safety claim

For an axis a with fixed committee size n_a, threshold q_a, and a single certificate slot (net-
work,epoch,height,axis), define a QC for wave x by

           𝑄𝐶𝑎(𝑥) = {(𝑖, 𝜎𝑖) ∶𝑖∈𝑉𝑎, |𝑄𝐶𝑎| ≥𝑞𝑎, Verify(𝑖, 𝜎𝑖, 𝑥, 𝑎, 𝑒, ℎ) = 1}.             (3)

Honest signer invariant: no correct member signs two distinct wave_hash values for the same (net-
work,axis,epoch,height). This is a stateful assumption; the V3 SQLite vote guard enforces it while
durable storage and keys survive, but an adversarial test erases/rolls back that log and demon-
strates a real double signature.


T1 — Quorum intersection (proved)

For any two subsets of a population of size n_a with cardinalities at least q_a, the pigeonhole prin-
ciple gives

               |𝑄𝑎∩𝑄′𝑎| = |𝑄𝑎| + |𝑄′𝑎| −|𝑄𝑎∪𝑄′𝑎| ≥2𝑞𝑎−𝑛𝑎≡𝛿𝑎.                    (4)

When 2q_a>n_a, δ_a>0; otherwise, two disjoint valid quorums may exist with zero equivocation, so
an unconditional same-slot safety assertion is false. Equation (4) is a combinatorial identity, not a
new consensus primitive. See Malkhi and Reiter, Byzantine quorum systems (1997).

For V3’s static committee rule f_a=floor((n_a-1)/3) and q_a=n_a-f_a, we have

                     𝛿𝑎= 𝑛𝑎−2𝑓𝑎,   𝑞𝑎= 𝑛𝑎−𝑓𝑎.                                (5)

For n=3f+1 this simplifies to q=2f+1, δ=f+1. Its simple symmetric version does not apply automati-
cally to weighted stakes, overlapping operator domains, membership rotation, or mutable validator
registries.


T2 — One-axis safety (proved conditionally)

If fewer than δ_a signing keys can equivocate inside axis a, two conflicting valid same-slot QC_a
certificates cannot exist. Proof: T1 requires at least δ_a common signers across two conflicting
quorums. Correct signers cannot sign both, so all members in the common intersection must be
faulty. Contradiction when the faulty cardinality is smaller. The existence of a QC requires data
validation separately; signatures alone do not establish state-transition validity.

              𝐵𝑎< 𝛿𝑎 ⟹  ¬∃𝑥≠𝑦∶𝑄𝐶𝑎(𝑥) ∧𝑄𝐶𝑎(𝑦).                         (6)


T3 — Dual-axis safety as an OR barrier (proved conditionally)

The Woven certificate requires the same wave digest to pass both axes:

                          𝑄𝐶𝑤∧𝑒(𝑥) = 𝑄𝐶𝑤(𝑥) ∧𝑄𝐶𝑒(𝑥).                                (7)





                                       2
Extracted PDF page 3 / 10
Two distinct dual QCs at one slot require each axis to equivocate beyond its intersection bound.
Thus:

         (𝐵𝑤< 𝛿𝑤∨𝐵𝑒< 𝛿𝑒) ⟹  ¬∃𝑥≠𝑦∶𝑄𝐶𝑤∧𝑒(𝑥) ∧𝑄𝐶𝑤∧𝑒(𝑦).              (8)

The AND on commitment supplies an OR safety barrier, but an AND availability requirement: ev-
ery required axis must deliver q_a valid signed votes.  This asymmetry is a consequence of set
intersection, not a claim of better consensus performance.


T4 — Exact minimum compromised key identities for two dual-QC forks (proved; enumer-
ated)

Let the axis key sets share exactly s=|V_w∩V_e| identical public-key identities. Define δ_w=max(0,2q_w-
n_w) and similarly δ_e. Under a single-slot signing model, the minimum number of distinct key
identities needing to equivocate in order for two contradictory dual QCs to exist is

                                       𝑏key,min = 𝛿𝑤+ 𝛿𝑒−min(𝑠, 𝛿𝑤, 𝛿𝑒) .                               (9)

Lower bound: T1 requires a bad-signing set of size δ_w on warp and size δ_e on weft. At most
min(s,δ_w,δ_e) members can satisfy both requirements with the same public key. Their union has
at least the boxed cardinality.

Achievability: Select two smallest-intersection quorums of size q_a on each axis, whose intersec-
tion has exactly δ_a, by partitioning the remaining n_a-δ_a=2(n_a-q_a) keys between the alterna-
tives. Pick the two forced intersections to share as many of the s cross-axis identities as possible.
Give those shared and remaining forced-intersection identities to a Byzantine controller, and have
all other signers vote once on one side. The constructed two QCs exist. This is an existential attack
under compromised keys; it is not a guarantee that an attacker can induce a fork on demand with
a network, clients, owner authorizations and correct protocol locks.

For two independent 4-key rosters with q_w=q_e=3:

   Shared exact signing keys s           Theoretical b_key,min        Exhaustive enumeration

                        0                          4                          4
                        1                          3                          3
                        2                          2                          2
                        3                          2                          2
                        4                          2                          2


The src/census_math.py exhaustive solver enumerates each pair of q-subsets on each axis and
returns the minimal union of their mandatory double-signers.  This re-verifies equation (9) for
tested committee sizes 3–6 and mixed committee sizes, independently of the closed-form calcu-
lation. The tests/test_byzantine_counterexamples.py source builds two actual V3 certificate
objects, each satisfying Ed25519 signature verification and valid owner authorization, at a com-
mon height and parent, for both s=0 and s=2. A signed_double_vote_evidence map contains both
raw signature bytes for each equivocal key.


T5 — Key census is not an independent-operator census (counterexample, refutes naive
resilience)

Let o:V_w∪V_e→Operators assign each public key to its controlling failure domain. The actual com-
promise cost, when compromising one operator reveals all its keys, is

                     𝑏operator,min =    min    |{𝑜(𝑘) ∶𝑘∈(𝑄𝑤∩𝑄′𝑤) ∪(𝑄𝑒∩𝑄′𝑒)}| .            (10)
                                 𝑄𝑤,𝑄′𝑤,𝑄𝑒,𝑄′𝑒


                                       3
Extracted PDF page 4 / 10
For disjoint four-key committees equation (9) yields b_key,min=4; place the four required keys under
one operator and (10) becomes one operator. The operator_census.py exhaustively constructs
a signed-key witness. Therefore the headline “four independent Byzantine corruptions” is false
without genuine failure-domain independence, even if the public keys are unique and share
no bytes across axes. Real-world independence needs governance and observability, not a hash or
an aesthetic grid.


3. Weighted census: the linear lower bound can be loose

For a weighted committee with total signing weight W_a, threshold Q_a, any two weight-quorums
satisfy

                    𝑤(𝑄𝑎∩𝑄′𝑎) ≥max{0, 2𝑄𝑎−𝑊𝑎}.                           (11)

This is necessary, not always tight with indivisible keys. Counterexample: weights (4,1,1,1), W=7,
Q=5: equation (11) gives 3, but any certified quorum must contain the weight-4 identity; the exact
minimum intersection weight is 4. The weighted_census.py solver enumerates all feasible quorums
and returns the actual overlap and operator-cost witness. An arbitrary stake-weighted V3 imple-
mentation was not built; weighted census remains a mathematical extension only.  If committee
weights are continuously mutable or keys can be split, the trust model changes.


4. Full state transition validity is separate from certificates

The experimental typed-geometry application stores a sparse lattice occupancy map

         𝑂ℎ∶𝐶𝑤× 𝐶𝑒⇀𝑅𝑒𝑠𝑜𝑢𝑟𝑐𝑒𝑠,    Unique(𝑂ℎ) ⟺∀𝑐, |𝑂ℎ(𝑐)| ≤1.           (12)

Uniqueness applies to a full coordinate pair (c_w,c_e); an individual warp or weft axis coor-
dinate may appear in many crossings.  The policy interpreter represents UNBOUND, ANNOTATION,
CROSS_WITNESS and PIN as explicitly distinct modes; a projected crossing is not automatically a
mechanical or authorization edge. The installed Gap rules constrain specified endpoints by integer
Manhattan distance, and do not assert preservation of all continuous physical distances.

For an owner-authorized proposal p with affected set D(p), the new bridge imposes an application
dependency requirement:

                  𝐷(𝑝) = {V3 resource IDs touched by the sole intent},                  (13)

and every V3 touch must be an owner-preserving version advance in this research bridge. Pro-
posals modifying coordinates, bindings or spacing constraints require the owner/witness approvals
declared by woven_policy_v01.py. They are bound to the exact proposal hash and to the signed V3
wave by

                         𝑟𝑒𝑞𝑢𝑒𝑠𝑡𝐼𝐷𝑉3 = ‶geo-v01-″ ∥𝐻𝐺(𝑝).                          (14)

The signed wave digest includes the intent and its anchored request ID. The supplemental receipt
describes the full pre/post composite root

     𝑅ℎ= 𝐻(V4_COMPOSITE, 𝐺, headℎ, 𝐻(𝑆V3,ℎ), 𝐻(𝑆geometry,ℎ), seenℎ, policy domain).     (15)

The verifier recomputes this root from the signed wave, verified policy approvals, resource state
and deterministic geometry execution. A forged, altered, stale or missing receipt is rejected. A
V3 certificate alone is not enough to claim valid geometry finality; V3 has no native geometry
interpreter, so an ordinary V3-only client has not performed this validation.


                                       4
Extracted PDF page 5 / 10
T6 — Atomic same-ledger geometry transitions (proved under interpreter correctness)

Let the validators use identical deterministic policy/code versions and initial state.  Define the
transition


                             if owner/witness signatures, versions, occupancy, gaps and dependency census all pass,𝛿(𝑆ℎ, 𝑝) = {𝑆ℎ+1       ⊥     otherwise.
                                                                                             (16)

The bridge computes the next V3 resource state and next geometry state without mutating the
current ledger, verifies both, then appends the complete certificate/receipt. By induction on h,
the initial unique-occupancy condition and every checked gap/policy invariant remain true in each
accepted state. Rejection leaves the prior committed state unchanged. This is a state-machine
safety proof, not proof of distributed transaction atomicity across separate shards or contractual
legal effect. The tests execute 24 consecutive signed state transitions with verifiable state roots.


T7 — Valid finality is stronger than a raw certificate (definitional and executed)

Finalℎ= 𝑄𝐶𝑤(ℎ) ∧𝑄𝐶𝑒(ℎ) ∧OwnerAuth(ℎ) ∧PolicyValid(ℎ) ∧ParentValid(ℎ) ∧VersionValid(ℎ).
                                                                                             (17)

Hence Final ⇒OwnerAuth, Final ⇒QC_w∧QC_e. The converse implications are false: an owner sig-
nature is not a quorum, and six signed validator votes on an invalid geometry receipt are not a valid
composite transition. This corrects the earlier overstatement that none of five distinct relationships
implies any other. Connection, mechanical influence, communication, authorization and fi-
nality are different predicates, with explicit dependency implications when valid finality
is defined as a conjunction.


T8 — Certified prefix agreement (conditional proof)

Assume every correct verifier starts with the same genesis, verifies every parent and application
transition, and at least one axis meets T2 at every occupied height of the fixed epoch.  If two
accepted histories differ, select the first height h at which their certified wave digests differ. Both
would then have two valid QCs at that height for the same parent, contradicting T3. Therefore
accepted histories are prefix-comparable.

       SameTrustedGenesis ∧SafeQC ∧DeterministicApply ⟹𝐻1 ⪯𝐻2 ∨𝐻2 ⪯𝐻1.    (18)

This does not prove that the system will ever produce an accepted history, that there is a single so-
cially legitimate genesis, that state will be available after pruning, or that an epoch change without
a certified transition is safe.


5. What the census does not establish: liveness and Byzantine consensus

T9 — Both-axis availability (proved counting fact, not progress)

If b_a validators on axis a refuse to sign, there can be enough nonfaulty responsive votes to reach
a quorum only if

                    𝑛𝑎−𝑏𝑎≥𝑞𝑎  for both 𝑎∈{𝑤, 𝑒}.                            (19)

Under a valid proposal and eventually delivered responsive honest votes, this condition suffices
for the single-candidate delivery simulator to commit.  It does NOT suffice for arbitrary leader
schedules, conflicting locked states, Byzantine invalid proposals, network partitions or a real asyn-
chronous protocol. The simulator uses integer delivery ticks; it does not model cryptographic TLS
channels, independently running processes or a Tendermint/HotStuff pacemaker.


                                       5
Extracted PDF page 6 / 10
T10 — All-honest indefinite stall in the current V3 rules (constructive counterexample)

Take n_w=n_e=4, q_w=q_e=3, with zero Byzantine validators. For each axis, have two honest voters
sign wave A and the other two honest voters sign authorized competing wave B at the same height.
Their durable per-height vote record forbids a second signature. Both wave hashes have at most
two votes on each axis; neither has a certificate. Timeouts or repeated census counting do not free
the previous votes. The V3 code has no view-change or lock-transfer proof.

           |𝑄𝑤(𝐴)| = |𝑄𝑤(𝐵)| = |𝑄𝑒(𝐴)| = |𝑄𝑒(𝐵)| = 2 < 3,  Progress = False.         (20)

This disproves the unconditional “census implies progress” conjecture even without faulty valida-
tors. A new live protocol must implement a proved round-change mechanism; simply adding round
to the vote domain and allowing free re-signing can destroy safety. Tendermint/CometBFT pre-
vote/precommit and lock justification, or HotStuff chained QCs and view-change rules, are appro-
priate existing bases, not components the Woven Ledger has already recreated. The FLP theorem
also rules out deterministic guaranteed termination in a fully asynchronous model with even one
process failure.


T11 — Conditional single-candidate completion (proved in restricted simulator)

Assume a correct proposer sends exactly one valid candidate, no conflicting signatures were emit-
ted at this height, the owner approvals exist, and at least q_a honest validators on both axes deliver
valid votes within bounded delay D_a. By tick max(D_w,D_e) the aggregator can assemble both QCs,
independently verify the composite transition and append the single wave. The executable simula-
tor confirms this under delays, duplicate packets and up to one silent validator on each four-member
axis. This is a restricted completion lemma, not Byzantine liveness.


T12 — Across-epoch safety fails without certified handoff (counterexample)

Two disjoint trusted-genesis roots with independent validator rosters can each certify conflicting
height-one transitions while every validator signs only one message. Clients trusting different gen-
esis roots then accept different histories. These are not two valid histories from the same
trust root; the result demonstrates why a new epoch’s membership must be selected by a tran-
sition certified under the old trusted chain, rather than by independently asserted rosters. See
tests/test_epoch_without_handoff.py. Equation (18) cannot be applied across arbitrary roots.


6. Exact committee-risk census (not a real attack-rate estimate)

Suppose N distinct independently corruptible operators exist, exactly K are corrupted, two com-
mittee slots of sizes n_w,n_e are disjoint, and the corrupted positions are uniformly random. The
exact joint distribution is multivariate hypergeometric:

                                             (𝑛𝑤𝑖)(𝑛𝑒𝑗)(𝑁−𝑛𝑤−𝑛𝑒𝐾−𝑖−𝑗)
                𝑃(𝐵𝑤= 𝑖, 𝐵𝑒= 𝑗) =                               .                        (21)
                                              (𝑁𝐾)

Therefore the probability the necessary committee corruption threshold is met on both axes is

                              𝑃both unsafe = ∑ ∑ 𝑃(𝐵𝑤= 𝑖, 𝐵𝑒= 𝑗),                        (22)
                                         𝑖≥𝛿𝑤 𝑗≥𝛿𝑒

and the probability at least one axis loses that threshold is

                                    𝑃either unsafe = 𝑃(𝐵𝑤≥𝛿𝑤∨𝐵𝑒≥𝛿𝑒).                         (23)



                                       6
Extracted PDF page 7 / 10
With N=30, K=8, n_w=n_e=10, q_w=q_e=7, δ_w=δ_e=4, exact rational arithmetic gives

                                     196
                                𝑃both unsafe =    = 0.007534694 … ,                          (24)                                    26013

                                      302
                                     𝑃either unsafe =   = 0.452773613 … ,                          (25)                                      667

and the probability that both have enough honest voters to form q-signature certificates if all Byzan-
tine voters are silent is

                                        365
                              𝑃both honest quorum =   = 0.547226387 … .                        (26)                                        667





   Figure 1: Small exact census: minimum compromised signing identities versus shared keys





      Figure 2: Necessary corruption thresholds under the fixed, uniform placement model

The first probability is not the probability that an actual Byzantine fork occurs.  It is a probabil-
ity that the membership corruption necessary for a fork is reached under the artificial sampling


                                       7
Extracted PDF page 8 / 10
model. Real operators are not uniformly corrupted, committees may share operators who control
distinct keys, adversaries may corrupt after viewing committee assignment, and no adversarial
network/process simulation has certified a deployment’s risks. The conditional safety/availability
distinction is independent of these probabilistic numbers.


7. Test programme: how the proof was attacked

The package includes three test groups:

  1. Original V3 reference regression:  the original source and tests are included without
     modification in baseline_v3/; pytest -q baseline_v3/tests executed independently. These
     tests check signatures, domain separation, prefix consistency, resource validity and known
     assumption-breaking counterexamples.
  2. New census & V4 bridge suite: pytest  -q  tests, covering set-intersection exact enu-
     meration, weighted quorums, operator aggregation, real signed conflicting QCs, crash per-
     sistence, policy owner/witness requirements, occupancy uniqueness, gap contracts, 24-wave
     hash-linked execution and simulated packet delays.
  3. Independent adversarial and executable evidence: results/ACTUAL_SIGNED_FORK_COUNTEREXAMPLES.j
     records both mutually conflicting valid quorum certificates, their signers’ signatures and ver-
      ifiable double-sign evidence; results/EXACT_QUORUM_CENSUS.json contains exact rational risk
     calculations; results/SINGLE_PROCESS_EXECUTION_TRACE.json records every signed wave’s
    composite state root and vote count.

At least three distinct antagonistic approaches attack each positive claim in docs/ADVERSARIAL_CLAIM_LEDGER.cs
(i) variation of assumptions and intersection cardinalities;  (ii) forged/conflicting authenticated
signatures; (iii) state-machine and transport schedule counterexamples. The suite’s passing result
does not certify a software implementation against all possible unmodelled attacks. Known
failures discovered during this iteration are retained in docs/ENGINEERING_DEFECT_AND_REPAIR_LOG.md
with the original failing conditions and the modifications made.


8. Efficiency, complexity, and niche uses

The current reference is intentionally inefficient: a full history of length h is replayed on every Cen-
susLedger.audit call. If each historical height contains constant bounded work, one append costs
at least Ω(h) and a full h-wave run incurs Ω(h²) cumulative replay. Cryptographic signature verifi-
cation and policy evaluation costs increase with signers and affected dependencies. The measured
24-wave single-process time in the trace is useful only to confirm execution; it is not throughput,
latency or consensus performance, and not comparable to any published BFT benchmark.

A potentially useful niche is typed cross-domain consent: independently run services could in-
sist that two constituencies sign the same exact state transition, while affected owners/witnesses
authorize only their own resources. Another is source-critical provenance: documentary and
rights-bearing records use pinned, hash-addressed receipts and explicit accountability evidence.
Those designs may be valuable even when slower than a single-committee BFT ledger. No compar-
ative advantage has been measured.

The cost of mandatory dual-axis voting is at least two independent quorum collections. Optional
annotations and projected crossings are not validator votes. The geometry is not a network topology,
and a mechanical ripple is not a protocol message or instant finality. Equation (17), not a woven
picture, defines accepted agreement.


9. Security boundary and what must be implemented next


Property                       Present result                 Unresolved gate

Certificate safety              Proven conditional quorum     Honest no-double-sign; trusted
                                  intersection                        static roster; operator registry



                                       8
Extracted PDF page 9 / 10
Property                       Present result                 Unresolved gate

Owner authorization             Verified Ed25519               Legal authority, coercion, key
                              owner/witness approvals         custody, recovery
Typed contract correctness      Deterministic V4 application    Native integration with all
                             checks                           validators and protocol/code
                                                         hash governance
Prefix finality                   Conditional same-root           State availability, verified
                                induction                       checkpoint/pruning, epoch
                                                                     transition
Fork accountability             Actual signed equivocation      Misattribution/stolen keys,
                              evidence above bound           slashing and appeal rules
Liveness                        Restricted single-candidate     Proven Byzantine locks, view
                              completion only                change, pacemaker, synchrony
                                                           assumptions
Real network                   Deterministic delayed-packet    Independent processes,
                                simulator only                  authenticated transport,
                                                                   gossip, partitions
Privacy                    None                          Encryption and access control
                                                              without destroying necessary
                                                                       auditability
Economic or computational     None                      Matched benchmark against
improvement                                                       existing consensus cores and
                                                           workloads
Continuous geometry/topology  Not claimed                   Exact no-passage semantics,
                                                              robust spatial index and
                                                                         collision closure
Cross-shard atomicity         Not claimed                       Explicit transactional
                                                             commit/abort/timeout protocol
Production security          NO-GO                       Independent code audit,
                                                                    fuzzing, hardened parsing,
                                                               replay/snapshot recovery



The closest paper-ready statement is therefore: A dual-axis typed-resource certificate system has a
precise, computable minimum-fork-key census and authenticated, deterministic state-validation se-
mantics under pinned rosters and no-equivocation assumptions. It is not, in isolation, an eventually
terminating Byzantine consensus algorithm.


10. Original sources and attribution

  • Dahlia Malkhi and Michael Reiter, Byzantine quorum systems (1997). ACM STOC, DOI
     10.1145/258533.258650. Core quorum intersection predates this design. https://doi.org/10.1145/258533.258650
  • Dahlia Malkhi, Michael K. Reiter, and Avishai Wool, The Load and Availability of Byzan-
     tine Quorum Systems (2000), SIAM Journal on Computing 29(6). The adversarial mask-
     ing/availability tradition predates this design. https://users.ece.cmu.edu/~reiter/papers/2000/JoC.pdf
  • Michael J. Fischer, Nancy A. Lynch, and Michael S. Paterson, Impossibility of Distributed
    Consensus with One Faulty Process (1985), JACM 32(2). https://groups.csail.mit.edu/tds/papers/Lynch/
  • Cynthia Dwork, Nancy Lynch, and Larry Stockmeyer, Consensus in the Presence of Partial
    Synchrony (1988), JACM. https://research.ibm.com/publications/consensus-in-the-presence-
     of-partial-synchrony
  • Maofan Yin, Dahlia Malkhi, Michael K. Reiter, Guy Golan Gueta, and  Ittai Abraham,
    HotStuff:  BFT Consensus  in the Lens  of Blockchain (2019),  arXiv:1803.05069.
     https://arxiv.org/abs/1803.05069
  • CometBFT formal consensus and signing specifications. https://github.com/cometbft/cometbft/blob/main/s
    and https://github.com/cometbft/cometbft/blob/main/spec/consensus/signing.md



                                       9
Extracted PDF page 10 / 10
  • George Danezis, Eleftherios Kokoris Kogias, Alberto Sonnino, and Alexander Spiegelman,
    Narwhal and Tusk (2022), EuroSys. https://doi.org/10.1145/3492321.3519594
  • Simon Josefsson and Ilari Liusvaara, RFC 8032: Edwards-Curve Digital Signature Algo-
    rithm (EdDSA) (2017). https://www.rfc-editor.org/rfc/rfc8032.html
  • Joshua Endsley Klein, earlier Woven Ledger Interlude IV drafts and V3 research archive (2026).
    These are the local project sources, not independent consensus literature. Both original V3
    and typed policy V01 reference implementations are included unchanged with hashes.

No technical correctness claim in this paper depends on the missing, incorrectly presumed ten-
section manuscript chapter. No claim is made that GAE, Brigade, RGT, or the Novelty Engine
produced a Byzantine proof. Nothing in R23 or frozen Chapter 15 was edited.





                                      10
PDF layout/fonts/vector drawings are NOT embedded in the flat text edition. The complete original binary PDF is in the research ZIP.
File 15 — figures/EXACT_KEY_OVERLAP_THRESHOLD.png
Original byte size: 59061 Original SHA-256: f8906eb4cbeb56f7ec79bd3e9145d7232c7c882f4e89a7eb89cce7cc9b52f18c Representation: Image metadata only
Image: 1314×648, RGBA; the exact 59061-byte binary file is retained in the ZIP and fingerprinted above.
File 16 — figures/EXACT_MODEL_RISK_CURVES.png
Original byte size: 80357 Original SHA-256: 2afee30b11f7fbf7cf20a9c18510900ad92361e9227c593ec5d3e8a8c0b71c46 Representation: Image metadata only
Image: 1314×648, RGBA; the exact 80357-byte binary file is retained in the ZIP and fingerprinted above.
File 17 — logs/BASELINE_V3_57_TESTS.txt
Original byte size: 99 Original SHA-256: 27a3532517b41555165d1114d5b264ec01240a451f7eb5a7dd29746606f6145d Representation: Exact UTF-8 text
.........................................................                [100%]
57 passed in 2.98s
File 18 — logs/EXPERIMENTS_CONSOLE.txt
Original byte size: 1025 Original SHA-256: 736ab2613bc12df8d257a37b8b9a4498ab1d28d19419223de9e7a50893c0ce25 Representation: Exact UTF-8 text
{
  "census_min_bad_disjoint_n4": 4,
  "census_min_bad_shared_two_n4": 2,
  "fork_evidence_exists": {
    "disjoint_committees": 4,
    "two_shared_signing_keys": 2
  },
  "sampling_example": {
    "N": 30,
    "K": 8,
    "nw": 10,
    "ne": 10,
    "delta_w": 4,
    "delta_e": 4,
    "both_unsafe_fraction": "196/26013",
    "both_unsafe_probability": 0.007534694191365855,
    "either_unsafe_fraction": "302/667",
    "either_unsafe_probability": 0.4527736131934033,
    "both_available_under_silent_faults_fraction": "365/667",
    "both_available_under_silent_faults_probability": 0.5472263868065967,
    "model": "uniform fixed K corrupt operators; two disjoint designated committees; exact hypergeometric, not real-world attack rate"
  },
  "signed_state_transitions": 24,
  "final_state_root": "3b9dc98e0bd09eb1f7f93364263424795ef89ac3182604ba5155f9b19db3bdb1",
  "elapsed_seconds": 17.18312497199986,
  "disposition": "CONDITIONAL STATIC-CERTIFICATE SAFETY ONLY; LIVE BYZANTINE CONSENSUS AND LIVENESS NOT PROVED"
}
File 19 — logs/FIGURE_RENDER.txt
Original byte size: 167 Original SHA-256: 6451940565e0b161d8c6cd6f7a658c775af73fe48e38ea255ee84db8f290b60f Representation: Exact UTF-8 text
{
  "files": [
    "EXACT_KEY_OVERLAP_THRESHOLD.png",
    "EXACT_MODEL_RISK_CURVES.png"
  ],
  "values_at_8": [
    0.007534694191365855,
    0.4527736131934033
  ]
}
File 20 — logs/NEW_CENSUS_BRIDGE_TESTS.txt
Original byte size: 340 Original SHA-256: 130125d2d12c4fcf8210a2ea73a74865c8aa167f8264a7f6969c7241ed31fd0e Representation: Exact UTF-8 text
........................................................................ [ 32%]
........................................................................ [ 64%]
........................................................................ [ 96%]
........                                                                 [100%]
224 passed in 4.58s
File 21 — logs/ORIGINAL_V3_BASELINE_TESTS.txt
Original byte size: 99 Original SHA-256: eab0a78a2394fa2371381ea7f95321315948a5c245341aaa97e4c06fe05c794a Representation: Exact UTF-8 text
.........................................................                [100%]
57 passed in 2.64s
File 22 — logs/PDF_STDERR.txt
Original byte size: 0 Original SHA-256: e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 Representation: Exact UTF-8 text

File 23 — logs/PDF_STDOUT.txt
Original byte size: 0 Original SHA-256: e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 Representation: Exact UTF-8 text

File 24 — logs/VERIFY_SIGNED_FORK_EVIDENCE.txt
Original byte size: 769 Original SHA-256: f9f3d0146bac6ca727beabf9f9b4deba94c477e6b1bea1d6138cb41dda65500c Representation: Exact UTF-8 text
{
  "disjoint_committees": {
    "genesis_verified": true,
    "left_QC_valid": true,
    "right_QC_valid": true,
    "different_waves_same_slot": true,
    "double_signers_per_axis": {
      "warp": [
        "w0",
        "w1"
      ],
      "weft": [
        "e0",
        "e1"
      ]
    },
    "distinct_corrupted_public_keys": 4,
    "security_assumption_violated": true
  },
  "two_shared_signing_keys": {
    "genesis_verified": true,
    "left_QC_valid": true,
    "right_QC_valid": true,
    "different_waves_same_slot": true,
    "double_signers_per_axis": {
      "warp": [
        "w0",
        "w1"
      ],
      "weft": [
        "e0",
        "e1"
      ]
    },
    "distinct_corrupted_public_keys": 2,
    "security_assumption_violated": true
  }
}
File 25 — notebook/WOVEN_CENSUS_EXECUTED.ipynb
Original byte size: 13432 Original SHA-256: 4a3e78bb45bc6e1ea21cd811c723bbc2d3a1f0603efe7934685a5893d2efb23d Representation: Exact UTF-8 text
{
 "cells": [
  {
   "cell_type": "markdown",
   "id": "174ed07b",
   "metadata": {},
   "source": [
    "# Woven Census / Byzantine Certificate Boundary — Executed Research Notebook\n",
    "\n",
    "The notebook validates finite quorum combinatorics, actual signature-backed single-slot forks **above** the admissible Byzantine bound, typed resource authorization, and the liveness counterexample. It does **not** implement a full live Byzantine consensus protocol. All cryptographic keys are predictable testing fixtures."
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 1,
   "id": "4201c920",
   "metadata": {
    "execution": {
     "iopub.execute_input": "2026-11-13T15:50:39.718831Z",
     "iopub.status.busy": "2026-11-13T15:50:39.718732Z",
     "iopub.status.idle": "2026-11-13T15:50:39.794326Z",
     "shell.execute_reply": "2026-11-13T15:50:39.793739Z"
    }
   },
   "outputs": [
    {
     "name": "stdout",
     "output_type": "stream",
     "text": [
      "Root /mnt/data/WOVEN_CENSUS_BFT_RESEARCH_2026-11-13 ; test-only keys, no network.\n"
     ]
    }
   ],
   "source": [
    "from pathlib import Path\n",
    "import sys, json, tempfile, subprocess\n",
    "root=Path.cwd()\n",
    "for path in (root/'src',root/'source_unchanged',root/'tests'):\n",
    "    if str(path) not in sys.path: sys.path.insert(0,str(path))\n",
    "from census_math import canonical_rosters, exact_risks\n",
    "from weighted_census import WeightedAxis\n",
    "from operator_census import min_compromised_operators\n",
    "from woven_census_bridge import build_demo_bridge,sign_and_certify\n",
    "import woven_policy_v01 as G\n",
    "from test_byzantine_counterexamples import forge_over_limit\n",
    "print('Root',root,'; test-only keys, no network.')"
   ]
  },
  {
   "cell_type": "markdown",
   "id": "4c166d5d",
   "metadata": {},
   "source": [
    "## 1. Exact fork-key threshold as committee rosters overlap"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 2,
   "id": "301d024e",
   "metadata": {
    "execution": {
     "iopub.execute_input": "2026-11-13T15:50:39.796217Z",
     "iopub.status.busy": "2026-11-13T15:50:39.795957Z",
     "iopub.status.idle": "2026-11-13T15:50:39.801462Z",
     "shell.execute_reply": "2026-11-13T15:50:39.800944Z"
    }
   },
   "outputs": [
    {
     "data": {
      "text/plain": [
       "[{'shared': 0, 'threshold': 4, 'enumerated': 4},\n",
       " {'shared': 1, 'threshold': 3, 'enumerated': 3},\n",
       " {'shared': 2, 'threshold': 2, 'enumerated': 2},\n",
       " {'shared': 3, 'threshold': 2, 'enumerated': 2},\n",
       " {'shared': 4, 'threshold': 2, 'enumerated': 2}]"
      ]
     },
     "execution_count": 2,
     "metadata": {},
     "output_type": "execute_result"
    }
   ],
   "source": [
    "rows=[]\n",
    "for s in range(5):\n",
    "    c=canonical_rosters(4,4,s)\n",
    "    rows.append(dict(shared=s,threshold=c.min_bad,enumerated=c.verified_min_bad()))\n",
    "assert all(v['threshold']==v['enumerated'] for v in rows)\n",
    "rows"
   ]
  },
  {
   "cell_type": "markdown",
   "id": "240abe1e",
   "metadata": {},
   "source": [
    "## 2. Exact risk fractions, not measured probabilities"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 3,
   "id": "da812ae2",
   "metadata": {
    "execution": {
     "iopub.execute_input": "2026-11-13T15:50:39.802613Z",
     "iopub.status.busy": "2026-11-13T15:50:39.802514Z",
     "iopub.status.idle": "2026-11-13T15:50:39.805278Z",
     "shell.execute_reply": "2026-11-13T15:50:39.804648Z"
    }
   },
   "outputs": [
    {
     "name": "stdout",
     "output_type": "stream",
     "text": [
      "{\n",
      "  \"N\": 30,\n",
      "  \"K\": 8,\n",
      "  \"nw\": 10,\n",
      "  \"ne\": 10,\n",
      "  \"delta_w\": 4,\n",
      "  \"delta_e\": 4,\n",
      "  \"both_unsafe_fraction\": \"196/26013\",\n",
      "  \"both_unsafe_probability\": 0.007534694191365855,\n",
      "  \"either_unsafe_fraction\": \"302/667\",\n",
      "  \"either_unsafe_probability\": 0.4527736131934033,\n",
      "  \"both_available_under_silent_faults_fraction\": \"365/667\",\n",
      "  \"both_available_under_silent_faults_probability\": 0.5472263868065967,\n",
      "  \"model\": \"uniform fixed K corrupt operators; two disjoint designated committees; exact hypergeometric, not real-world attack rate\"\n",
      "}\n"
     ]
    }
   ],
   "source": [
    "risk=exact_risks(30,8,10,10)\n",
    "print(json.dumps(risk,indent=2))\n",
    "assert risk['both_unsafe_fraction']=='196/26013' "
   ]
  },
  {
   "cell_type": "markdown",
   "id": "3c824a23",
   "metadata": {},
   "source": [
    "## 3. Weighted quorum lower bound is sometimes loose"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 4,
   "id": "5e7df094",
   "metadata": {
    "execution": {
     "iopub.execute_input": "2026-11-13T15:50:39.806333Z",
     "iopub.status.busy": "2026-11-13T15:50:39.806242Z",
     "iopub.status.idle": "2026-11-13T15:50:39.809343Z",
     "shell.execute_reply": "2026-11-13T15:50:39.808730Z"
    }
   },
   "outputs": [
    {
     "name": "stdout",
     "output_type": "stream",
     "text": [
      "generic lower bound 3 exact census 4\n"
     ]
    }
   ],
   "source": [
    "a=WeightedAxis((('big',4),('a',1),('b',1),('c',1)),5)\n",
    "print('generic lower bound',a.weight_overlap_lower_bound,'exact census',a.minimum_intersection_weight())\n",
    "assert a.weight_overlap_lower_bound==3 and a.minimum_intersection_weight()==4"
   ]
  },
  {
   "cell_type": "markdown",
   "id": "9df2ad71",
   "metadata": {},
   "source": [
    "## 4. One operator with multiple keys collapses claimed disjointness"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 5,
   "id": "853a186a",
   "metadata": {
    "execution": {
     "iopub.execute_input": "2026-11-13T15:50:39.810463Z",
     "iopub.status.busy": "2026-11-13T15:50:39.810366Z",
     "iopub.status.idle": "2026-11-13T15:50:39.813939Z",
     "shell.execute_reply": "2026-11-13T15:50:39.813538Z"
    }
   },
   "outputs": [
    {
     "name": "stdout",
     "output_type": "stream",
     "text": [
      "signing keys required 4 operators required 1\n"
     ]
    }
   ],
   "source": [
    "c=canonical_rosters(4,4,0)\n",
    "ops={k:k for k in c.warp|c.weft}\n",
    "for k in ('x0','x1','y0','y1'):ops[k]='one_operator'\n",
    "r=min_compromised_operators(c,ops)\n",
    "print('signing keys required',c.min_bad,'operators required',r['min_corrupted_operators'])\n",
    "assert c.min_bad==4 and r['min_corrupted_operators']==1"
   ]
  },
  {
   "cell_type": "markdown",
   "id": "fdc9d034",
   "metadata": {},
   "source": [
    "## 5. An authenticated and valid owner-approved geometry transition"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 6,
   "id": "22d7dd2d",
   "metadata": {
    "execution": {
     "iopub.execute_input": "2026-11-13T15:50:39.815225Z",
     "iopub.status.busy": "2026-11-13T15:50:39.815133Z",
     "iopub.status.idle": "2026-11-13T15:50:39.867583Z",
     "shell.execute_reply": "2026-11-13T15:50:39.866876Z"
    }
   },
   "outputs": [
    {
     "name": "stdout",
     "output_type": "stream",
     "text": [
      "{\n",
      "  \"height\": 1,\n",
      "  \"state_root\": \"a54f74bf4466452104d4a6d48033627dc8a73ed66099df06f0416b79165dc64e\",\n",
      "  \"red_owner\": \"alice\",\n",
      "  \"warp_votes\": 3,\n",
      "  \"weft_votes\": 3\n",
      "}\n"
     ]
    }
   ],
   "source": [
    "with tempfile.TemporaryDirectory() as directory:\n",
    "    ledger,ws,es,keys=build_demo_bridge(directory)\n",
    "    p=G.Proposal(ledger.genesis.network,'notebook-001',0,ledger.initial_geometry.hash(),\n",
    "          (G.Move('red',0,G.Coordinate(0,0),G.Coordinate(0,1)),))\n",
    "    pa=tuple(G.sign_proposal(p,n,keys[n]) for n in ('alice','dave'))\n",
    "    wave,ap,receipt=ledger.prepare(p,pa,keys)\n",
    "    proof=sign_and_certify(ledger,wave,ap,receipt,ws,es)\n",
    "    final=ledger.append(proof)\n",
    "    print(json.dumps({'height':final['height'],'state_root':final['root'],'red_owner':final['resources']['red'].owner,'warp_votes':len(proof.certificate.warp_votes),'weft_votes':len(proof.certificate.weft_votes)},indent=2))\n",
    "    assert final['height']==1"
   ]
  },
  {
   "cell_type": "markdown",
   "id": "769f110e",
   "metadata": {},
   "source": [
    "## 6. Signature-backed counterexample above the quorum fault bound"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 7,
   "id": "3506afb4",
   "metadata": {
    "execution": {
     "iopub.execute_input": "2026-11-13T15:50:39.868988Z",
     "iopub.status.busy": "2026-11-13T15:50:39.868722Z",
     "iopub.status.idle": "2026-11-13T15:50:39.896065Z",
     "shell.execute_reply": "2026-11-13T15:50:39.895465Z"
    }
   },
   "outputs": [
    {
     "name": "stdout",
     "output_type": "stream",
     "text": [
      "valid conflicting certificates: e94686714c4595af e06f840a312630d7\n",
      "equivocations by axis: {'warp': ['w0', 'w1'], 'weft': ['e0', 'e1']}\n"
     ]
    }
   ],
   "source": [
    "with tempfile.TemporaryDirectory() as directory:\n",
    "    genesis,left,right,evidence=forge_over_limit(Path(directory),shared=0)\n",
    "    print('valid conflicting certificates:',left.wave.digest()[:16],right.wave.digest()[:16])\n",
    "    print('equivocations by axis:',{ax:sorted(evidence[ax]) for ax in evidence})\n",
    "    assert len(evidence['warp'])==2 and len(evidence['weft'])==2"
   ]
  },
  {
   "cell_type": "markdown",
   "id": "e306bffe",
   "metadata": {},
   "source": [
    "## 7. Negative result: zero faulty validators can still stall progress\n",
    "\n",
    "For a four-member committee, A receives 2 honest durable votes and B receives 2; both remain below the three-vote quorum and no one may re-sign. There is no round-change protocol in V3. This is a **liveness counterexample**, not a safety break. See `tests/test_byzantine_counterexamples.py`."
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 8,
   "id": "d69b230c",
   "metadata": {
    "execution": {
     "iopub.execute_input": "2026-11-13T15:50:39.897209Z",
     "iopub.status.busy": "2026-11-13T15:50:39.897105Z",
     "iopub.status.idle": "2026-11-13T15:50:41.895594Z",
     "shell.execute_reply": "2026-11-13T15:50:41.894967Z"
    }
   },
   "outputs": [
    {
     "name": "stdout",
     "output_type": "stream",
     "text": [
      "\u001b[32m.\u001b[0m\u001b[32m.\u001b[0m\u001b[32m.\u001b[0m\u001b[32m.\u001b[0m\u001b[32m.\u001b[0m\u001b[32m.\u001b[0m\u001b[32m.\u001b[0m\u001b[32m.\u001b[0m\u001b[32m.\u001b[0m\u001b[32m.\u001b[0m\u001b[32m.\u001b[0m\u001b[32m.\u001b[0m\u001b[32m.\u001b[0m\u001b[32m.\u001b[0m\u001b[32m.\u001b[0m\u001b[32m.\u001b[0m\u001b[32m.\u001b[0m\u001b[32m.\u001b[0m\u001b[32m.\u001b[0m\u001b[32m.\u001b[0m\u001b[32m.\u001b[0m\u001b[32m.\u001b[0m\u001b[32m.\u001b[0m\u001b[32m.\u001b[0m\u001b[32m.\u001b[0m\u001b[32m.\u001b[0m\u001b[32m.\u001b[0m\u001b[32m.\u001b[0m\u001b[32m.\u001b[0m\u001b[32m.\u001b[0m\u001b[32m.\u001b[0m\u001b[32m.\u001b[0m\u001b[32m.\u001b[0m\u001b[32m.\u001b[0m\u001b[32m.\u001b[0m\u001b[32m.\u001b[0m\u001b[32m.\u001b[0m\u001b[32m.\u001b[0m\u001b[32m.\u001b[0m\u001b[32m.\u001b[0m\u001b[32m.\u001b[0m\u001b[32m.\u001b[0m\u001b[32m.\u001b[0m\u001b[32m.\u001b[0m\u001b[32m.\u001b[0m\u001b[32m.\u001b[0m\u001b[32m.\u001b[0m\u001b[32m.\u001b[0m\u001b[32m.\u001b[0m\u001b[32m.\u001b[0m\u001b[32m.\u001b[0m\u001b[32m.\u001b[0m\u001b[32m.\u001b[0m\u001b[32m.\u001b[0m\u001b[32m.\u001b[0m\u001b[32m.\u001b[0m\u001b[32m.\u001b[0m\u001b[32m.\u001b[0m\u001b[32m.\u001b[0m\u001b[32m.\u001b[0m\u001b[32m.\u001b[0m\u001b[32m.\u001b[0m\u001b[32m.\u001b[0m\u001b[32m.\u001b[0m\u001b[32m.\u001b[0m\u001b[32m.\u001b[0m\u001b[32m.\u001b[0m\u001b[32m      [100%]\u001b[0m\n",
      "\u001b[32m\u001b[32m\u001b[1m67 passed\u001b[0m\u001b[32m in 0.33s\u001b[0m\u001b[0m\n",
      "\n"
     ]
    }
   ],
   "source": [
    "cmd=[sys.executable,'-m','pytest','-q','tests/test_byzantine_counterexamples.py','tests/test_census_math.py']\n",
    "res=subprocess.run(cmd,stdout=subprocess.PIPE,stderr=subprocess.STDOUT,text=True,cwd=root)\n",
    "print(res.stdout[-1400:]);assert res.returncode==0"
   ]
  },
  {
   "cell_type": "markdown",
   "id": "567df371",
   "metadata": {},
   "source": [
    "## 8. Bounded conclusion\n",
    "\n",
    "- **Proved**: same-slot quorum intersection, exact minimum corrupt signing-key census for fixed rosters, deterministic composite application constraints, qualified prefix safety.\n",
    "- **Refuted**: automatic progress from signed census, independence from unique public keys, unconstrained weighted lower-bound tightness, unguarded epoch changes.\n",
    "- **Not implemented**: real network, Byzantine pacemaker, production custody, adaptive corruption resilience, epoch rotation, cross-shard settlement.\n",
    "\n",
    "See `docs/WOVEN_CENSUS_THEOREM_PAPER.md` for numbered equations and source attributions."
   ]
  }
 ],
 "metadata": {
  "kernelspec": {
   "display_name": "Python 3",
   "language": "python",
   "name": "python3"
  },
  "language_info": {
   "codemirror_mode": {
    "name": "ipython",
    "version": 3
   },
   "file_extension": ".py",
   "mimetype": "text/x-python",
   "name": "python",
   "nbconvert_exporter": "python",
   "pygments_lexer": "ipython3",
   "version": "3.13.5"
  }
 },
 "nbformat": 4,
 "nbformat_minor": 5
}
File 26 — qa/PDF_CONTACT.png
Original byte size: 801063 Original SHA-256: 0288f201db9c2fc9d419b1a99ea26b3d9745dc346268aeebcb90c0580a60189b Representation: Image metadata only
Image: 1560×1180, RGB; the exact 801063-byte binary file is retained in the ZIP and fingerprinted above.
File 27 — requirements.txt
Original byte size: 83 Original SHA-256: 2b84612254ccced91a1cfc52dbb1bf8b5e155929bca23c3bfdc6736de9b950a8 Representation: Exact UTF-8 text
cryptography>=41
numpy>=1.26
pytest>=8
matplotlib>=3.8
nbformat>=5.9
nbclient>=0.9
File 28 — results/ACTUAL_SIGNED_FORK_COUNTEREXAMPLES.json
Original byte size: 21504 Original SHA-256: 94c0c494b2ffe3893f5f17c146cd210d291379fc7b65f43da01bc619e98ce994 Representation: Exact UTF-8 text
{
  "disjoint_committees": {
    "status": "TWO_CONFLICTING_VALID_CREDENTIAL_CERTIFICATES_ABOVE_FAULT_BOUND",
    "genesis_hash": "05b64fc88de089bc5d79d294e3ca5f2797cef60c67808e5b0cfd37e7cb726e42",
    "overlap_key_count": 0,
    "network": "weave-research-testnet",
    "genesis_public": {
      "network": "weave-research-testnet",
      "warp_keys": {
        "w0": "309265ad1ebdde0c5534d2d2103c899568763c2bbbed4581f56521127b76b21a",
        "w1": "1dca1adea3775be4c8a4b7b3c46f2b548bd9ce3e461fa569205c0fd4671dd7fc",
        "w2": "3a4dd60c211167258d06a6e32b94437fde542b34da958a52944c429b365aa4ba",
        "w3": "6b0b53d997a5a9e2fdf7b2445e4bc2c0083c14082dd3aaabe064ef220ce979ed"
      },
      "weft_keys": {
        "e0": "537e6f8adf6c39c93de1d063d3192eb4db27170e6afc5e339355e113fa1c7c7e",
        "e1": "3adfa463d3ff7295e1ced02261d47edb8f86c2e498b365401a699b83d68b6ff5",
        "e2": "72174b8401775b2fbe2c2bd3b6052e8569cc8525018839fe9ba005cba67fbcdf",
        "e3": "0a8e77564127f15e846bcfc8a88674133fe4fe56d9494f13e18f173192aac8a2"
      },
      "owner_keys": {
        "alice": "19d29b30f8946d4800e8f18344254b1ab79192f7d18fbe0c1b07229d0494574e",
        "bob": "9dd2e2ce18ba75e5e0b0ea1bfe2efc580b10c127e9ee71232da42e8096babb1e",
        "carol": "7c78f0d3e895232afa9fd83202418f12c6f4db0a01982fa041724d4e81b62c32",
        "dave": "d1c20daf2d813f9f176d8c3aa544e231a40629ed43a16ec03d4e15e49fe3632f"
      },
      "resources": {
        "red": {
          "owner": "alice",
          "version": 0,
          "recipient_must_sign": false
        },
        "blue": {
          "owner": "bob",
          "version": 0,
          "recipient_must_sign": false
        },
        "green": {
          "owner": "carol",
          "version": 0,
          "recipient_must_sign": false
        },
        "gold": {
          "owner": "alice",
          "version": 0,
          "recipient_must_sign": false
        }
      },
      "epoch": 0
    },
    "left_certificate": {
      "wave": {
        "network": "weave-research-testnet",
        "epoch": 0,
        "height": 1,
        "parent": "05b64fc88de089bc5d79d294e3ca5f2797cef60c67808e5b0cfd37e7cb726e42",
        "intents": [
          {
            "network": "weave-research-testnet",
            "request_id": "owner-approved-A",
            "expires_at_height": 1,
            "transfers": [
              {
                "resource": "red",
                "from_owner": "alice",
                "to_owner": "bob",
                "expected_version": 0
              }
            ]
          }
        ]
      },
      "approvals": [
        {
          "intent_hash": "5a086ed5dfb7c043243a5635d25a743fedad0589f2335558ec86fe9e39d2c849",
          "owner": "alice",
          "signature": "d429073b46eaad0a661b79c0a39cc79dab7c90313bb64a4d759be080183c7634e4dbb3d54cc191151dbb6644caf6fee2cc856703ae28225cb6e18d50021c210e"
        }
      ],
      "warp_votes": [
        {
          "axis": "warp",
          "signer": "w0",
          "wave_hash": "e94686714c4595afb798c4874b6a220f72ad703839b4f4a533a0a9389d322d7f",
          "signature": "1443d959d4e574201a31b058c4b296f3ec0c3ac347fda4df219bfa35ccb3a7dbf0a380eb3cdaec3435446f4622a66f414d96a836301891fc04fabc58573ab30b"
        },
        {
          "axis": "warp",
          "signer": "w1",
          "wave_hash": "e94686714c4595afb798c4874b6a220f72ad703839b4f4a533a0a9389d322d7f",
          "signature": "7f7e5d54a5525e5b5cc8f6a75a0cc2a651674decd3250018f8f6f505a3698ab9499ea5f445f21795c418dc65c3a087a119b4737bc4e9d9b2c1619e5b60137e02"
        },
        {
          "axis": "warp",
          "signer": "w2",
          "wave_hash": "e94686714c4595afb798c4874b6a220f72ad703839b4f4a533a0a9389d322d7f",
          "signature": "ee6b217afcf901d36a811273c9d329c607e7fcb432299287b4f9fc2f6a55237e6a84d35e4f785ce8ecd4cb6766ee57ba92ba3dd9013c25ded3eac33e166af909"
        }
      ],
      "weft_votes": [
        {
          "axis": "weft",
          "signer": "e0",
          "wave_hash": "e94686714c4595afb798c4874b6a220f72ad703839b4f4a533a0a9389d322d7f",
          "signature": "f1ef88d64e5c6bb036573ebb3d650fd3bd3f42e61b50b4b58ac2b817d52589682e2b6945335a03b9bd2c89b777d2ac5c5edd43846aca202089e734dee8467907"
        },
        {
          "axis": "weft",
          "signer": "e1",
          "wave_hash": "e94686714c4595afb798c4874b6a220f72ad703839b4f4a533a0a9389d322d7f",
          "signature": "bebd9488e2dac801e69a5670cc7b18a8aa2b1951454bc37a727ef293b06b198fea1974d31f52361e8cf9df8769df65f4cb8047fd9601753b1cda2acdb7ceb909"
        },
        {
          "axis": "weft",
          "signer": "e2",
          "wave_hash": "e94686714c4595afb798c4874b6a220f72ad703839b4f4a533a0a9389d322d7f",
          "signature": "502d0aa394393256f787ebd397b9e00250b5a72407668208a5bdc8705795f6d6877d34616ac9e4387b242639248faf58392c74f402c5b24a83afc04b6161af05"
        }
      ]
    },
    "right_certificate": {
      "wave": {
        "network": "weave-research-testnet",
        "epoch": 0,
        "height": 1,
        "parent": "05b64fc88de089bc5d79d294e3ca5f2797cef60c67808e5b0cfd37e7cb726e42",
        "intents": [
          {
            "network": "weave-research-testnet",
            "request_id": "owner-approved-B",
            "expires_at_height": 1,
            "transfers": [
              {
                "resource": "red",
                "from_owner": "alice",
                "to_owner": "carol",
                "expected_version": 0
              }
            ]
          }
        ]
      },
      "approvals": [
        {
          "intent_hash": "ffc812b2f332d2dbfd4308f4a9482fcc5b6ee0ac028d709e18c01649f0a88b5a",
          "owner": "alice",
          "signature": "14e65f988c865671eae127d6f079cf6e913a51d871539071a8fb3c2bad705f8a388a6339f6ade1ed1de83ce3129a5fde1e3af22cc3b4d79b9aaf67819a49850e"
        }
      ],
      "warp_votes": [
        {
          "axis": "warp",
          "signer": "w0",
          "wave_hash": "e06f840a312630d72a6c1aaeca82011425a8800cb1824c1844848679cfdf8053",
          "signature": "f996339f52d412ff4c20918eb3ee53975f2d256224957cdbc254fb84e8b4711ec77fbaa77b7a1f7776296334856a31fe955b393956105f0a6979996ca8aff403"
        },
        {
          "axis": "warp",
          "signer": "w1",
          "wave_hash": "e06f840a312630d72a6c1aaeca82011425a8800cb1824c1844848679cfdf8053",
          "signature": "b0783c3456560b1c3722d9cb490ecce06b271251c47a232f81e7e111298023782ed20f5b062ebdb25c63a81162cbaaa41878ddd8b71570784a9151e142f9b905"
        },
        {
          "axis": "warp",
          "signer": "w3",
          "wave_hash": "e06f840a312630d72a6c1aaeca82011425a8800cb1824c1844848679cfdf8053",
          "signature": "e2cfa84601b30d97c44217bba549d74b767b7e2c74f05507a19a1cb97e675bf32a9815d0f91de0c9aed83f185f946e350fdc5974455c0b9f16903c08a788dd02"
        }
      ],
      "weft_votes": [
        {
          "axis": "weft",
          "signer": "e0",
          "wave_hash": "e06f840a312630d72a6c1aaeca82011425a8800cb1824c1844848679cfdf8053",
          "signature": "ff5f08d0e896e483a1a296133703266e53af643cc298ba2966fd4d68c5355488975e27c9019ff63fbb27cb9c8202d68092b7508e0fc33eaa9fef2dde4e2aac06"
        },
        {
          "axis": "weft",
          "signer": "e1",
          "wave_hash": "e06f840a312630d72a6c1aaeca82011425a8800cb1824c1844848679cfdf8053",
          "signature": "431aa248d2a26457fd9e6018bafcbfa0d5d70d397f439d8d66abcdfc1cdf50159ffaf0cb59a7c018e47846e35fb1d8b33f1f23b951993c2752deb3ea595c6c05"
        },
        {
          "axis": "weft",
          "signer": "e3",
          "wave_hash": "e06f840a312630d72a6c1aaeca82011425a8800cb1824c1844848679cfdf8053",
          "signature": "40e7d1b58e173680495a4fa070d92e38c6bcadc01d8495ca45b4b80cf78266149a9c9fa4368c6560b123baae2afafba5a30889b5fe41294b18e29447bd32140f"
        }
      ]
    },
    "signed_double_vote_evidence": {
      "warp": {
        "w0": {
          "left": {
            "axis": "warp",
            "signer": "w0",
            "wave_hash": "e94686714c4595afb798c4874b6a220f72ad703839b4f4a533a0a9389d322d7f",
            "signature": "1443d959d4e574201a31b058c4b296f3ec0c3ac347fda4df219bfa35ccb3a7dbf0a380eb3cdaec3435446f4622a66f414d96a836301891fc04fabc58573ab30b"
          },
          "right": {
            "axis": "warp",
            "signer": "w0",
            "wave_hash": "e06f840a312630d72a6c1aaeca82011425a8800cb1824c1844848679cfdf8053",
            "signature": "f996339f52d412ff4c20918eb3ee53975f2d256224957cdbc254fb84e8b4711ec77fbaa77b7a1f7776296334856a31fe955b393956105f0a6979996ca8aff403"
          }
        },
        "w1": {
          "left": {
            "axis": "warp",
            "signer": "w1",
            "wave_hash": "e94686714c4595afb798c4874b6a220f72ad703839b4f4a533a0a9389d322d7f",
            "signature": "7f7e5d54a5525e5b5cc8f6a75a0cc2a651674decd3250018f8f6f505a3698ab9499ea5f445f21795c418dc65c3a087a119b4737bc4e9d9b2c1619e5b60137e02"
          },
          "right": {
            "axis": "warp",
            "signer": "w1",
            "wave_hash": "e06f840a312630d72a6c1aaeca82011425a8800cb1824c1844848679cfdf8053",
            "signature": "b0783c3456560b1c3722d9cb490ecce06b271251c47a232f81e7e111298023782ed20f5b062ebdb25c63a81162cbaaa41878ddd8b71570784a9151e142f9b905"
          }
        }
      },
      "weft": {
        "e0": {
          "left": {
            "axis": "weft",
            "signer": "e0",
            "wave_hash": "e94686714c4595afb798c4874b6a220f72ad703839b4f4a533a0a9389d322d7f",
            "signature": "f1ef88d64e5c6bb036573ebb3d650fd3bd3f42e61b50b4b58ac2b817d52589682e2b6945335a03b9bd2c89b777d2ac5c5edd43846aca202089e734dee8467907"
          },
          "right": {
            "axis": "weft",
            "signer": "e0",
            "wave_hash": "e06f840a312630d72a6c1aaeca82011425a8800cb1824c1844848679cfdf8053",
            "signature": "ff5f08d0e896e483a1a296133703266e53af643cc298ba2966fd4d68c5355488975e27c9019ff63fbb27cb9c8202d68092b7508e0fc33eaa9fef2dde4e2aac06"
          }
        },
        "e1": {
          "left": {
            "axis": "weft",
            "signer": "e1",
            "wave_hash": "e94686714c4595afb798c4874b6a220f72ad703839b4f4a533a0a9389d322d7f",
            "signature": "bebd9488e2dac801e69a5670cc7b18a8aa2b1951454bc37a727ef293b06b198fea1974d31f52361e8cf9df8769df65f4cb8047fd9601753b1cda2acdb7ceb909"
          },
          "right": {
            "axis": "weft",
            "signer": "e1",
            "wave_hash": "e06f840a312630d72a6c1aaeca82011425a8800cb1824c1844848679cfdf8053",
            "signature": "431aa248d2a26457fd9e6018bafcbfa0d5d70d397f439d8d66abcdfc1cdf50159ffaf0cb59a7c018e47846e35fb1d8b33f1f23b951993c2752deb3ea595c6c05"
          }
        }
      }
    },
    "physical_corrupted_key_count": 4
  },
  "two_shared_signing_keys": {
    "status": "TWO_CONFLICTING_VALID_CREDENTIAL_CERTIFICATES_ABOVE_FAULT_BOUND",
    "genesis_hash": "8336423655b753ced52f8577ac9b842dee1fcc9c93fa02beb6a2942b765d0a0f",
    "overlap_key_count": 2,
    "network": "weave-research-testnet",
    "genesis_public": {
      "network": "weave-research-testnet",
      "warp_keys": {
        "w0": "309265ad1ebdde0c5534d2d2103c899568763c2bbbed4581f56521127b76b21a",
        "w1": "1dca1adea3775be4c8a4b7b3c46f2b548bd9ce3e461fa569205c0fd4671dd7fc",
        "w2": "3a4dd60c211167258d06a6e32b94437fde542b34da958a52944c429b365aa4ba",
        "w3": "6b0b53d997a5a9e2fdf7b2445e4bc2c0083c14082dd3aaabe064ef220ce979ed"
      },
      "weft_keys": {
        "e0": "309265ad1ebdde0c5534d2d2103c899568763c2bbbed4581f56521127b76b21a",
        "e1": "1dca1adea3775be4c8a4b7b3c46f2b548bd9ce3e461fa569205c0fd4671dd7fc",
        "e2": "72174b8401775b2fbe2c2bd3b6052e8569cc8525018839fe9ba005cba67fbcdf",
        "e3": "0a8e77564127f15e846bcfc8a88674133fe4fe56d9494f13e18f173192aac8a2"
      },
      "owner_keys": {
        "alice": "19d29b30f8946d4800e8f18344254b1ab79192f7d18fbe0c1b07229d0494574e",
        "bob": "9dd2e2ce18ba75e5e0b0ea1bfe2efc580b10c127e9ee71232da42e8096babb1e",
        "carol": "7c78f0d3e895232afa9fd83202418f12c6f4db0a01982fa041724d4e81b62c32",
        "dave": "d1c20daf2d813f9f176d8c3aa544e231a40629ed43a16ec03d4e15e49fe3632f"
      },
      "resources": {
        "red": {
          "owner": "alice",
          "version": 0,
          "recipient_must_sign": false
        },
        "blue": {
          "owner": "bob",
          "version": 0,
          "recipient_must_sign": false
        },
        "green": {
          "owner": "carol",
          "version": 0,
          "recipient_must_sign": false
        },
        "gold": {
          "owner": "alice",
          "version": 0,
          "recipient_must_sign": false
        }
      },
      "epoch": 0
    },
    "left_certificate": {
      "wave": {
        "network": "weave-research-testnet",
        "epoch": 0,
        "height": 1,
        "parent": "8336423655b753ced52f8577ac9b842dee1fcc9c93fa02beb6a2942b765d0a0f",
        "intents": [
          {
            "network": "weave-research-testnet",
            "request_id": "owner-approved-A",
            "expires_at_height": 1,
            "transfers": [
              {
                "resource": "red",
                "from_owner": "alice",
                "to_owner": "bob",
                "expected_version": 0
              }
            ]
          }
        ]
      },
      "approvals": [
        {
          "intent_hash": "5a086ed5dfb7c043243a5635d25a743fedad0589f2335558ec86fe9e39d2c849",
          "owner": "alice",
          "signature": "d429073b46eaad0a661b79c0a39cc79dab7c90313bb64a4d759be080183c7634e4dbb3d54cc191151dbb6644caf6fee2cc856703ae28225cb6e18d50021c210e"
        }
      ],
      "warp_votes": [
        {
          "axis": "warp",
          "signer": "w0",
          "wave_hash": "f2470471622f6efaf5ce933e1d5e8b52e3d736b0cd6848f851a23c1f3f7ec832",
          "signature": "551524b0c1a834a59ec0b84928d7dc796442e4bd2855200a178584909ca99f2a15c3bb5b9dfb9be26ca177401957f85e1bc6eda3d59220fb71d9c4356dea2006"
        },
        {
          "axis": "warp",
          "signer": "w1",
          "wave_hash": "f2470471622f6efaf5ce933e1d5e8b52e3d736b0cd6848f851a23c1f3f7ec832",
          "signature": "39fa1d48ae7f6645145ec9c8f96feabe71283b87553ebaf280086637d4f9b9bcc32630836485736c099112122796530124825b6cc4fab8690a1364a43f7c9804"
        },
        {
          "axis": "warp",
          "signer": "w2",
          "wave_hash": "f2470471622f6efaf5ce933e1d5e8b52e3d736b0cd6848f851a23c1f3f7ec832",
          "signature": "c7a35d53cae416491ebb8fafd3288b2f35b2bbf46c9b2eb4e8332b373d6d129d4855d4c8fa3bf6d3d94de25bd9b222d82cd51c58d8c0f00e5b6b3a80931ea707"
        }
      ],
      "weft_votes": [
        {
          "axis": "weft",
          "signer": "e0",
          "wave_hash": "f2470471622f6efaf5ce933e1d5e8b52e3d736b0cd6848f851a23c1f3f7ec832",
          "signature": "8c4b88a1893a77b92a6a2ea7351d302097b03c820e83889fb328f445af4a1fa16859810fc9cb12fbf7e4968c7d7decd3c5c3ca0bbe2907d0a1e01b78e932b408"
        },
        {
          "axis": "weft",
          "signer": "e1",
          "wave_hash": "f2470471622f6efaf5ce933e1d5e8b52e3d736b0cd6848f851a23c1f3f7ec832",
          "signature": "473d38fb9c34cbbcc5291d736ba73e36da1fac4866da74af3d5bd95ae2a3402d6e70356dd12b251a20f30c2b5aa51cdccc11a397c2cefbfe2ae7e01b78925706"
        },
        {
          "axis": "weft",
          "signer": "e2",
          "wave_hash": "f2470471622f6efaf5ce933e1d5e8b52e3d736b0cd6848f851a23c1f3f7ec832",
          "signature": "645e80164ea13dccdd14aadf5b6d3b9a93296c03ec9bf5a1113ac9ed67c74bba6fcfd372be6051602924b2810ee6c1d06f8ee6439eccd408b145386a4e01990e"
        }
      ]
    },
    "right_certificate": {
      "wave": {
        "network": "weave-research-testnet",
        "epoch": 0,
        "height": 1,
        "parent": "8336423655b753ced52f8577ac9b842dee1fcc9c93fa02beb6a2942b765d0a0f",
        "intents": [
          {
            "network": "weave-research-testnet",
            "request_id": "owner-approved-B",
            "expires_at_height": 1,
            "transfers": [
              {
                "resource": "red",
                "from_owner": "alice",
                "to_owner": "carol",
                "expected_version": 0
              }
            ]
          }
        ]
      },
      "approvals": [
        {
          "intent_hash": "ffc812b2f332d2dbfd4308f4a9482fcc5b6ee0ac028d709e18c01649f0a88b5a",
          "owner": "alice",
          "signature": "14e65f988c865671eae127d6f079cf6e913a51d871539071a8fb3c2bad705f8a388a6339f6ade1ed1de83ce3129a5fde1e3af22cc3b4d79b9aaf67819a49850e"
        }
      ],
      "warp_votes": [
        {
          "axis": "warp",
          "signer": "w0",
          "wave_hash": "b641d069f59a6c6821af64c026d84e1a1908d1bba9a815eb9a9b48dd8a2419cc",
          "signature": "cab0e0917f3cfd0f05ca2bd51ba7466d429ade1da7779ebc36f6ba703c40bc884da945c0767f89e42f2f886c69ee6f1d565aa6a3571045b65ccccaae498d7201"
        },
        {
          "axis": "warp",
          "signer": "w1",
          "wave_hash": "b641d069f59a6c6821af64c026d84e1a1908d1bba9a815eb9a9b48dd8a2419cc",
          "signature": "5d82bbd8be381dc30e4c9db31463c82b5c9c7d9a7a93d05f69bfa7a6a6053e5b956e75470e80062a5de47b5e19ae754f13fbf0c2c4e90e26f1f6bbb2b8f91b05"
        },
        {
          "axis": "warp",
          "signer": "w3",
          "wave_hash": "b641d069f59a6c6821af64c026d84e1a1908d1bba9a815eb9a9b48dd8a2419cc",
          "signature": "dd5c7891189abf2b493ab706b7eb4dfbdaad88492ac4105f09ae72f39a4db6e10e4d2e393d0ff03fbd1184c2ba7db29dcb586fa9e3dd17d140feb6ea311d8d00"
        }
      ],
      "weft_votes": [
        {
          "axis": "weft",
          "signer": "e0",
          "wave_hash": "b641d069f59a6c6821af64c026d84e1a1908d1bba9a815eb9a9b48dd8a2419cc",
          "signature": "3c7dc28a5f20af4b698b6bc50089097e3e73a915f7fd9c4f6c3a31d6c83a31798601d038baf23512315db8b4991e3a47b8b71b6b1f7fd14afada80295703b80c"
        },
        {
          "axis": "weft",
          "signer": "e1",
          "wave_hash": "b641d069f59a6c6821af64c026d84e1a1908d1bba9a815eb9a9b48dd8a2419cc",
          "signature": "e70d185bbd86319920e2286223a7027259a5212dd0dcb4829ef4722a219d6a6916934515c59bdf9a4f3fc3ef40b900e48d3acf6aeb68cfc982c7ea0a2dda880a"
        },
        {
          "axis": "weft",
          "signer": "e3",
          "wave_hash": "b641d069f59a6c6821af64c026d84e1a1908d1bba9a815eb9a9b48dd8a2419cc",
          "signature": "f9b7b2c5a4c3cd65a2b86ffa52213cc38f2c9af5083dc8cbab9759d233708ed1700372dc2a97c6f3f8a0fccbab1914e0088cad5ae2e4ced184a26be52539e80f"
        }
      ]
    },
    "signed_double_vote_evidence": {
      "warp": {
        "w0": {
          "left": {
            "axis": "warp",
            "signer": "w0",
            "wave_hash": "f2470471622f6efaf5ce933e1d5e8b52e3d736b0cd6848f851a23c1f3f7ec832",
            "signature": "551524b0c1a834a59ec0b84928d7dc796442e4bd2855200a178584909ca99f2a15c3bb5b9dfb9be26ca177401957f85e1bc6eda3d59220fb71d9c4356dea2006"
          },
          "right": {
            "axis": "warp",
            "signer": "w0",
            "wave_hash": "b641d069f59a6c6821af64c026d84e1a1908d1bba9a815eb9a9b48dd8a2419cc",
            "signature": "cab0e0917f3cfd0f05ca2bd51ba7466d429ade1da7779ebc36f6ba703c40bc884da945c0767f89e42f2f886c69ee6f1d565aa6a3571045b65ccccaae498d7201"
          }
        },
        "w1": {
          "left": {
            "axis": "warp",
            "signer": "w1",
            "wave_hash": "f2470471622f6efaf5ce933e1d5e8b52e3d736b0cd6848f851a23c1f3f7ec832",
            "signature": "39fa1d48ae7f6645145ec9c8f96feabe71283b87553ebaf280086637d4f9b9bcc32630836485736c099112122796530124825b6cc4fab8690a1364a43f7c9804"
          },
          "right": {
            "axis": "warp",
            "signer": "w1",
            "wave_hash": "b641d069f59a6c6821af64c026d84e1a1908d1bba9a815eb9a9b48dd8a2419cc",
            "signature": "5d82bbd8be381dc30e4c9db31463c82b5c9c7d9a7a93d05f69bfa7a6a6053e5b956e75470e80062a5de47b5e19ae754f13fbf0c2c4e90e26f1f6bbb2b8f91b05"
          }
        }
      },
      "weft": {
        "e0": {
          "left": {
            "axis": "weft",
            "signer": "e0",
            "wave_hash": "f2470471622f6efaf5ce933e1d5e8b52e3d736b0cd6848f851a23c1f3f7ec832",
            "signature": "8c4b88a1893a77b92a6a2ea7351d302097b03c820e83889fb328f445af4a1fa16859810fc9cb12fbf7e4968c7d7decd3c5c3ca0bbe2907d0a1e01b78e932b408"
          },
          "right": {
            "axis": "weft",
            "signer": "e0",
            "wave_hash": "b641d069f59a6c6821af64c026d84e1a1908d1bba9a815eb9a9b48dd8a2419cc",
            "signature": "3c7dc28a5f20af4b698b6bc50089097e3e73a915f7fd9c4f6c3a31d6c83a31798601d038baf23512315db8b4991e3a47b8b71b6b1f7fd14afada80295703b80c"
          }
        },
        "e1": {
          "left": {
            "axis": "weft",
            "signer": "e1",
            "wave_hash": "f2470471622f6efaf5ce933e1d5e8b52e3d736b0cd6848f851a23c1f3f7ec832",
            "signature": "473d38fb9c34cbbcc5291d736ba73e36da1fac4866da74af3d5bd95ae2a3402d6e70356dd12b251a20f30c2b5aa51cdccc11a397c2cefbfe2ae7e01b78925706"
          },
          "right": {
            "axis": "weft",
            "signer": "e1",
            "wave_hash": "b641d069f59a6c6821af64c026d84e1a1908d1bba9a815eb9a9b48dd8a2419cc",
            "signature": "e70d185bbd86319920e2286223a7027259a5212dd0dcb4829ef4722a219d6a6916934515c59bdf9a4f3fc3ef40b900e48d3acf6aeb68cfc982c7ea0a2dda880a"
          }
        }
      }
    },
    "physical_corrupted_key_count": 2
  }
}
File 29 — results/ADVERSARIAL_SUMMARY.json
Original byte size: 923 Original SHA-256: 4802a9559df35160c0cce5566b7c72179029592b46bc7f8f67161bc0087a44d8 Representation: Exact UTF-8 text
{
  "claim_groups": 12,
  "total_attacks": 61,
  "min_per_group": 4,
  "by_disposition": {
    "SURVIVES": 9,
    "FAILS_OUTSIDE_ASSUMPTIONS": 1,
    "REJECTS": 23,
    "COUNTEREXAMPLE_OVER_THRESHOLD": 2,
    "COUNTEREXAMPLE_OPERATOR_COST": 2,
    "SURVIVES_CONDITIONAL": 3,
    "COUNTEREXAMPLE_CORRELATION": 1,
    "SURVIVES_AUTHORIZED": 2,
    "SURVIVES_ALL_CASES": 1,
    "SURVIVES_BOUNDED": 1,
    "COUNTEREXAMPLE_STORAGE_ROLLBACK": 1,
    "SURVIVES_DURABLE_STORE": 1,
    "COUNTEREXAMPLE_AVAILABILITY": 1,
    "COUNTEREXAMPLE_LIVENESS": 2,
    "COUNTEREXAMPLE_TIGHTNESS": 1,
    "SURVIVES_WEIGHTED_EXACT": 2,
    "COUNTEREXAMPLE_NAIVE_COUNT": 1,
    "COUNTEREXAMPLE_NO_INTERSECTION": 1,
    "COUNTEREXAMPLE_NO_HANDOFF": 1,
    "BLOCKED_IN_BRIDGE_ONLY": 1,
    "SURVIVES_SIMULATED": 1,
    "COUNTEREXAMPLE_UNIFORM_ASSUMPTION": 1,
    "COUNTEREXAMPLE_SAFETY_EQ_AVAILABILITY": 1,
    "SURVIVES_SMALL_ENUMERATION": 1
  }
}
File 30 — results/BASELINE_V3_TESTS_JUNIT.xml
Original byte size: 6560 Original SHA-256: aa167996b99d8c99d0251df8a717ffd3b22a724f6b4db4fae0ed9d1606a852ed Representation: Exact UTF-8 text
<?xml version="1.0" encoding="utf-8"?><testsuites name="pytest tests"><testsuite name="pytest" errors="0" failures="0" skipped="0" tests="57" time="2.644" timestamp="2026-11-13T15:49:47.685905+00:00" hostname="d01069d36090"><testcase classname="tests.test_adversarial_extended" name="test_destination_acceptance_optional_by_default" time="0.060" /><testcase classname="tests.test_adversarial_extended" name="test_destination_required_by_trusted_resource_policy" time="0.023" /><testcase classname="tests.test_adversarial_extended" name="test_lazy_commit_partial_then_recover" time="0.061" /><testcase classname="tests.test_adversarial_extended" name="test_no_view_change_liveness_counterexample" time="0.026" /><testcase classname="tests.test_adversarial_extended" name="test_concurrent_different_proposals_same_signer_guard" time="0.024" /><testcase classname="tests.test_adversarial_extended" name="test_wrong_parent_chain_replay" time="0.045" /><testcase classname="tests.test_adversarial_extended" name="test_duplicate_transfer_within_intent_conflict" time="0.021" /><testcase classname="tests.test_adversarial_extended" name="test_stale_epoch_refused" time="0.021" /><testcase classname="tests.test_adversarial_extended" name="test_malicious_signer_roles_do_not_expand_membership" time="0.022" /><testcase classname="tests.test_adversarial_extended" name="test_unknown_minted_resource_not_accepted" time="0.021" /><testcase classname="tests.test_adversarial_extended" name="test_nonce_type_and_height_type_rejected" time="0.056" /><testcase classname="tests.test_adversarial_extended" name="test_quorum_no_single_signer_requirement" time="0.000" /><testcase classname="tests.test_adversarial_extended" name="test_math_exact_safety_and_non_safety" time="0.002" /><testcase classname="tests.test_adversarial_extended" name="test_hypergeometric_exact_probabilities" time="0.001" /><testcase classname="tests.test_adversarial_extended" name="test_randomized_scheduler_500_cases" time="0.209" /><testcase classname="tests.test_adversarial_extended" name="test_independents_one_wave_conflicts_separate" time="0.021" /><testcase classname="tests.test_adversarial_extended" name="test_scheduler_does_not_replace_consent" time="0.021" /><testcase classname="tests.test_adversarial_extended" name="test_explicit_accountable_fork_above_fault_limit" time="0.028" /><testcase classname="tests.test_adversarial_extended" name="test_vote_log_loss_breaks_the_honest_signing_assumption" time="0.022" /><testcase classname="tests.test_adversarial_extended" name="test_group_owner_authorization_multi_owners" time="0.020" /><testcase classname="tests.test_adversarial_extended" name="test_two_epoch_proposals_fail_closed" time="0.018" /><testcase classname="tests.test_adversarial_extended" name="test_committee_key_overlap_not_same_as_operator_independence" time="0.020" /><testcase classname="tests.test_adversarial_extended" name="test_genesis_trust_root_not_reassignable" time="0.055" /><testcase classname="tests.test_math_extensions" name="test_xor_submodularity_is_false" time="0.000" /><testcase classname="tests.test_math_extensions" name="test_conditional_independence_sufficient_example" time="0.007" /><testcase classname="tests.test_math_extensions" name="test_disjoint_sampling_fixed_total_faults_is_not_independence" time="0.002" /><testcase classname="tests.test_woven_safe" name="test_honest_certificate_and_state" time="0.032" /><testcase classname="tests.test_woven_safe" name="test_second_certified_wave_chained" time="0.051" /><testcase classname="tests.test_woven_safe" name="test_two_independent_intents_one_wave_atomic" time="0.029" /><testcase classname="tests.test_woven_safe" name="test_one_bad_move_aborts_entire_wave" time="0.019" /><testcase classname="tests.test_woven_safe" name="test_missing_owner_approval_fails" time="0.021" /><testcase classname="tests.test_woven_safe" name="test_wrong_owner_signature_fails" time="0.021" /><testcase classname="tests.test_woven_safe" name="test_owner_replay_identity_binding" time="0.023" /><testcase classname="tests.test_woven_safe" name="test_resource_tamper_invalidates_owner_approval" time="0.075" /><testcase classname="tests.test_woven_safe" name="test_unknown_validator_id_rejected" time="0.030" /><testcase classname="tests.test_woven_safe" name="test_forged_vote_rejected" time="0.028" /><testcase classname="tests.test_woven_safe" name="test_duplicate_vote_rejected" time="0.029" /><testcase classname="tests.test_woven_safe" name="test_axis_signature_not_replayable" time="0.025" /><testcase classname="tests.test_woven_safe" name="test_certificate_requires_both_axes" time="0.027" /><testcase classname="tests.test_woven_safe" name="test_immutable_snapshot_objects" time="0.027" /><testcase classname="tests.test_woven_safe" name="test_same_request_id_replay_rejected" time="0.068" /><testcase classname="tests.test_woven_safe" name="test_stale_resource_version_rejected" time="0.030" /><testcase classname="tests.test_woven_safe" name="test_bad_parent_rejected" time="0.021" /><testcase classname="tests.test_woven_safe" name="test_wrong_network_rejected" time="0.022" /><testcase classname="tests.test_woven_safe" name="test_wrong_epoch_rejected" time="0.021" /><testcase classname="tests.test_woven_safe" name="test_expired_intent_rejected" time="0.021" /><testcase classname="tests.test_woven_safe" name="test_validator_vote_durable_double_vote_refused" time="0.025" /><testcase classname="tests.test_woven_safe" name="test_unavailable_quorum_cannot_commit_even_if_axis_warp_ready" time="0.033" /><testcase classname="tests.test_woven_safe" name="test_nonparticipant_owner_need_not_sign" time="0.033" /><testcase classname="tests.test_woven_safe" name="test_duplicate_public_key_membership_rejected" time="0.027" /><testcase classname="tests.test_woven_safe" name="test_commitment_cannot_be_reparented" time="0.076" /><testcase classname="tests.test_woven_safe" name="test_quorum_safety_exhaustive" time="0.884" /><testcase classname="tests.test_woven_safe" name="test_quorum_n4_fault_threshold_sharp" time="0.000" /><testcase classname="tests.test_woven_safe" name="test_no_unanimity_required" time="0.028" /><testcase classname="tests.test_woven_safe" name="test_no_cross_committee_independence_assumed" time="0.001" /><testcase classname="tests.test_woven_safe" name="test_revocation_by_mutating_owner_list_not_possible" time="0.022" /><testcase classname="tests.test_woven_safe" name="test_malicious_dual_certificate_at_f_plus_1_is_possible" time="0.027" /></testsuite></testsuites>
File 31 — results/EXACT_QUORUM_CENSUS.json
Original byte size: 2663 Original SHA-256: 52ef823bfb279fe5e66a0ab6be93db934cd3a29e7bca99f4b94a955a61fa54dc Representation: Exact UTF-8 text
{
  "uniform_overlap": [
    {
      "overlap": 0,
      "warp_quorum": 3,
      "weft_quorum": 3,
      "theoretical_min_bad": 4,
      "independent_exhaustive_result": 4
    },
    {
      "overlap": 1,
      "warp_quorum": 3,
      "weft_quorum": 3,
      "theoretical_min_bad": 3,
      "independent_exhaustive_result": 3
    },
    {
      "overlap": 2,
      "warp_quorum": 3,
      "weft_quorum": 3,
      "theoretical_min_bad": 2,
      "independent_exhaustive_result": 2
    },
    {
      "overlap": 3,
      "warp_quorum": 3,
      "weft_quorum": 3,
      "theoretical_min_bad": 2,
      "independent_exhaustive_result": 2
    },
    {
      "overlap": 4,
      "warp_quorum": 3,
      "weft_quorum": 3,
      "theoretical_min_bad": 2,
      "independent_exhaustive_result": 2
    }
  ],
  "risk_30_8_10_10": {
    "N": 30,
    "K": 8,
    "nw": 10,
    "ne": 10,
    "delta_w": 4,
    "delta_e": 4,
    "both_unsafe_fraction": "196/26013",
    "both_unsafe_probability": 0.007534694191365855,
    "either_unsafe_fraction": "302/667",
    "either_unsafe_probability": 0.4527736131934033,
    "both_available_under_silent_faults_fraction": "365/667",
    "both_available_under_silent_faults_probability": 0.5472263868065967,
    "model": "uniform fixed K corrupt operators; two disjoint designated committees; exact hypergeometric, not real-world attack rate"
  },
  "uniform_corruption_census": [
    {
      "bad_identities": 0,
      "total_assignments": 1,
      "fork_feasible_membership_assignments": 0,
      "stall_feasible_assignments": 0
    },
    {
      "bad_identities": 1,
      "total_assignments": 6,
      "fork_feasible_membership_assignments": 0,
      "stall_feasible_assignments": 0
    },
    {
      "bad_identities": 2,
      "total_assignments": 15,
      "fork_feasible_membership_assignments": 1,
      "stall_feasible_assignments": 11
    },
    {
      "bad_identities": 3,
      "total_assignments": 20,
      "fork_feasible_membership_assignments": 12,
      "stall_feasible_assignments": 20
    },
    {
      "bad_identities": 4,
      "total_assignments": 15,
      "fork_feasible_membership_assignments": 15,
      "stall_feasible_assignments": 15
    },
    {
      "bad_identities": 5,
      "total_assignments": 6,
      "fork_feasible_membership_assignments": 6,
      "stall_feasible_assignments": 6
    },
    {
      "bad_identities": 6,
      "total_assignments": 1,
      "fork_feasible_membership_assignments": 1,
      "stall_feasible_assignments": 1
    }
  ],
  "weighted_counterexample": {
    "generic_overlap_lower_bound": 3,
    "actual_exhaustive_minimum": 4,
    "minimum_compromised_keys": 1
  }
}
File 32 — results/EXECUTION_SUMMARY.json
Original byte size: 1024 Original SHA-256: 5040f455d5b0780bace2d7741722cad143a4e2a501d639fbc797a7ebd2ef5829 Representation: Exact UTF-8 text
{
  "census_min_bad_disjoint_n4": 4,
  "census_min_bad_shared_two_n4": 2,
  "fork_evidence_exists": {
    "disjoint_committees": 4,
    "two_shared_signing_keys": 2
  },
  "sampling_example": {
    "N": 30,
    "K": 8,
    "nw": 10,
    "ne": 10,
    "delta_w": 4,
    "delta_e": 4,
    "both_unsafe_fraction": "196/26013",
    "both_unsafe_probability": 0.007534694191365855,
    "either_unsafe_fraction": "302/667",
    "either_unsafe_probability": 0.4527736131934033,
    "both_available_under_silent_faults_fraction": "365/667",
    "both_available_under_silent_faults_probability": 0.5472263868065967,
    "model": "uniform fixed K corrupt operators; two disjoint designated committees; exact hypergeometric, not real-world attack rate"
  },
  "signed_state_transitions": 24,
  "final_state_root": "3b9dc98e0bd09eb1f7f93364263424795ef89ac3182604ba5155f9b19db3bdb1",
  "elapsed_seconds": 17.18312497199986,
  "disposition": "CONDITIONAL STATIC-CERTIFICATE SAFETY ONLY; LIVE BYZANTINE CONSENSUS AND LIVENESS NOT PROVED"
}
File 33 — results/FINAL_VERIFICATION_SUMMARY.json
Original byte size: 1367 Original SHA-256: 88cc85ef05e6bb32dec78a657b1e77c602e05a4ffde68a28c467300d08a53742 Representation: Exact UTF-8 text
{
  "run_date": "2026-11-13",
  "new_suite": {
    "tests": 224,
    "errors": 0,
    "failures": 0,
    "skipped": 0
  },
  "original_V3_suite": {
    "tests": 57,
    "errors": 0,
    "failures": 0,
    "skipped": 0
  },
  "total_passed_tests": 281,
  "attack_groups": 12,
  "attacks": 61,
  "notebook": {
    "cells": 17,
    "code_cells": 8,
    "execution_errors": [],
    "status": "executed-successfully"
  },
  "experimental_signed_heights": 24,
  "actual_overlimit_fork_evidence_verified": true,
  "theorem": "static certificate safety conditional on identity/key quorum; not a live BFT consensus protocol",
  "disposition": "GO theoretical verification / NO-GO standalone Byzantine consensus deployment",
  "manuscript_status": "untouched",
  "source_checksums": {
    "uploaded_R23_sha256": "efce8412ca72f7bea6bdc134686161cd016ddc9f80b21b2ce530417362240534",
    "frozen_ch15_sha256": "b8a662009a2f0a82e944102de69aaa0baeef2ea52426c27a934a93ab6fadc054",
    "previous_V3_research_archive_sha256": "5657a669e5c8bde62a184ff028c0ad3b6527cbce5e69a0ad75d90eba78ae95e1",
    "V3_source_unchanged_sha256": "c74e1f55d99a17e4dbbf48fb79e2009572f32495423e07db32cc55ec0df82474",
    "geometry_policy_V01_unchanged_sha256": "1ba1e94dcb11270c4b81ae65e5f25c19ccfeac3983cb5b7b6c41d2b6ec7ad21d",
    "format_scope": "source copied, original source files never written"
  }
}
File 34 — results/NOTEBOOK_EXECUTION.json
Original byte size: 99 Original SHA-256: 02f55223e2586be5993b1d8951a9a00f041b17cee970037529800b6ede2fbef1 Representation: Exact UTF-8 text
{
  "cells": 17,
  "code_cells": 8,
  "execution_errors": [],
  "status": "executed-successfully"
}
File 35 — results/PROVENANCE.json
Original byte size: 578 Original SHA-256: 24bfe4d46368d5dd761601077d2aa255628feb89fe1bd96462269cf03900f38c Representation: Exact UTF-8 text
{
  "uploaded_R23_sha256": "efce8412ca72f7bea6bdc134686161cd016ddc9f80b21b2ce530417362240534",
  "frozen_ch15_sha256": "b8a662009a2f0a82e944102de69aaa0baeef2ea52426c27a934a93ab6fadc054",
  "previous_V3_research_archive_sha256": "5657a669e5c8bde62a184ff028c0ad3b6527cbce5e69a0ad75d90eba78ae95e1",
  "V3_source_unchanged_sha256": "c74e1f55d99a17e4dbbf48fb79e2009572f32495423e07db32cc55ec0df82474",
  "geometry_policy_V01_unchanged_sha256": "1ba1e94dcb11270c4b81ae65e5f25c19ccfeac3983cb5b7b6c41d2b6ec7ad21d",
  "format_scope": "source copied, original source files never written"
}
File 36 — results/SINGLE_PROCESS_EXECUTION_TRACE.json
Original byte size: 10338 Original SHA-256: b4583074f0d1d475cc94456eb940806b88bb6d18bd558bb5e61f3462d5fbdca7 Representation: Exact UTF-8 text
{
  "model": "single-process deterministic CPU-only cryptographic fixture; full history reverified every height; no networking, durable production keys, throughput, latency or scalability claims",
  "n_heights": 24,
  "elapsed_wall_seconds": 17.18312497199986,
  "illustrative_signed_wave_steps_per_second": 1.396719167154306,
  "final_height": 24,
  "final_root": "3b9dc98e0bd09eb1f7f93364263424795ef89ac3182604ba5155f9b19db3bdb1",
  "steps": [
    {
      "height": 1,
      "certify_append_wall_seconds": 0.016024579999793787,
      "wave_hash": "8c917f31d9b7336ebf58018ada4726f76c4076dba2ac02595a369c00de25d70a",
      "warp_vote_signatures": 3,
      "weft_vote_signatures": 3,
      "v3_owner_signatures": 1,
      "geometry_authorization_signatures": 2,
      "composite_root": "e93a96bdbd3887ac43158666a543ac0052be7ffbe15d9c8e97d060d098543dfa"
    },
    {
      "height": 2,
      "certify_append_wall_seconds": 0.03726199999982782,
      "wave_hash": "20a4228da03e5b608bd3095ded0a463ffb66b0fb5245b17c06c2c1530c3e04e8",
      "warp_vote_signatures": 3,
      "weft_vote_signatures": 3,
      "v3_owner_signatures": 1,
      "geometry_authorization_signatures": 2,
      "composite_root": "ad093ec595feec6b92f561ede798ff34d32806b5daf0b43912525f72dd004ac3"
    },
    {
      "height": 3,
      "certify_append_wall_seconds": 0.05975470600014887,
      "wave_hash": "4e80f0f79c50012b72787358b60d97f65f491369c0dcd13ff527436223d806d7",
      "warp_vote_signatures": 3,
      "weft_vote_signatures": 3,
      "v3_owner_signatures": 1,
      "geometry_authorization_signatures": 2,
      "composite_root": "36cd147a69244890659865fcc3dcb47eba86ad1a8496a6d07d46e6b05ca4561e"
    },
    {
      "height": 4,
      "certify_append_wall_seconds": 0.08687152999982573,
      "wave_hash": "a1eca1cdec8f5b8c3d880e27234f6cbcf536319c35a29db43041d048c61508a7",
      "warp_vote_signatures": 3,
      "weft_vote_signatures": 3,
      "v3_owner_signatures": 1,
      "geometry_authorization_signatures": 2,
      "composite_root": "0af7cff00aa45e16a40a1119da1bc7322356654915eaf9c237573ac10c1b0c41"
    },
    {
      "height": 5,
      "certify_append_wall_seconds": 0.10258518099999492,
      "wave_hash": "1a50f4deff1ec6621cdf08545ff2d5b48b6bb011d9c690fd928472d71d145328",
      "warp_vote_signatures": 3,
      "weft_vote_signatures": 3,
      "v3_owner_signatures": 1,
      "geometry_authorization_signatures": 2,
      "composite_root": "bd8588be349602df854d5c5900e867f33d6015c73c65439c60de5536dcb709d1"
    },
    {
      "height": 6,
      "certify_append_wall_seconds": 0.13854107699989981,
      "wave_hash": "2d18bfbc47d92e9b87682920c188b120728468ecbc6015ccf7f6079428a12c99",
      "warp_vote_signatures": 3,
      "weft_vote_signatures": 3,
      "v3_owner_signatures": 1,
      "geometry_authorization_signatures": 2,
      "composite_root": "ff09e9fd36fb865000b330cd975a7c0f7b5cd820ad0fd81deba1db57e1cbbd12"
    },
    {
      "height": 7,
      "certify_append_wall_seconds": 0.17399976900014735,
      "wave_hash": "3dc2675eebce886eb2d30811533098d3fa5e9aa54e557d844f67a743ada3ffb7",
      "warp_vote_signatures": 3,
      "weft_vote_signatures": 3,
      "v3_owner_signatures": 1,
      "geometry_authorization_signatures": 2,
      "composite_root": "c36a7ae8db3565cc648655f105cf13d0f7a60acf479f3873ad2100a7bca3506b"
    },
    {
      "height": 8,
      "certify_append_wall_seconds": 0.2282358520001253,
      "wave_hash": "1fdba79cd7922a66858fa03b7c713b6806d64edf4031db4ae775dc0a140b8e72",
      "warp_vote_signatures": 3,
      "weft_vote_signatures": 3,
      "v3_owner_signatures": 1,
      "geometry_authorization_signatures": 2,
      "composite_root": "aee5a163d66a4267d3709c01f36f00629cb01f53150ab805b904d04fbf4090ae"
    },
    {
      "height": 9,
      "certify_append_wall_seconds": 0.24137145500026236,
      "wave_hash": "1c246ba78ca5c244cfdd4fa34c52cd86162e07dd3082f67e2b6ec7348fde1099",
      "warp_vote_signatures": 3,
      "weft_vote_signatures": 3,
      "v3_owner_signatures": 1,
      "geometry_authorization_signatures": 2,
      "composite_root": "48bbc73740b1bbc89fd8c9d3b8d7f70ce265a61cf71cf0351d78c52af2629433"
    },
    {
      "height": 10,
      "certify_append_wall_seconds": 0.3121173859999544,
      "wave_hash": "89d0099b2f9c0eada6b6d3e2ddf285e626969fdaf4978aa2f4f5d9eae793a684",
      "warp_vote_signatures": 3,
      "weft_vote_signatures": 3,
      "v3_owner_signatures": 1,
      "geometry_authorization_signatures": 2,
      "composite_root": "b7916465b67058cac08b58b0f63b35013115e9197703b165fe519adac313859b"
    },
    {
      "height": 11,
      "certify_append_wall_seconds": 0.34336302900010196,
      "wave_hash": "68c8213ef4b95f3db4672b9555d4d18d9390c67d921ec8dc1cb9fd81f93aaf51",
      "warp_vote_signatures": 3,
      "weft_vote_signatures": 3,
      "v3_owner_signatures": 1,
      "geometry_authorization_signatures": 2,
      "composite_root": "dac0932e93089e7d779934d4b6ad80fa7b120757049fd57e0b3b5b399e05632b"
    },
    {
      "height": 12,
      "certify_append_wall_seconds": 0.3870642809997662,
      "wave_hash": "bbe98cea910745e686e251c1888d06c6f86e69308ac188ccd6dbbf0a26494943",
      "warp_vote_signatures": 3,
      "weft_vote_signatures": 3,
      "v3_owner_signatures": 1,
      "geometry_authorization_signatures": 2,
      "composite_root": "733574bc2c5302b4f1ee6e362f65ac570e2d97fa9054c18696e6d6036df6248c"
    },
    {
      "height": 13,
      "certify_append_wall_seconds": 0.4403651729999183,
      "wave_hash": "115e68ee59774892989383da3534bf57ff3240cb0b1ae3efa3ae84e31b7101f9",
      "warp_vote_signatures": 3,
      "weft_vote_signatures": 3,
      "v3_owner_signatures": 1,
      "geometry_authorization_signatures": 2,
      "composite_root": "8524b4acc2ec838ef142f4b07734ec40f096789fc75d85d216e664aa5b975101"
    },
    {
      "height": 14,
      "certify_append_wall_seconds": 0.5022350829999596,
      "wave_hash": "94898361b89bfdcc78bcb46d59c9bffeca1961a0f380d8e3b4eb7d88ac1ee696",
      "warp_vote_signatures": 3,
      "weft_vote_signatures": 3,
      "v3_owner_signatures": 1,
      "geometry_authorization_signatures": 2,
      "composite_root": "0bb1c93c65610fba212770da12b93182da13342d63c18ee915a3c6f4cb697e8c"
    },
    {
      "height": 15,
      "certify_append_wall_seconds": 0.6155609090001235,
      "wave_hash": "121294fb9a33cbdacaa5f1f9763d0fda7145b7c17c4a03d80791ce76b7485c87",
      "warp_vote_signatures": 3,
      "weft_vote_signatures": 3,
      "v3_owner_signatures": 1,
      "geometry_authorization_signatures": 2,
      "composite_root": "075b71bd7da06e79e3800f267a5ce2361609bae85188dc1fba6e8d6dbcb0d652"
    },
    {
      "height": 16,
      "certify_append_wall_seconds": 0.6616865619998862,
      "wave_hash": "9dd23db18776cfd8934e478c581dae0c2d253c858c58cf7ce3a549a4672e92c3",
      "warp_vote_signatures": 3,
      "weft_vote_signatures": 3,
      "v3_owner_signatures": 1,
      "geometry_authorization_signatures": 2,
      "composite_root": "57b8b900177b66bc55b985c69981e7b3f9115f8bae96761057de96b6406048eb"
    },
    {
      "height": 17,
      "certify_append_wall_seconds": 0.7242009120000148,
      "wave_hash": "13af2b6c1d71c5b12941cc1a6bcc28401f673c1efc56038d92b78f0f564899e8",
      "warp_vote_signatures": 3,
      "weft_vote_signatures": 3,
      "v3_owner_signatures": 1,
      "geometry_authorization_signatures": 2,
      "composite_root": "5554b764ea1224ca0e135d506c2cca19b97cea32e4ccaed47e889acd73d9975a"
    },
    {
      "height": 18,
      "certify_append_wall_seconds": 0.8136025210001208,
      "wave_hash": "11133ff18124c5a8803825efc059b87aade83788746fd1a90e19001d65372265",
      "warp_vote_signatures": 3,
      "weft_vote_signatures": 3,
      "v3_owner_signatures": 1,
      "geometry_authorization_signatures": 2,
      "composite_root": "2c52052112a0876802a1590616451f2a6f9cacc1bc2c36bf28c4e6cdd4cb6f42"
    },
    {
      "height": 19,
      "certify_append_wall_seconds": 0.8843322870002339,
      "wave_hash": "50494919261457ba88482302aef0d2ae68329720f57384d7dd4bf9baa5963316",
      "warp_vote_signatures": 3,
      "weft_vote_signatures": 3,
      "v3_owner_signatures": 1,
      "geometry_authorization_signatures": 2,
      "composite_root": "e2c9f2a8998aaee6aee67ae940708627217760fdcc17d856b15d8d86d1a26006"
    },
    {
      "height": 20,
      "certify_append_wall_seconds": 0.9654343550000704,
      "wave_hash": "cf422226b4e15bbadfc2259103d3ca3923f191fd4379a8a5f08ed9ce33d4ec4c",
      "warp_vote_signatures": 3,
      "weft_vote_signatures": 3,
      "v3_owner_signatures": 1,
      "geometry_authorization_signatures": 2,
      "composite_root": "ea8fae8bc85b184357730f10db59ed9592cb660edd24efcac7f6beca5ad1db13"
    },
    {
      "height": 21,
      "certify_append_wall_seconds": 1.0219546339999397,
      "wave_hash": "5e179d9af238c953e102b95509204d06010ba186878d76e6cd64f38824c1113e",
      "warp_vote_signatures": 3,
      "weft_vote_signatures": 3,
      "v3_owner_signatures": 1,
      "geometry_authorization_signatures": 2,
      "composite_root": "213aacd477006b295f1f1117961a653ec8193837f59a6c899a589bf2275625b5"
    },
    {
      "height": 22,
      "certify_append_wall_seconds": 1.133856406999712,
      "wave_hash": "2b6876e70aaf931796ee4d2a4c84eb567d35abb4eedd75f20a549d49f99b2b08",
      "warp_vote_signatures": 3,
      "weft_vote_signatures": 3,
      "v3_owner_signatures": 1,
      "geometry_authorization_signatures": 2,
      "composite_root": "3f5fc3997c7ee83968680c62648ec7191d145c1bff51f3ce3fe67a343ccb339a"
    },
    {
      "height": 23,
      "certify_append_wall_seconds": 1.1949062839998987,
      "wave_hash": "d4925175f59261921d93dc9d75c20065ab8430e76428dfb7892fe5c302c0a60c",
      "warp_vote_signatures": 3,
      "weft_vote_signatures": 3,
      "v3_owner_signatures": 1,
      "geometry_authorization_signatures": 2,
      "composite_root": "f39185531abb82a6a43c2cde8eacb7e0e508b210f359d4d18796fdc81a9b36fb"
    },
    {
      "height": 24,
      "certify_append_wall_seconds": 1.3186530550001407,
      "wave_hash": "3856b051f9727dbfba6e186d979ee6af334af02ea719ea8271e9e181c6c9a067",
      "warp_vote_signatures": 3,
      "weft_vote_signatures": 3,
      "v3_owner_signatures": 1,
      "geometry_authorization_signatures": 2,
      "composite_root": "3b9dc98e0bd09eb1f7f93364263424795ef89ac3182604ba5155f9b19db3bdb1"
    }
  ]
}
File 37 — results/V4_NEW_TESTS_JUNIT.xml
Original byte size: 26903 Original SHA-256: aea7b21cc331a320e83034e337d9b2ca28445e69b4669aebd938f75f178bd01f Representation: Exact UTF-8 text
<?xml version="1.0" encoding="utf-8"?><testsuites name="pytest tests"><testsuite name="pytest" errors="0" failures="0" skipped="0" tests="224" time="4.582" timestamp="2026-11-13T15:49:41.374776+00:00" hostname="d01069d36090"><testcase classname="tests.test_bridge" name="test_first_geometry_wave_commits" time="0.088" /><testcase classname="tests.test_bridge" name="test_multiple_heights_preserve_linked_roots" time="0.092" /><testcase classname="tests.test_bridge" name="test_tamper_after_valid_cert_changes_receipt_and_is_rejected" time="0.043" /><testcase classname="tests.test_bridge" name="test_missing_receipt_rejected" time="0.052" /><testcase classname="tests.test_bridge" name="test_swapped_policy_sidecar_rejected" time="0.036" /><testcase classname="tests.test_bridge" name="test_tamper_cert_parent_breaks_signature" time="0.047" /><testcase classname="tests.test_bridge" name="test_wrong_policy_approval_rejected_early" time="0.015" /><testcase classname="tests.test_bridge" name="test_unauthorized_owner_rejected" time="0.015" /><testcase classname="tests.test_bridge" name="test_unauthenticated_policy_sig_rejected" time="0.015" /><testcase classname="tests.test_bridge" name="test_outside_gap_rejected" time="0.014" /><testcase classname="tests.test_bridge" name="test_occupied_coordinate_rejected" time="0.033" /><testcase classname="tests.test_bridge" name="test_replay_request_blocked_by_geometry_and_v3" time="0.038" /><testcase classname="tests.test_bridge" name="test_pinned_genesis_derived_root" time="0.036" /><testcase classname="tests.test_bridge" name="test_owner_mapping_mismatch_rejected" time="0.014" /><testcase classname="tests.test_bridge" name="test_crossing_contract_change_requires_both_owners_and_old_witness" time="0.038" /><testcase classname="tests.test_bridge" name="test_crossing_change_without_endpoint_owner_fails" time="0.013" /><testcase classname="tests.test_bridge" name="test_added_gap_claim_requires_both_owners" time="0.036" /><testcase classname="tests.test_bridge" name="test_geometry_move_under_old_cross_witness_requires_witness" time="0.017" /><testcase classname="tests.test_bridge" name="test_old_replay_receipt_again_after_height1_fails" time="0.035" /><testcase classname="tests.test_bridge" name="test_duplicate_approval_rejected" time="0.044" /><testcase classname="tests.test_bridge" name="test_no_resource_touch_skipped_rejected" time="0.017" /><testcase classname="tests.test_bridge" name="test_owner_transfer_not_supported_by_bridge" time="0.016" /><testcase classname="tests.test_bridge" name="test_policy_only_claim_does_not_skip_v3_signatures" time="0.016" /><testcase classname="tests.test_bridge" name="test_owner_v3_signature_dropped_with_valid_geometry_rejected" time="0.015" /><testcase classname="tests.test_bridge" name="test_geometry_key_not_in_roster_rejected" time="0.014" /><testcase classname="tests.test_bridge" name="test_genesis_version_mismatch_fails" time="0.016" /><testcase classname="tests.test_bridge" name="test_genesis_replay_list_nonempty_rejected" time="0.015" /><testcase classname="tests.test_byzantine_counterexamples" name="test_overlimit_fork_exists_both_axes_disjoint" time="0.020" /><testcase classname="tests.test_byzantine_counterexamples" name="test_overlimit_fork_exists_shared_operators" time="0.022" /><testcase classname="tests.test_byzantine_counterexamples" name="test_only_one_bad_cannot_form_both_qcs" time="0.022" /><testcase classname="tests.test_byzantine_counterexamples" name="test_honest_split_votes_stall_without_byzantines" time="0.073" /><testcase classname="tests.test_byzantine_counterexamples" name="test_two_honest_committees_with_disjoint_roster_dont_share_validators" time="0.000" /><testcase classname="tests.test_byzantine_counterexamples" name="test_one_axis_breach_still_fork_barrier" time="0.000" /><testcase classname="tests.test_byzantine_counterexamples" name="test_double_voting_is_provable_signed_equivocation" time="0.020" /><testcase classname="tests.test_byzantine_counterexamples" name="test_foreign_genesis_does_not_accept_signatures" time="0.020" /><testcase classname="tests.test_byzantine_counterexamples" name="test_cross_axis_replay_of_vote_forbidden" time="0.004" /><testcase classname="tests.test_byzantine_counterexamples" name="test_height_replay_signature_domain" time="0.005" /><testcase classname="tests.test_byzantine_counterexamples" name="test_same_validator_db_reboot_does_not_double_sign" time="0.005" /><testcase classname="tests.test_byzantine_counterexamples" name="test_db_rollback_can_double_sign_demonstration" time="0.008" /><testcase classname="tests.test_byzantine_counterexamples" name="test_byzantine_all_genesis_is_not_a_trustworthy_census" time="0.004" /><testcase classname="tests.test_byzantine_counterexamples" name="test_invalid_qc_two_votes_fails_even_if_signed" time="0.016" /><testcase classname="tests.test_byzantine_counterexamples" name="test_proposer_pause_without_votes_can_recover_one_honest_round" time="0.024" /><testcase classname="tests.test_census_math" name="test_exact_min_attack_matches_enumeration[0-3]" time="0.001" /><testcase classname="tests.test_census_math" name="test_exact_min_attack_matches_enumeration[0-4]" time="0.000" /><testcase classname="tests.test_census_math" name="test_exact_min_attack_matches_enumeration[0-5]" time="0.001" /><testcase classname="tests.test_census_math" name="test_exact_min_attack_matches_enumeration[0-6]" time="0.001" /><testcase classname="tests.test_census_math" name="test_exact_min_attack_matches_enumeration[1-3]" time="0.001" /><testcase classname="tests.test_census_math" name="test_exact_min_attack_matches_enumeration[1-4]" time="0.001" /><testcase classname="tests.test_census_math" name="test_exact_min_attack_matches_enumeration[1-5]" time="0.001" /><testcase classname="tests.test_census_math" name="test_exact_min_attack_matches_enumeration[1-6]" time="0.001" /><testcase classname="tests.test_census_math" name="test_exact_min_attack_matches_enumeration[2-3]" time="0.001" /><testcase classname="tests.test_census_math" name="test_exact_min_attack_matches_enumeration[2-4]" time="0.000" /><testcase classname="tests.test_census_math" name="test_exact_min_attack_matches_enumeration[2-5]" time="0.001" /><testcase classname="tests.test_census_math" name="test_exact_min_attack_matches_enumeration[2-6]" time="0.001" /><testcase classname="tests.test_census_math" name="test_exact_min_attack_matches_enumeration[3-3]" time="0.000" /><testcase classname="tests.test_census_math" name="test_exact_min_attack_matches_enumeration[3-4]" time="0.000" /><testcase classname="tests.test_census_math" name="test_exact_min_attack_matches_enumeration[3-5]" time="0.000" /><testcase classname="tests.test_census_math" name="test_exact_min_attack_matches_enumeration[3-6]" time="0.001" /><testcase classname="tests.test_census_math" name="test_full_identical_committee_cost[4]" time="0.000" /><testcase classname="tests.test_census_math" name="test_full_identical_committee_cost[5]" time="0.000" /><testcase classname="tests.test_census_math" name="test_full_identical_committee_cost[6]" time="0.000" /><testcase classname="tests.test_census_math" name="test_mixed_size_min_cost[4-4-0]" time="0.000" /><testcase classname="tests.test_census_math" name="test_mixed_size_min_cost[4-4-1]" time="0.000" /><testcase classname="tests.test_census_math" name="test_mixed_size_min_cost[4-4-2]" time="0.000" /><testcase classname="tests.test_census_math" name="test_mixed_size_min_cost[4-4-3]" time="0.000" /><testcase classname="tests.test_census_math" name="test_mixed_size_min_cost[4-4-4]" time="0.000" /><testcase classname="tests.test_census_math" name="test_mixed_size_min_cost[4-5-0]" time="0.000" /><testcase classname="tests.test_census_math" name="test_mixed_size_min_cost[5-4-2]" time="0.000" /><testcase classname="tests.test_census_math" name="test_mixed_size_min_cost[5-6-4]" time="0.001" /><testcase classname="tests.test_census_math" name="test_quorum_bad_identity_threshold_tight[4]" time="0.001" /><testcase classname="tests.test_census_math" name="test_quorum_bad_identity_threshold_tight[5]" time="0.001" /><testcase classname="tests.test_census_math" name="test_quorum_bad_identity_threshold_tight[6]" time="0.004" /><testcase classname="tests.test_census_math" name="test_corruption_monotone[4-0]" time="0.001" /><testcase classname="tests.test_census_math" name="test_corruption_monotone[4-2]" time="0.000" /><testcase classname="tests.test_census_math" name="test_corruption_monotone[4-4]" time="0.000" /><testcase classname="tests.test_census_math" name="test_corruption_monotone[5-0]" time="0.001" /><testcase classname="tests.test_census_math" name="test_corruption_monotone[5-3]" time="0.016" /><testcase classname="tests.test_census_math" name="test_multivariate_distribution_exact[30-8-10-10]" time="0.001" /><testcase classname="tests.test_census_math" name="test_multivariate_distribution_exact[12-5-4-4]" time="0.001" /><testcase classname="tests.test_census_math" name="test_multivariate_distribution_exact[16-7-6-6]" time="0.000" /><testcase classname="tests.test_census_math" name="test_multivariate_distribution_exact[8-2-4-4]" time="0.000" /><testcase classname="tests.test_census_math" name="test_multivariate_distribution_exact[10-0-4-4]" time="0.000" /><testcase classname="tests.test_census_math" name="test_archived_example_exact_values" time="0.000" /><testcase classname="tests.test_census_math" name="test_both_axes_availability_different_from_safety" time="0.000" /><testcase classname="tests.test_census_math" name="test_overlap_can_reduce_fork_cost_without_changing_quorum_size" time="0.000" /><testcase classname="tests.test_census_math" name="test_improper_quorum_no_intersection" time="0.000" /><testcase classname="tests.test_census_math" name="test_roster_shape_invalid[kwargs0]" time="0.000" /><testcase classname="tests.test_census_math" name="test_roster_shape_invalid[kwargs1]" time="0.000" /><testcase classname="tests.test_census_math" name="test_roster_shape_invalid[kwargs2]" time="0.000" /><testcase classname="tests.test_census_math" name="test_invalid_population[5-7-2-2]" time="0.000" /><testcase classname="tests.test_census_math" name="test_invalid_population[5-0-3-3]" time="0.000" /><testcase classname="tests.test_census_math" name="test_invalid_population[10-True-4-4]" time="0.000" /><testcase classname="tests.test_census_math" name="test_adversarial_single_axis_only_shows_safety_remains" time="0.000" /><testcase classname="tests.test_census_math" name="test_enumeration_records_sum_to_subsets" time="0.000" /><testcase classname="tests.test_epoch_without_handoff" name="test_unrelated_genesis_rosters_can_each_certify_conflicting_slot" time="0.044" /><testcase classname="tests.test_operator_census" name="test_disjoint_signing_keys_can_share_one_operator" time="0.000" /><testcase classname="tests.test_operator_census" name="test_unique_operators_equal_keys" time="0.001" /><testcase classname="tests.test_operator_census" name="test_shared_key_identity_same_operator" time="0.000" /><testcase classname="tests.test_operator_census" name="test_partial_operator_mapping_rejected" time="0.000" /><testcase classname="tests.test_operator_census" name="test_all_signing_keys_controlled_by_one_operator" time="0.000" /><testcase classname="tests.test_operator_census" name="test_operator_map_each_axis_two_operators" time="0.000" /><testcase classname="tests.test_randomized_attacks" name="test_random_valid_move_plus_adversarial_postroot_mutation[0]" time="0.032" /><testcase classname="tests.test_randomized_attacks" name="test_random_valid_move_plus_adversarial_postroot_mutation[1]" time="0.031" /><testcase classname="tests.test_randomized_attacks" name="test_random_valid_move_plus_adversarial_postroot_mutation[2]" time="0.049" /><testcase classname="tests.test_randomized_attacks" name="test_random_valid_move_plus_adversarial_postroot_mutation[3]" time="0.033" /><testcase classname="tests.test_randomized_attacks" name="test_random_valid_move_plus_adversarial_postroot_mutation[4]" time="0.029" /><testcase classname="tests.test_randomized_attacks" name="test_random_valid_move_plus_adversarial_postroot_mutation[5]" time="0.031" /><testcase classname="tests.test_randomized_attacks" name="test_random_valid_move_plus_adversarial_postroot_mutation[6]" time="0.033" /><testcase classname="tests.test_randomized_attacks" name="test_random_valid_move_plus_adversarial_postroot_mutation[7]" time="0.056" /><testcase classname="tests.test_randomized_attacks" name="test_random_valid_move_plus_adversarial_postroot_mutation[8]" time="0.032" /><testcase classname="tests.test_randomized_attacks" name="test_random_valid_move_plus_adversarial_postroot_mutation[9]" time="0.031" /><testcase classname="tests.test_randomized_attacks" name="test_random_valid_move_plus_adversarial_postroot_mutation[10]" time="0.031" /><testcase classname="tests.test_randomized_attacks" name="test_random_valid_move_plus_adversarial_postroot_mutation[11]" time="0.030" /><testcase classname="tests.test_randomized_attacks" name="test_random_valid_move_plus_adversarial_postroot_mutation[12]" time="0.032" /><testcase classname="tests.test_randomized_attacks" name="test_random_valid_move_plus_adversarial_postroot_mutation[13]" time="0.053" /><testcase classname="tests.test_randomized_attacks" name="test_random_valid_move_plus_adversarial_postroot_mutation[14]" time="0.031" /><testcase classname="tests.test_randomized_attacks" name="test_random_valid_move_plus_adversarial_postroot_mutation[15]" time="0.031" /><testcase classname="tests.test_randomized_attacks" name="test_random_valid_move_plus_adversarial_postroot_mutation[16]" time="0.030" /><testcase classname="tests.test_randomized_attacks" name="test_random_valid_move_plus_adversarial_postroot_mutation[17]" time="0.032" /><testcase classname="tests.test_randomized_attacks" name="test_random_valid_move_plus_adversarial_postroot_mutation[18]" time="0.032" /><testcase classname="tests.test_randomized_attacks" name="test_random_valid_move_plus_adversarial_postroot_mutation[19]" time="0.054" /><testcase classname="tests.test_randomized_attacks" name="test_random_valid_move_plus_adversarial_postroot_mutation[20]" time="0.032" /><testcase classname="tests.test_randomized_attacks" name="test_random_valid_move_plus_adversarial_postroot_mutation[21]" time="0.035" /><testcase classname="tests.test_randomized_attacks" name="test_random_valid_move_plus_adversarial_postroot_mutation[22]" time="0.031" /><testcase classname="tests.test_randomized_attacks" name="test_random_valid_move_plus_adversarial_postroot_mutation[23]" time="0.032" /><testcase classname="tests.test_randomized_attacks" name="test_random_valid_move_plus_adversarial_postroot_mutation[24]" time="0.033" /><testcase classname="tests.test_randomized_attacks" name="test_random_valid_move_plus_adversarial_postroot_mutation[25]" time="0.055" /><testcase classname="tests.test_randomized_attacks" name="test_random_valid_move_plus_adversarial_postroot_mutation[26]" time="0.031" /><testcase classname="tests.test_randomized_attacks" name="test_random_valid_move_plus_adversarial_postroot_mutation[27]" time="0.031" /><testcase classname="tests.test_randomized_attacks" name="test_random_valid_move_plus_adversarial_postroot_mutation[28]" time="0.034" /><testcase classname="tests.test_randomized_attacks" name="test_random_valid_move_plus_adversarial_postroot_mutation[29]" time="0.036" /><testcase classname="tests.test_randomized_attacks" name="test_mutating_source_proposal_breaks_signed_anchor[0]" time="0.031" /><testcase classname="tests.test_randomized_attacks" name="test_mutating_source_proposal_breaks_signed_anchor[1]" time="0.031" /><testcase classname="tests.test_randomized_attacks" name="test_mutating_source_proposal_breaks_signed_anchor[2]" time="0.066" /><testcase classname="tests.test_randomized_attacks" name="test_mutating_source_proposal_breaks_signed_anchor[3]" time="0.029" /><testcase classname="tests.test_randomized_attacks" name="test_mutating_source_proposal_breaks_signed_anchor[4]" time="0.030" /><testcase classname="tests.test_randomized_attacks" name="test_mutating_source_proposal_breaks_signed_anchor[5]" time="0.029" /><testcase classname="tests.test_randomized_attacks" name="test_mutating_source_proposal_breaks_signed_anchor[6]" time="0.030" /><testcase classname="tests.test_randomized_attacks" name="test_mutating_source_proposal_breaks_signed_anchor[7]" time="0.029" /><testcase classname="tests.test_randomized_attacks" name="test_mutating_source_proposal_breaks_signed_anchor[8]" time="0.030" /><testcase classname="tests.test_randomized_attacks" name="test_mutating_source_proposal_breaks_signed_anchor[9]" time="0.033" /><testcase classname="tests.test_randomized_attacks" name="test_mutating_source_proposal_breaks_signed_anchor[10]" time="0.089" /><testcase classname="tests.test_randomized_attacks" name="test_mutating_source_proposal_breaks_signed_anchor[11]" time="0.032" /><testcase classname="tests.test_randomized_attacks" name="test_mutating_source_proposal_breaks_signed_anchor[12]" time="0.030" /><testcase classname="tests.test_randomized_attacks" name="test_mutating_source_proposal_breaks_signed_anchor[13]" time="0.032" /><testcase classname="tests.test_randomized_attacks" name="test_mutating_source_proposal_breaks_signed_anchor[14]" time="0.030" /><testcase classname="tests.test_randomized_attacks" name="test_mutating_source_proposal_breaks_signed_anchor[15]" time="0.034" /><testcase classname="tests.test_randomized_attacks" name="test_mutating_source_proposal_breaks_signed_anchor[16]" time="0.034" /><testcase classname="tests.test_randomized_attacks" name="test_mutating_source_proposal_breaks_signed_anchor[17]" time="0.031" /><testcase classname="tests.test_randomized_attacks" name="test_mutating_source_proposal_breaks_signed_anchor[18]" time="0.079" /><testcase classname="tests.test_randomized_attacks" name="test_mutating_source_proposal_breaks_signed_anchor[19]" time="0.030" /><testcase classname="tests.test_randomized_attacks" name="test_mutating_source_proposal_breaks_signed_anchor[20]" time="0.036" /><testcase classname="tests.test_randomized_attacks" name="test_mutating_source_proposal_breaks_signed_anchor[21]" time="0.027" /><testcase classname="tests.test_randomized_attacks" name="test_mutating_source_proposal_breaks_signed_anchor[22]" time="0.032" /><testcase classname="tests.test_randomized_attacks" name="test_mutating_source_proposal_breaks_signed_anchor[23]" time="0.028" /><testcase classname="tests.test_randomized_attacks" name="test_mutating_source_proposal_breaks_signed_anchor[24]" time="0.027" /><testcase classname="tests.test_randomized_attacks" name="test_mutating_source_proposal_breaks_signed_anchor[25]" time="0.026" /><testcase classname="tests.test_randomized_attacks" name="test_mutating_source_proposal_breaks_signed_anchor[26]" time="0.055" /><testcase classname="tests.test_randomized_attacks" name="test_mutating_source_proposal_breaks_signed_anchor[27]" time="0.024" /><testcase classname="tests.test_randomized_attacks" name="test_mutating_source_proposal_breaks_signed_anchor[28]" time="0.031" /><testcase classname="tests.test_randomized_attacks" name="test_mutating_source_proposal_breaks_signed_anchor[29]" time="0.033" /><testcase classname="tests.test_randomized_attacks" name="test_random_out_of_range_positions_never_mutate_state[0]" time="0.015" /><testcase classname="tests.test_randomized_attacks" name="test_random_out_of_range_positions_never_mutate_state[1]" time="0.015" /><testcase classname="tests.test_randomized_attacks" name="test_random_out_of_range_positions_never_mutate_state[2]" time="0.015" /><testcase classname="tests.test_randomized_attacks" name="test_random_out_of_range_positions_never_mutate_state[3]" time="0.016" /><testcase classname="tests.test_randomized_attacks" name="test_random_out_of_range_positions_never_mutate_state[4]" time="0.016" /><testcase classname="tests.test_randomized_attacks" name="test_random_out_of_range_positions_never_mutate_state[5]" time="0.018" /><testcase classname="tests.test_randomized_attacks" name="test_random_out_of_range_positions_never_mutate_state[6]" time="0.017" /><testcase classname="tests.test_randomized_attacks" name="test_random_out_of_range_positions_never_mutate_state[7]" time="0.017" /><testcase classname="tests.test_randomized_attacks" name="test_random_out_of_range_positions_never_mutate_state[8]" time="0.016" /><testcase classname="tests.test_randomized_attacks" name="test_random_out_of_range_positions_never_mutate_state[9]" time="0.054" /><testcase classname="tests.test_randomized_attacks" name="test_random_out_of_range_positions_never_mutate_state[10]" time="0.015" /><testcase classname="tests.test_randomized_attacks" name="test_random_out_of_range_positions_never_mutate_state[11]" time="0.015" /><testcase classname="tests.test_randomized_attacks" name="test_random_out_of_range_positions_never_mutate_state[12]" time="0.015" /><testcase classname="tests.test_randomized_attacks" name="test_random_out_of_range_positions_never_mutate_state[13]" time="0.020" /><testcase classname="tests.test_randomized_attacks" name="test_random_out_of_range_positions_never_mutate_state[14]" time="0.015" /><testcase classname="tests.test_randomized_attacks" name="test_random_out_of_range_positions_never_mutate_state[15]" time="0.015" /><testcase classname="tests.test_randomized_attacks" name="test_random_out_of_range_positions_never_mutate_state[16]" time="0.016" /><testcase classname="tests.test_randomized_attacks" name="test_random_out_of_range_positions_never_mutate_state[17]" time="0.014" /><testcase classname="tests.test_randomized_attacks" name="test_random_out_of_range_positions_never_mutate_state[18]" time="0.017" /><testcase classname="tests.test_randomized_attacks" name="test_random_out_of_range_positions_never_mutate_state[19]" time="0.014" /><testcase classname="tests.test_randomized_attacks" name="test_random_out_of_range_positions_never_mutate_state[20]" time="0.016" /><testcase classname="tests.test_randomized_attacks" name="test_random_out_of_range_positions_never_mutate_state[21]" time="0.016" /><testcase classname="tests.test_randomized_attacks" name="test_random_out_of_range_positions_never_mutate_state[22]" time="0.016" /><testcase classname="tests.test_randomized_attacks" name="test_random_out_of_range_positions_never_mutate_state[23]" time="0.016" /><testcase classname="tests.test_randomized_attacks" name="test_random_out_of_range_positions_never_mutate_state[24]" time="0.015" /><testcase classname="tests.test_randomized_attacks" name="test_random_out_of_range_positions_never_mutate_state[25]" time="0.067" /><testcase classname="tests.test_randomized_attacks" name="test_random_out_of_range_positions_never_mutate_state[26]" time="0.016" /><testcase classname="tests.test_randomized_attacks" name="test_random_out_of_range_positions_never_mutate_state[27]" time="0.016" /><testcase classname="tests.test_randomized_attacks" name="test_random_out_of_range_positions_never_mutate_state[28]" time="0.019" /><testcase classname="tests.test_randomized_attacks" name="test_random_out_of_range_positions_never_mutate_state[29]" time="0.013" /><testcase classname="tests.test_randomized_attacks" name="test_bool_expiry_rejected_even_though_v3_accepts_python_bool" time="0.016" /><testcase classname="tests.test_randomized_attacks" name="test_mutated_pinned_roster_quorum_cannot_sign_accidentally" time="0.024" /><testcase classname="tests.test_simulated_network" name="test_all_quorum_after_delays" time="0.031" /><testcase classname="tests.test_simulated_network" name="test_dup_packets_do_not_count_twice" time="0.023" /><testcase classname="tests.test_simulated_network" name="test_up_to_one_silent_validator_per_axis_still_commits" time="0.029" /><testcase classname="tests.test_simulated_network" name="test_two_silent_validators_on_warp_stall" time="0.029" /><testcase classname="tests.test_simulated_network" name="test_proposal_omission_cannot_commit" time="0.018" /><testcase classname="tests.test_simulated_network" name="test_fake_signature_packet_is_discarded" time="0.054" /><testcase classname="tests.test_simulated_network" name="test_foreign_roster_packet_is_discarded" time="0.018" /><testcase classname="tests.test_simulated_network" name="test_bad_hash_packet_is_discarded" time="0.018" /><testcase classname="tests.test_simulated_network" name="test_simulated_network_not_real_liveness" time="0.018" /><testcase classname="tests.test_simulated_network" name="test_delay_bounds[0]" time="0.026" /><testcase classname="tests.test_simulated_network" name="test_delay_bounds[1]" time="0.031" /><testcase classname="tests.test_simulated_network" name="test_delay_bounds[2]" time="0.032" /><testcase classname="tests.test_simulated_network" name="test_delay_bounds[3]" time="0.028" /><testcase classname="tests.test_simulated_network" name="test_delay_bounds[4]" time="0.027" /><testcase classname="tests.test_simulated_network" name="test_delay_bounds[5]" time="0.027" /><testcase classname="tests.test_simulated_network" name="test_delay_bounds[8]" time="0.059" /><testcase classname="tests.test_simulated_network" name="test_delay_bounds[10]" time="0.026" /><testcase classname="tests.test_simulated_network" name="test_invalid_link_delay[True]" time="0.000" /><testcase classname="tests.test_simulated_network" name="test_invalid_link_delay[-1]" time="0.000" /><testcase classname="tests.test_simulated_network" name="test_invalid_link_delay[1.5]" time="0.000" /><testcase classname="tests.test_simulated_network" name="test_invalid_link_delay[2]" time="0.000" /><testcase classname="tests.test_weighted_census" name="test_weighted_lower_bound_can_be_strict" time="0.000" /><testcase classname="tests.test_weighted_census" name="test_disjoint_weighted_4_of_4_min_cost_4" time="0.001" /><testcase classname="tests.test_weighted_census" name="test_shared_weighted_4_of_4_min_cost_2" time="0.001" /><testcase classname="tests.test_weighted_census" name="test_weighted_attack_cost_not_same_as_identity_count" time="0.001" /><testcase classname="tests.test_weighted_census" name="test_invalid_weighted_axis[vals0-1]" time="0.000" /><testcase classname="tests.test_weighted_census" name="test_invalid_weighted_axis[vals1-1]" time="0.000" /><testcase classname="tests.test_weighted_census" name="test_invalid_weighted_axis[vals2-2]" time="0.000" /><testcase classname="tests.test_weighted_census" name="test_invalid_weighted_axis[vals3-2]" time="0.000" /><testcase classname="tests.test_weighted_census" name="test_weighted_no_intersection_when_quorum_below_half" time="0.000" /><testcase classname="tests.test_weighted_census" name="test_weighted_subset_choice_changes_true_threshold" time="0.001" /></testsuite></testsuites>
File 38 — source_unchanged/woven_policy_v01.py
Original byte size: 12311 Original SHA-256: 1ba1e94dcb11270c4b81ae65e5f25c19ccfeac3983cb5b7b6c41d2b6ec7ad21d Representation: Exact UTF-8 text
"""Experimental typed crossing/spacing policy interpreter; no native BFT consensus.

All cryptographic fixtures use test-only Ed25519 keys. A geometry interpretation
remains outside the V3 state machine unless validators adopt identical rules.
"""
from __future__ import annotations
from dataclasses import dataclass, asdict, replace
from cryptography.hazmat.primitives.asymmetric.ed25519 import Ed25519PublicKey
from cryptography.exceptions import InvalidSignature
from typing import Iterable
import hashlib,json

DOMAIN = 'WOVEN_GEOMETRY_POLICY_V01'
MODES = frozenset({'UNBOUND','ANNOTATION','CROSS_WITNESS','PIN'})

class PolicyError(ValueError):pass


def canonical(x):
    return json.dumps(x,sort_keys=True,separators=(',',':'),ensure_ascii=False,allow_nan=False).encode('utf-8')


def digest(tag,obj):
    return hashlib.sha256((DOMAIN+':'+tag).encode()+b'\0'+canonical(obj)).hexdigest()


def strict_int(x):
    return type(x) is int


@dataclass(frozen=True,order=True)
class Coordinate:
    w:int
    e:int
    def __post_init__(self):
        if not strict_int(self.w) or not strict_int(self.e):raise PolicyError('coordinates must be integers, not booleans')


@dataclass(frozen=True)
class Thread:
    id:str
    axis:str
    owner:str
    coord:Coordinate
    version:int=0
    def __post_init__(self):
        if not isinstance(self.id,str) or not self.id or self.axis not in ('warp','weft') or not self.owner:raise PolicyError('invalid thread')
        if type(self.coord) is not Coordinate or not strict_int(self.version) or self.version<0:raise PolicyError('invalid coordinate/version')


@dataclass(frozen=True)
class Crossing:
    warp:str
    weft:str
    mode:str='UNBOUND'
    witness:str=''
    def __post_init__(self):
        if self.mode not in MODES or not self.warp or not self.weft:raise PolicyError('invalid crossing')
        if (self.mode=='CROSS_WITNESS') != bool(self.witness):raise PolicyError('witness must be present exactly for CROSS_WITNESS')


@dataclass(frozen=True)
class Gap:
    id:str
    a:str
    b:str
    minimum:int
    maximum:int
    def __post_init__(self):
        if not self.id or not self.a or not self.b or self.a==self.b:raise PolicyError('bad gap IDs')
        if not strict_int(self.minimum) or not strict_int(self.maximum) or not (0<=self.minimum<=self.maximum):raise PolicyError('bad gap bounds')


@dataclass(frozen=True)
class Move:
    thread_id:str
    expect_version:int
    old:Coordinate
    new:Coordinate
    def __post_init__(self):
        if not self.thread_id or not strict_int(self.expect_version) or self.expect_version<0 or type(self.old) is not Coordinate or type(self.new) is not Coordinate:raise PolicyError('bad move')


@dataclass(frozen=True)
class CrossingChange:
    warp:str
    weft:str
    expected_mode:str
    new_mode:str
    witness:str=''
    def __post_init__(self):
        if self.expected_mode not in MODES or self.new_mode not in MODES:raise PolicyError('mode')
        if (self.new_mode=='CROSS_WITNESS') != bool(self.witness):raise PolicyError('witness mode')


@dataclass(frozen=True)
class GapChange:
    id:str
    expected:Gap|None
    new:Gap|None
    def __post_init__(self):
        if self.expected is None and self.new is None:raise PolicyError('empty gap change')
        if self.expected is not None and self.expected.id!=self.id:raise PolicyError('expected gap ID mismatch')
        if self.new is not None and self.new.id!=self.id:raise PolicyError('new gap ID mismatch')


@dataclass(frozen=True)
class State:
    network:str
    height:int
    threads:tuple[Thread,...]
    crossings:tuple[Crossing,...]=()
    gaps:tuple[Gap,...]=()
    used_requests:tuple[str,...]=()
    def __post_init__(self):
        if not self.network or not strict_int(self.height) or self.height<0:raise PolicyError('network/height')
        if any(type(x) is not tuple for x in (self.threads,self.crossings,self.gaps,self.used_requests)):raise PolicyError('mutable collection')
        if len({t.id for t in self.threads})!=len(self.threads):raise PolicyError('duplicate thread ID')
        if len({t.coord for t in self.threads})!=len(self.threads):raise PolicyError('current occupancy collision')
        if len({(c.warp,c.weft) for c in self.crossings})!=len(self.crossings):raise PolicyError('duplicate crossing policy')
        if len({g.id for g in self.gaps})!=len(self.gaps):raise PolicyError('duplicate gap ID')
        if len(set(self.used_requests))!=len(self.used_requests):raise PolicyError('replay register duplicate')
        tmap={t.id:t for t in self.threads}
        for c in self.crossings:
            if c.warp not in tmap or c.weft not in tmap or tmap[c.warp].axis!='warp' or tmap[c.weft].axis!='weft':raise PolicyError('invalid crossing axis')
        for g in self.gaps:
            if g.a not in tmap or g.b not in tmap:raise PolicyError('unknown gap resource')
            if not valid_gap(g,tmap):raise PolicyError('invalid current gap distance')
    def encode(self):return asdict(self)
    def hash(self):return digest('STATE',self.encode())


def gap_dist(a:Coordinate,b:Coordinate):
    return abs(a.w-b.w)+abs(a.e-b.e)


def valid_gap(g,tmap):
    val=gap_dist(tmap[g.a].coord,tmap[g.b].coord)
    return g.minimum<=val<=g.maximum


@dataclass(frozen=True)
class Proposal:
    network:str
    request_id:str
    expected_height:int
    expected_state_hash:str
    moves:tuple[Move,...]=()
    crossing_changes:tuple[CrossingChange,...]=()
    gap_changes:tuple[GapChange,...]=()
    def __post_init__(self):
        if not self.network or not self.request_id or not strict_int(self.expected_height):raise PolicyError('proposal identifiers')
        if not isinstance(self.expected_state_hash,str) or len(self.expected_state_hash)!=64:raise PolicyError('proposal state hash')
        if any(type(x) is not tuple for x in (self.moves,self.crossing_changes,self.gap_changes)):raise PolicyError('immutable tuples only')
        if len(self.moves)+len(self.crossing_changes)+len(self.gap_changes)==0:raise PolicyError('empty proposal')
        if len({m.thread_id for m in self.moves})!=len(self.moves):raise PolicyError('duplicate move resource')
        if len({(c.warp,c.weft) for c in self.crossing_changes})!=len(self.crossing_changes):raise PolicyError('duplicate crossing change')
        if len({g.id for g in self.gap_changes})!=len(self.gap_changes):raise PolicyError('duplicate gap change')
    def hash(self):return digest('PROPOSAL',asdict(self))


@dataclass(frozen=True)
class Approval:
    signer:str
    proposal_hash:str
    signature:str


def approval_message(proposal_hash,network,signer):
    return canonical({'domain':DOMAIN,'type':'OWNER_OR_WITNESS_APPROVAL','network':network,'proposal_hash':proposal_hash,'signer':signer})


def sign_proposal(proposal:Proposal,signer:str,private):
    return Approval(signer,proposal.hash(),private.sign(approval_message(proposal.hash(),proposal.network,signer)).hex())


def _verify_approval(ap:Approval,proposal:Proposal,keys:dict):
    if ap.signer not in keys or ap.proposal_hash!=proposal.hash():raise PolicyError('unrecognized or wrong-digest signer')
    try:
        Ed25519PublicKey.from_public_bytes(bytes.fromhex(keys[ap.signer])).verify(bytes.fromhex(ap.signature),approval_message(proposal.hash(),proposal.network,ap.signer))
    except (ValueError,InvalidSignature,TypeError) as exc:raise PolicyError('invalid signature') from exc


def apply(state:State,proposal:Proposal,approvals:tuple[Approval,...],keys:dict[str,str])->State:
    if type(approvals) is not tuple:raise PolicyError('approvals tuple')
    if proposal.network!=state.network or proposal.expected_height!=state.height or proposal.expected_state_hash!=state.hash():raise PolicyError('stale/wrong state')
    if proposal.request_id in state.used_requests:raise PolicyError('request replay')
    ts={t.id:t for t in state.threads}; cs={(c.warp,c.weft):c for c in state.crossings}; gs={g.id:g for g in state.gaps}
    required=set()
    for m in proposal.moves:
        t=ts.get(m.thread_id)
        if t is None or t.version!=m.expect_version or t.coord!=m.old:raise PolicyError('stale thread version/position')
        ts[t.id]=replace(t,coord=m.new,version=t.version+1)
        required.add(t.owner)
    for c in proposal.crossing_changes:
        a,b=ts.get(c.warp),ts.get(c.weft)
        if a is None or b is None or a.axis!='warp' or b.axis!='weft':raise PolicyError('crossing participants')
        old=cs.get((c.warp,c.weft),Crossing(c.warp,c.weft,'UNBOUND'))
        if old.mode!=c.expected_mode:raise PolicyError('stale crossing policy')
        # Both parties agree to new or removed binding, not every unrelated thread.
        required.update({a.owner,b.owner})
        if old.mode=='CROSS_WITNESS':required.add(old.witness)
        if c.new_mode=='CROSS_WITNESS':required.add(c.witness)
        cs[(c.warp,c.weft)]=Crossing(c.warp,c.weft,c.new_mode,c.witness)
    for change in proposal.gap_changes:
        old=gs.get(change.id)
        if old!=change.expected:raise PolicyError('stale gap policy')
        bounds={x for g in [old,change.new] if g is not None for x in (g.a,g.b)}
        if not bounds.issubset(ts):raise PolicyError('gap resources')
        required.update(ts[x].owner for x in bounds)
        if change.new is None:gs.pop(change.id,None)
        else:gs[change.id]=change.new
    # Protected crossings require their declared witness when endpoint moves.
    touched={m.thread_id for m in proposal.moves}
    for c in cs.values():
        if c.mode=='CROSS_WITNESS' and touched.intersection((c.warp,c.weft)):
            required.add(c.witness)
    if len({t.coord for t in ts.values()})!=len(ts):raise PolicyError('coordinate occupancy collision')
    if not all(valid_gap(g,ts) for g in gs.values()):raise PolicyError('gap contract violation')
    seen={}
    for ap in approvals:
        if ap.signer in seen:raise PolicyError('duplicate signature')
        _verify_approval(ap,proposal,keys)
        seen[ap.signer]=ap
    if set(seen)!=required:raise PolicyError('missing or extraneous authorization')
    return State(state.network,state.height+1,tuple(sorted(ts.values(),key=lambda t:t.id)),tuple(sorted(cs.values(),key=lambda c:(c.warp,c.weft))),tuple(sorted(gs.values(),key=lambda g:g.id)),tuple(sorted(state.used_requests+(proposal.request_id,))))


def edge_sets(state:State):
    # Different typed graphs: a cross-witness is NOT a mechanical pin.
    mechanical={(c.warp,c.weft) for c in state.crossings if c.mode=='PIN'}
    authorization={(c.warp,c.weft) for c in state.crossings if c.mode=='CROSS_WITNESS'}
    descriptive={(c.warp,c.weft) for c in state.crossings if c.mode=='ANNOTATION'}
    return dict(mechanical=mechanical,authorization=authorization,descriptive=descriptive)


def claimed_coords(state:State):
    return {t.coord:t.id for t in state.threads}


def anchor_request_id(proposal:Proposal):
    return 'geo-v01-'+proposal.hash()


def verify_anchor_request_id(proposal:Proposal,request_id:str):
    return request_id==anchor_request_id(proposal)


def dependency_footprint(state:State,proposal:Proposal):
    """Conservative potential read/write set; a scheduling aid, not a consensus proof."""
    touched={m.thread_id for m in proposal.moves}
    changed_cross={(c.warp,c.weft) for c in proposal.crossing_changes}
    changed_gaps={c.id for c in proposal.gap_changes}
    fp={('thread',t) for t in touched}
    fp.update(('crossing',w+'|'+e) for w,e in changed_cross)
    fp.update(('gap',g) for g in changed_gaps)
    for gap in state.gaps:
        if touched.intersection((gap.a,gap.b)):
            fp.add(('gap',gap.id))
    for cross in state.crossings:
        if touched.intersection((cross.warp,cross.weft)) and cross.mode!='UNBOUND':
            fp.add(('crossing',cross.warp+'|'+cross.weft))
    for crossing in proposal.crossing_changes:
        fp.update(('thread',x) for x in (crossing.warp,crossing.weft))
    for gapchange in proposal.gap_changes:
        for gap in (gapchange.expected,gapchange.new):
            if gap is not None:fp.update(('thread',x) for x in (gap.a,gap.b))
    return frozenset(fp)


def independent_for_scheduler(state:State,left:Proposal,right:Proposal):
    return not bool(dependency_footprint(state,left)&dependency_footprint(state,right))
File 39 — source_unchanged/woven_safe_v3.py
Original byte size: 16919 Original SHA-256: c74e1f55d99a17e4dbbf48fb79e2009572f32495423e07db32cc55ec0df82474 Representation: Exact UTF-8 text
"""WovenLedger V3: certificate/authorization verification reference, NOT a live BFT protocol.

BFT safety is conditional on <1/3 Byzantine *per committee*, durable per-slot
honest no-double-sign, trusted static genesis/keys, correct cryptography, and
validated parent certificates. It does not implement leader election, networking,
view change, cross-shard 2PC, key custody, or unconditional liveness.
"""
from __future__ import annotations
from dataclasses import dataclass, asdict
from types import MappingProxyType
from typing import Mapping, Sequence
from pathlib import Path
import hashlib, json, sqlite3
from cryptography.hazmat.primitives.asymmetric.ed25519 import Ed25519PrivateKey, Ed25519PublicKey
from cryptography.exceptions import InvalidSignature

PROTOCOL = 'WOVEN_SAFE_V3_STATIC_EPOCH'

class InvalidMove(ValueError): pass
class InvalidCertificate(ValueError): pass
class DoubleVote(ValueError): pass

def canonical(x):
    return json.dumps(x, sort_keys=True, separators=(',', ':'), ensure_ascii=False, allow_nan=False).encode('utf-8')

def sha(label, x):
    return hashlib.sha256(label.encode('ascii')+b'\0'+canonical(x)).hexdigest()

def public_hex(private):
    from cryptography.hazmat.primitives import serialization
    return private.public_key().public_bytes(encoding=serialization.Encoding.Raw, format=serialization.PublicFormat.Raw).hex()

def demo_private(seed):
    """DETERMINISTIC TEST FIXTURE ONLY: NEVER production or monetary keys."""
    return Ed25519PrivateKey.from_private_bytes(hashlib.sha256(('WOVEN_TEST_ONLY:'+seed).encode()).digest())

def crypto_verify(pubhex, msg, sighex):
    try:
        Ed25519PublicKey.from_public_bytes(bytes.fromhex(pubhex)).verify(bytes.fromhex(sighex), msg)
        return True
    except (ValueError, InvalidSignature, TypeError):
        return False

def owner_message(network, intent_hash, owner):
    return canonical({'protocol':PROTOCOL,'type':'OWNER_APPROVAL','network':network,'intent_hash':intent_hash,'owner':owner})

def vote_message(network, axis, epoch, height, wave_hash):
    return canonical({'protocol':PROTOCOL,'type':'COMMIT_VOTE','network':network,'axis':axis,'epoch':epoch,'height':height,'wave_hash':wave_hash})

@dataclass(frozen=True)
class Transfer:
    resource: str
    from_owner: str
    to_owner: str
    expected_version: int

    def __post_init__(self):
        if not all(type(x) is str and x for x in (self.resource,self.from_owner,self.to_owner)):
            raise ValueError('transfer fields')
        if type(self.expected_version) is not int or self.expected_version<0:
            raise ValueError('transfer version')

@dataclass(frozen=True)
class Intent:
    network: str
    request_id: str
    expires_at_height: int
    transfers: tuple[Transfer, ...]

    def __post_init__(self):
        if type(self.transfers) is not tuple or any(type(t) is not Transfer for t in self.transfers):
            raise TypeError('intent transfers must be an immutable tuple of Transfer')

    def digest(self):
        return sha('WOVEN_INTENT_V3', asdict(self))

@dataclass(frozen=True)
class OwnerApproval:
    intent_hash: str
    owner: str
    signature: str

@dataclass(frozen=True)
class Wave:
    network: str
    epoch: int
    height: int
    parent: str
    intents: tuple[Intent, ...]

    def __post_init__(self):
        if type(self.intents) is not tuple or any(type(x) is not Intent for x in self.intents):
            raise TypeError('wave intents must be immutable tuple of Intent')
        if type(self.epoch) is not int or type(self.height) is not int:
            raise ValueError('epoch/height must be integers')

    def digest(self):
        return sha('WOVEN_WAVE_V3', asdict(self))

@dataclass(frozen=True)
class Vote:
    axis: str
    signer: str
    wave_hash: str
    signature: str

@dataclass(frozen=True)
class Certificate:
    wave: Wave
    approvals: tuple[OwnerApproval, ...]
    warp_votes: tuple[Vote, ...]
    weft_votes: tuple[Vote, ...]

    def __post_init__(self):
        if type(self.wave) is not Wave or any(type(x) is not tuple for x in (self.approvals,self.warp_votes,self.weft_votes)):
            raise TypeError('certificate fields must be immutable')
        if any(type(x) is not OwnerApproval for x in self.approvals):raise TypeError('approvals not OwnerApproval')
        if any(type(x) is not Vote for x in (*self.warp_votes,*self.weft_votes)):raise TypeError('votes not Vote')

@dataclass(frozen=True)
class Resource:
    owner: str
    version: int = 0
    recipient_must_sign: bool = False

    def __post_init__(self):
        if type(self.owner) is not str or type(self.version) is not int or self.version<0 or type(self.recipient_must_sign) is not bool:
            raise ValueError('resource field types')

class Genesis:
    __slots__=('_frozen','network','epoch','warp_keys','weft_keys','owner_keys','resources','hash')

    def __setattr__(self,name,value):
        if getattr(self,'_frozen',False):raise AttributeError('trusted genesis is frozen')
        object.__setattr__(self,name,value)

    def __init__(self, network, warp_keys, weft_keys, owner_keys, resources, epoch=0):
        self._frozen=False
        if not isinstance(network,str) or not network or not network.isascii(): raise ValueError('network id')
        if epoch!=0: raise ValueError('static initial epoch only')
        for name,keys in [('warp',warp_keys),('weft',weft_keys),('owner',owner_keys)]:
            if not keys or len(keys)!=len(set(keys.values())): raise ValueError(name+' duplicate committee public keys')
            if any(not isinstance(k,str) or not k or not isinstance(v,str) or len(v)!=64 for k,v in keys.items()):
                raise ValueError(name+' public key representation')
            try:
                for v in keys.values(): Ed25519PublicKey.from_public_bytes(bytes.fromhex(v))
            except ValueError as exc: raise ValueError(name+' malformed public key') from exc
        if any(not isinstance(v,Resource) or v.owner not in owner_keys or v.version<0 for v in resources.values()):
            raise ValueError('invalid genesis resource')
        self.network=network
        self.epoch=0
        self.warp_keys=MappingProxyType(dict(warp_keys))
        self.weft_keys=MappingProxyType(dict(weft_keys))
        self.owner_keys=MappingProxyType(dict(owner_keys))
        self.resources=MappingProxyType(dict(resources))
        self.hash=sha('WOVEN_GENESIS_V3', {'network':network,'epoch':0,'warp':dict(self.warp_keys),'weft':dict(self.weft_keys),'owner':dict(self.owner_keys),'resources':{k:asdict(v) for k,v in self.resources.items()}})
        self._frozen=True

    def committee(self,axis):
        if axis=='warp':return self.warp_keys
        if axis=='weft':return self.weft_keys
        raise ValueError('axis must be warp or weft')

    def tolerance(self,axis):
        n=len(self.committee(axis));return (n-1)//3

    def quorum(self,axis):
        n=len(self.committee(axis));return n-self.tolerance(axis)

    def overlap(self):
        # Actual identity/key intersection; membership in both roles is not independence.
        return len(set(self.warp_keys.values())&set(self.weft_keys.values()))


def validate_intent(intent, genesis, state, height, seen_requests, touched):
    if intent.network!=genesis.network:raise InvalidMove('intent wrong network')
    if not intent.request_id or intent.request_id in seen_requests:raise InvalidMove('duplicate/replayed request ID')
    if not isinstance(intent.expires_at_height,int) or height>intent.expires_at_height:raise InvalidMove('expired intent')
    if not intent.transfers or len(intent.transfers)>64:raise InvalidMove('empty/oversized intent')
    if not isinstance(intent.request_id,str) or not 1<=len(intent.request_id)<=128:raise InvalidMove('invalid request id')
    if tuple(sorted(intent.transfers,key=lambda x:x.resource))!=intent.transfers:
        raise InvalidMove('intent transfers must be resource-sorted')
    required=set()
    for op in intent.transfers:
        if not op.resource or not op.to_owner or op.to_owner not in genesis.owner_keys:raise InvalidMove('bad recipient')
        if op.resource in touched:raise InvalidMove('two transfers touch same resource in wave')
        if op.resource not in state:raise InvalidMove('unknown resource')
        old=state[op.resource]
        if old.owner!=op.from_owner or old.version!=op.expected_version:raise InvalidMove('wrong owner/version')
        if type(op.expected_version) is not int or op.expected_version<0:raise InvalidMove('invalid version')
        touched.add(op.resource)
        required.add(op.from_owner)
        if old.recipient_must_sign: required.add(op.to_owner)
    return required


def _apply_wave(wave, approvals, genesis, state, seen_requests):
    if wave.network!=genesis.network or wave.epoch!=genesis.epoch:raise InvalidMove('wrong network/epoch')
    if type(wave.height) is not int or wave.height<1 or wave.height>=2**64:raise InvalidMove('bad wave height')
    if not wave.intents or len(wave.intents)>128:raise InvalidMove('empty/oversized wave')
    if tuple(sorted(wave.intents,key=lambda x:x.digest()))!=wave.intents:raise InvalidMove('wave intents not hash-sorted')
    if len({x.digest() for x in wave.intents})!=len(wave.intents):raise InvalidMove('repeated intent hash')
    next_state=dict(state);next_seen=set(seen_requests);touched=set();requirements=set()
    for intent in wave.intents:
        owners=validate_intent(intent,genesis,state,wave.height,next_seen,touched)
        requirements.update((intent.digest(),owner) for owner in owners)
        next_seen.add(intent.request_id)
    proofmap={}
    for p in approvals:
        key=(p.intent_hash,p.owner)
        if key in proofmap:raise InvalidMove('duplicate owner proof')
        proofmap[key]=p.signature
    if proofmap.keys()!=requirements:raise InvalidMove('missing/extraneous owner authorization')
    for (ih,owner),signature in proofmap.items():
        if not crypto_verify(genesis.owner_keys[owner],owner_message(genesis.network,ih,owner),signature):
            raise InvalidMove('invalid owner signature')
    for intent in wave.intents:
        for tr in intent.transfers:
            old=next_state[tr.resource]
            next_state[tr.resource]=Resource(tr.to_owner, old.version+1, old.recipient_must_sign)
    return next_state,next_seen


def _check_votes(axis, votes, wave, genesis):
    committee=genesis.committee(axis); wave_hash=wave.digest(); seen=set()
    for vote in votes:
        if vote.axis!=axis or vote.wave_hash!=wave_hash:raise InvalidCertificate('vote domain/digest mismatch')
        if vote.signer in seen:raise InvalidCertificate('duplicate validator vote')
        if vote.signer not in committee:raise InvalidCertificate('unknown validator')
        seen.add(vote.signer)
        if not crypto_verify(committee[vote.signer],vote_message(genesis.network,axis,wave.epoch,wave.height,wave_hash),vote.signature):
            raise InvalidCertificate('forged/invalid vote signature')
    if len(seen)<genesis.quorum(axis):raise InvalidCertificate('insufficient '+axis+' quorum')


def verify_chain(genesis,chain):
    """Verifies an entire certified chain and returns snapshot. Does not trust claimed counters."""
    state=dict(genesis.resources);seen=set();parent=genesis.hash;h=1
    for cert in chain:
        wave=cert.wave
        if wave.height!=h or wave.parent!=parent:raise InvalidCertificate('wrong height or parent')
        state,seen=_apply_wave(wave,cert.approvals,genesis,state,seen)
        _check_votes('warp',cert.warp_votes,wave,genesis)
        _check_votes('weft',cert.weft_votes,wave,genesis)
        parent=wave.digest();h+=1
    return state,parent,seen


def prepare_wave(genesis,chain,wave,approvals):
    state,parent,seen=verify_chain(genesis,chain)
    if wave.network!=genesis.network or wave.epoch!=genesis.epoch:raise InvalidMove('wrong network/epoch')
    if wave.height!=len(chain)+1 or wave.parent!=parent:raise InvalidMove('proposal does not extend trusted committed head')
    return _apply_wave(wave,approvals,genesis,state,seen)

class HonestSigner:
    """Crash-restart persistent vote guard. Assumes SQLite and private keys remain safe."""
    def __init__(self, genesis, signer, axis, private_key, db_file):
        self.genesis=genesis;self.signer=signer;self.axis=axis;self.key=private_key
        if genesis.committee(axis).get(signer)!=public_hex(private_key):raise ValueError('unrecognized signing identity')
        self.db_file=str(db_file)
        Path(self.db_file).parent.mkdir(parents=True,exist_ok=True)
        with sqlite3.connect(self.db_file) as db:
            db.execute('PRAGMA journal_mode=WAL')
            db.execute('PRAGMA synchronous=FULL')
            db.execute('CREATE TABLE IF NOT EXISTS votes(network TEXT, axis TEXT, epoch INTEGER, height INTEGER, wave_hash TEXT, signature TEXT, PRIMARY KEY(network,axis,epoch,height))')
            db.commit()

    def vote(self, wave, approvals, committed_prefix):
        prepare_wave(self.genesis,committed_prefix,wave,approvals)
        msg=vote_message(wave.network,self.axis,wave.epoch,wave.height,wave.digest())
        with sqlite3.connect(self.db_file,timeout=10.0,isolation_level=None) as db:
            db.execute('PRAGMA synchronous=FULL')
            db.execute('BEGIN IMMEDIATE')
            row=db.execute('SELECT wave_hash,signature FROM votes WHERE network=? AND axis=? AND epoch=? AND height=?',
                (wave.network,self.axis,wave.epoch,wave.height)).fetchone()
            if row is not None:
                if row[0]!=wave.digest():
                    db.execute('ROLLBACK')
                    raise DoubleVote('durable no-double-sign rule forbids conflicting wave')
                db.execute('COMMIT')
                return Vote(self.axis,self.signer,wave.digest(),row[1])
            sig=self.key.sign(msg).hex()
            db.execute('INSERT INTO votes VALUES(?,?,?,?,?,?)',(wave.network,self.axis,wave.epoch,wave.height,wave.digest(),sig))
            db.execute('COMMIT')
        return Vote(self.axis,self.signer,wave.digest(),sig)


def approve_intent(genesis,intent,owner,owner_private):
    if genesis.owner_keys.get(owner)!=public_hex(owner_private):raise InvalidMove('owner key not pinned')
    if not any(t.from_owner==owner or t.to_owner==owner for t in intent.transfers):raise InvalidMove('not an affected party')
    return OwnerApproval(intent.digest(),owner,owner_private.sign(owner_message(genesis.network,intent.digest(),owner)).hex())


def check_certificate(genesis,committed_prefix,cert):
    prepare_wave(genesis,committed_prefix,cert.wave,cert.approvals)
    _check_votes('warp',cert.warp_votes,cert.wave,genesis)
    _check_votes('weft',cert.weft_votes,cert.wave,genesis)
    return True


def build_demo_genesis(nw=4,ne=4,shared=0):
    """Return (genesis, all private TEST-ONLY keys) for tests, never production."""
    if not (0<=shared<=min(nw,ne)):raise ValueError('shared committee count')
    wp={f'w{i}':demo_private(f'warp:{i}') for i in range(nw)}
    ep={f'e{i}':wp[f'w{i}'] if i<shared else demo_private(f'weft:{i}') for i in range(ne)}
    owners={name:demo_private('owner:'+name) for name in ['alice','bob','carol','dave']}
    g=Genesis('weave-research-testnet', {k:public_hex(v) for k,v in wp.items()},
      {k:public_hex(v) for k,v in ep.items()}, {k:public_hex(v) for k,v in owners.items()},
      {'red':Resource('alice',0),'blue':Resource('bob',0),'green':Resource('carol',0),'gold':Resource('alice',0)})
    return g,wp,ep,owners


def make_cert(genesis,chain,wave,approvals,warp_signers,weft_signers):
    w=tuple(s.vote(wave,approvals,chain) for s in warp_signers)
    e=tuple(s.vote(wave,approvals,chain) for s in weft_signers)
    c=Certificate(wave,tuple(approvals),w,e)
    check_certificate(genesis,chain,c)
    return c

if __name__=='__main__':
    print('WovenSafe V3 is a certificate-checking reference, not a running consensus network.')

def equivocation_evidence(genesis, prefix, left, right):
    """Verifiable evidence when two *valid* conflicting certificates share a height.

    Returns both votes for each signer who endorsed both wave hashes in an axis.
    The output is accountability material, not automatic slashing or identity proof.
    """
    check_certificate(genesis, prefix, left)
    check_certificate(genesis, prefix, right)
    x,y=left.wave,right.wave
    if x.network!=y.network or x.epoch!=y.epoch or x.height!=y.height or x.digest()==y.digest():
        raise ValueError('certificates do not conflict at one fixed slot')
    result={}
    for axis in ('warp','weft'):
        a={v.signer:v for v in getattr(left,axis+'_votes')}
        b={v.signer:v for v in getattr(right,axis+'_votes')}
        result[axis]={signer:{'left':asdict(a[signer]),'right':asdict(b[signer])} for signer in sorted(a.keys()&b.keys())}
    return result
File 40 — src/build_attack_matrix.py
Original byte size: 7893 Original SHA-256: 04a2d3fd4ce770d71bc73f4fcfd1be5ec13c02e58a626363c3d55ee64b9fb062 Representation: Exact UTF-8 text
from pathlib import Path
from collections import Counter
import re,csv,json
ROOT=Path(__file__).resolve().parents[1]
all_tests='\n'.join(p.read_text() for p in (ROOT/'tests').glob('test_*.py'))
C={
'Q1 Exact unweighted census':[
('vary committee n=3..6 and overlaps','test_exact_min_attack_matches_enumeration','SURVIVES'),
('mixed committee sizes','test_mixed_size_min_cost','SURVIVES'),
('bound tightness by exhaustive corruption sets','test_quorum_bad_identity_threshold_tight','SURVIVES'),
('nonintersecting submajority quorums','test_improper_quorum_no_intersection','FAILS_OUTSIDE_ASSUMPTIONS'),
('invalid membership shapes','test_roster_shape_invalid','REJECTS')],
'Q2 Signed dual-QC safety':[
('four corrupted keys across disjoint axes','test_overlimit_fork_exists_both_axes_disjoint','COUNTEREXAMPLE_OVER_THRESHOLD'),
('two shared corrupted keys','test_overlimit_fork_exists_shared_operators','COUNTEREXAMPLE_OVER_THRESHOLD'),
('one key corrupted per axis','test_only_one_bad_cannot_form_both_qcs','SURVIVES'),
('verify raw evidence of signatures and equivocation','test_double_voting_is_provable_signed_equivocation','SURVIVES'),
('single compromised axis blocked by other axis','test_one_axis_breach_still_fork_barrier','SURVIVES')],
'Q3 Key vs operator failure independence':[
('four independent key identities but one real operator','test_disjoint_signing_keys_can_share_one_operator','COUNTEREXAMPLE_OPERATOR_COST'),
('each key independently operated','test_unique_operators_equal_keys','SURVIVES_CONDITIONAL'),
('identical keys reused across both axes','test_shared_key_identity_same_operator','COUNTEREXAMPLE_CORRELATION'),
('all keys at one operator','test_all_signing_keys_controlled_by_one_operator','COUNTEREXAMPLE_OPERATOR_COST'),
('operator provenance missing','test_partial_operator_mapping_rejected','REJECTS')],
'Q4 Owner and witness authorization':[
('missing old crossing witness','test_geometry_move_under_old_cross_witness_requires_witness','REJECTS'),
('missing endpoint owner on crossing change','test_crossing_change_without_endpoint_owner_fails','REJECTS'),
('wrong/missing owner approval','test_unauthorized_owner_rejected','REJECTS'),
('cryptographic signature tampered','test_unauthenticated_policy_sig_rejected','REJECTS'),
('duplicate owner approval','test_duplicate_approval_rejected','REJECTS')],
'Q5 Geometry invariants':[
('occupied coordinate collision','test_occupied_coordinate_rejected','REJECTS'),
('out-of-range constrained gap','test_outside_gap_rejected','REJECTS'),
('legitimate crossing policy unbinding','test_crossing_contract_change_requires_both_owners_and_old_witness','SURVIVES_AUTHORIZED'),
('legitimate tightening of owner-approved gap','test_added_gap_claim_requires_both_owners','SURVIVES_AUTHORIZED'),
('30 randomized invalid out-of-range moves','test_random_out_of_range_positions_never_mutate_state','SURVIVES_ALL_CASES')],
'Q6 Composite finality & roots':[
('changed state receipt after signed V3 wave','test_tamper_after_valid_cert_changes_receipt_and_is_rejected','REJECTS'),
('missing sidecar despite V3 signatures','test_missing_receipt_rejected','REJECTS'),
('rewritten anchored proposal','test_swapped_policy_sidecar_rejected','REJECTS'),
('missing quorum despite policy-approved change','test_policy_only_claim_does_not_skip_v3_signatures','REJECTS'),
('missing V3 owner signature despite geometry approval','test_owner_v3_signature_dropped_with_valid_geometry_rejected','REJECTS'),
('24 consecutive signed versions (experiment trace)','test_multiple_heights_preserve_linked_roots','SURVIVES_BOUNDED')],
'Q7 Durable no-double-sign':[
('restart from intact SQLite journal','test_same_validator_db_reboot_does_not_double_sign','SURVIVES'),
('lost database permits key re-signing','test_db_rollback_can_double_sign_demonstration','COUNTEREXAMPLE_STORAGE_ROLLBACK'),
('one key attempts both wave hashes','test_only_one_bad_cannot_form_both_qcs','SURVIVES_DURABLE_STORE'),
('foreign signer attempted vote','test_mutated_pinned_roster_quorum_cannot_sign_accidentally','REJECTS')],
'Q8 Network timing and availability':[
('delayed honest packets','test_all_quorum_after_delays','SURVIVES_CONDITIONAL'),
('up to one silent validator per axis','test_up_to_one_silent_validator_per_axis_still_commits','SURVIVES_CONDITIONAL'),
('two silent voters in one axis','test_two_silent_validators_on_warp_stall','COUNTEREXAMPLE_AVAILABILITY'),
('no proposer solicitation','test_proposal_omission_cannot_commit','COUNTEREXAMPLE_LIVENESS'),
('zero-fault split votes','test_honest_split_votes_stall_without_byzantines','COUNTEREXAMPLE_LIVENESS'),
('duplicate vote packets falsely increase counted votes','test_dup_packets_do_not_count_twice','REJECTS')],
'Q9 Weighted variants':[
('generic overlap weight bound may be loose','test_weighted_lower_bound_can_be_strict','COUNTEREXAMPLE_TIGHTNESS'),
('same keys on two weighted axes','test_shared_weighted_4_of_4_min_cost_2','SURVIVES_WEIGHTED_EXACT'),
('disjoint weighted axes','test_disjoint_weighted_4_of_4_min_cost_4','SURVIVES_WEIGHTED_EXACT'),
('operator-specific compromise cost','test_weighted_attack_cost_not_same_as_identity_count','COUNTEREXAMPLE_NAIVE_COUNT'),
('quorum less than half permits no intersection','test_weighted_no_intersection_when_quorum_below_half','COUNTEREXAMPLE_NO_INTERSECTION')],
'Q10 Epoch / domains':[
('two incompatible epoch genesis choices','test_unrelated_genesis_rosters_can_each_certify_conflicting_slot','COUNTEREXAMPLE_NO_HANDOFF'),
('foreign trusted genesis root','test_foreign_genesis_does_not_accept_signatures','REJECTS'),
('cross-axis replay despite key reuse','test_cross_axis_replay_of_vote_forbidden','REJECTS'),
('height replay despite same signer','test_height_replay_signature_domain','REJECTS'),
('parent mismatch in signed wave','test_tamper_cert_parent_breaks_signature','REJECTS')],
'Q11 Serializer/simulator integrity':[
('bool accepted as int by V3 historical code','test_bool_expiry_rejected_even_though_v3_accepts_python_bool','BLOCKED_IN_BRIDGE_ONLY'),
('tampered delivery signature','test_fake_signature_packet_is_discarded','REJECTS'),
('foreign packet identity','test_foreign_roster_packet_is_discarded','REJECTS'),
('bad wavehash packet','test_bad_hash_packet_is_discarded','REJECTS'),
('delays 0–10 produce correct delivery frontier','test_delay_bounds','SURVIVES_SIMULATED')],
'Q12 Demographic/probabilistic semantics':[
('exact rational mass normalization across populations','test_multivariate_distribution_exact','SURVIVES'),
('known fixed 30/8/10/10 example','test_archived_example_exact_values','SURVIVES'),
('key-overlap changes attack cost even if size fixed','test_overlap_can_reduce_fork_cost_without_changing_quorum_size','COUNTEREXAMPLE_UNIFORM_ASSUMPTION'),
('safety and availability can diverge','test_both_axes_availability_different_from_safety','COUNTEREXAMPLE_SAFETY_EQ_AVAILABILITY'),
('corruption monotonicity under worst-case placements','test_corruption_monotone','SURVIVES_SMALL_ENUMERATION')]
}
rows=[]
for claim,items in C.items():
 for i,(attack,test,status) in enumerate(items,1):
  if not re.search(r'^def '+re.escape(test)+r'\(',all_tests,re.M):raise RuntimeError('Unmatched source test '+test)
  rows.append({'claim':claim,'attack_n':i,'attack':attack,'source_test':test,'observed_status':status,'interpretation':'Tested in new deterministic suite; does not certify production or arbitrary adversarial coverage'})
with (ROOT/'docs'/'ADVERSARIAL_CLAIM_LEDGER.csv').open('w',newline='') as f:
 w=csv.DictWriter(f,fieldnames=list(rows[0]));w.writeheader();w.writerows(rows)
(ROOT/'results'/'ADVERSARIAL_SUMMARY.json').write_text(json.dumps({'claim_groups':len(C),'total_attacks':len(rows),'min_per_group':min(len(v) for v in C.values()),'by_disposition':dict(Counter(x['observed_status'] for x in rows))},indent=2))
print('groups',len(C),'attacks',len(rows),'least',min(len(v) for v in C.values()))
File 41 — src/build_notebook.py
Original byte size: 5784 Original SHA-256: b280c9000170d04d9f7c1d81a84ced775ae5188376bbf1c86ae11950839903d7 Representation: Exact UTF-8 text
from pathlib import Path
import nbformat, json
from nbclient import NotebookClient
ROOT=Path(__file__).resolve().parents[1]
cells=[]
def md(t):cells.append(nbformat.v4.new_markdown_cell(t))
def code(t):cells.append(nbformat.v4.new_code_cell(t))
md('# Woven Census / Byzantine Certificate Boundary — Executed Research Notebook\n\nThe notebook validates finite quorum combinatorics, actual signature-backed single-slot forks **above** the admissible Byzantine bound, typed resource authorization, and the liveness counterexample. It does **not** implement a full live Byzantine consensus protocol. All cryptographic keys are predictable testing fixtures.')
code('''from pathlib import Path
import sys, json, tempfile, subprocess
root=Path.cwd()
for path in (root/'src',root/'source_unchanged',root/'tests'):
    if str(path) not in sys.path: sys.path.insert(0,str(path))
from census_math import canonical_rosters, exact_risks
from weighted_census import WeightedAxis
from operator_census import min_compromised_operators
from woven_census_bridge import build_demo_bridge,sign_and_certify
import woven_policy_v01 as G
from test_byzantine_counterexamples import forge_over_limit
print('Root',root,'; test-only keys, no network.')''')
md('## 1. Exact fork-key threshold as committee rosters overlap')
code('''rows=[]
for s in range(5):
    c=canonical_rosters(4,4,s)
    rows.append(dict(shared=s,threshold=c.min_bad,enumerated=c.verified_min_bad()))
assert all(v['threshold']==v['enumerated'] for v in rows)
rows''')
md('## 2. Exact risk fractions, not measured probabilities')
code('''risk=exact_risks(30,8,10,10)
print(json.dumps(risk,indent=2))
assert risk['both_unsafe_fraction']=='196/26013' ''')
md('## 3. Weighted quorum lower bound is sometimes loose')
code('''a=WeightedAxis((('big',4),('a',1),('b',1),('c',1)),5)
print('generic lower bound',a.weight_overlap_lower_bound,'exact census',a.minimum_intersection_weight())
assert a.weight_overlap_lower_bound==3 and a.minimum_intersection_weight()==4''')
md('## 4. One operator with multiple keys collapses claimed disjointness')
code('''c=canonical_rosters(4,4,0)
ops={k:k for k in c.warp|c.weft}
for k in ('x0','x1','y0','y1'):ops[k]='one_operator'
r=min_compromised_operators(c,ops)
print('signing keys required',c.min_bad,'operators required',r['min_corrupted_operators'])
assert c.min_bad==4 and r['min_corrupted_operators']==1''')
md('## 5. An authenticated and valid owner-approved geometry transition')
code('''with tempfile.TemporaryDirectory() as directory:
    ledger,ws,es,keys=build_demo_bridge(directory)
    p=G.Proposal(ledger.genesis.network,'notebook-001',0,ledger.initial_geometry.hash(),
          (G.Move('red',0,G.Coordinate(0,0),G.Coordinate(0,1)),))
    pa=tuple(G.sign_proposal(p,n,keys[n]) for n in ('alice','dave'))
    wave,ap,receipt=ledger.prepare(p,pa,keys)
    proof=sign_and_certify(ledger,wave,ap,receipt,ws,es)
    final=ledger.append(proof)
    print(json.dumps({'height':final['height'],'state_root':final['root'],'red_owner':final['resources']['red'].owner,'warp_votes':len(proof.certificate.warp_votes),'weft_votes':len(proof.certificate.weft_votes)},indent=2))
    assert final['height']==1''')
md('## 6. Signature-backed counterexample above the quorum fault bound')
code('''with tempfile.TemporaryDirectory() as directory:
    genesis,left,right,evidence=forge_over_limit(Path(directory),shared=0)
    print('valid conflicting certificates:',left.wave.digest()[:16],right.wave.digest()[:16])
    print('equivocations by axis:',{ax:sorted(evidence[ax]) for ax in evidence})
    assert len(evidence['warp'])==2 and len(evidence['weft'])==2''')
md('## 7. Negative result: zero faulty validators can still stall progress\n\nFor a four-member committee, A receives 2 honest durable votes and B receives 2; both remain below the three-vote quorum and no one may re-sign. There is no round-change protocol in V3. This is a **liveness counterexample**, not a safety break. See `tests/test_byzantine_counterexamples.py`.')
code('''cmd=[sys.executable,'-m','pytest','-q','tests/test_byzantine_counterexamples.py','tests/test_census_math.py']
res=subprocess.run(cmd,stdout=subprocess.PIPE,stderr=subprocess.STDOUT,text=True,cwd=root)
print(res.stdout[-1400:]);assert res.returncode==0''')
md('## 8. Bounded conclusion\n\n- **Proved**: same-slot quorum intersection, exact minimum corrupt signing-key census for fixed rosters, deterministic composite application constraints, qualified prefix safety.\n- **Refuted**: automatic progress from signed census, independence from unique public keys, unconstrained weighted lower-bound tightness, unguarded epoch changes.\n- **Not implemented**: real network, Byzantine pacemaker, production custody, adaptive corruption resilience, epoch rotation, cross-shard settlement.\n\nSee `docs/WOVEN_CENSUS_THEOREM_PAPER.md` for numbered equations and source attributions.')
nb=nbformat.v4.new_notebook(cells=cells,metadata={'kernelspec':{'display_name':'Python 3','language':'python','name':'python3'}})
path=ROOT/'notebook'/'WOVEN_CENSUS_EXECUTED.ipynb'
path.write_text(nbformat.writes(nb),encoding='utf8')
client=NotebookClient(nb,timeout=180,kernel_name='python3',resources={'metadata':{'path':str(ROOT)}})
executed=client.execute()
path.write_text(nbformat.writes(executed),encoding='utf8')
errs=[(i,o.get('evalue','')) for i,c in enumerate(executed.cells) if c.cell_type=='code' for o in c.get('outputs',[]) if o.output_type=='error']
assert not errs,errs
(ROOT/'results'/'NOTEBOOK_EXECUTION.json').write_text(json.dumps({'cells':len(executed.cells),'code_cells':sum(c.cell_type=='code' for c in executed.cells),'execution_errors':errs,'status':'executed-successfully'},indent=2))
print('Executed notebook',path,'cells',len(executed.cells),'errors',len(errs))
File 42 — src/census_math.py
Original byte size: 4575 Original SHA-256: 8ba0c69e44d39957259395208201191758e43206e63122d560092609c7f4fcb7 Representation: Exact UTF-8 text
"""Exact signed-census quorum combinatorics. No networking or consensus is implied."""
from __future__ import annotations
from dataclasses import dataclass
from itertools import combinations
from math import comb
from fractions import Fraction

@dataclass(frozen=True)
class CommitteeCensus:
    warp: frozenset[str]
    weft: frozenset[str]
    qw: int
    qe: int
    def __post_init__(self):
        for members,q in ((self.warp,self.qw),(self.weft,self.qe)):
            if not members or any(type(m) is not str or not m for m in members): raise ValueError('invalid identities')
            if type(q) is not int or not 1<=q<=len(members): raise ValueError('invalid quorum')
    @property
    def nw(self):return len(self.warp)
    @property
    def ne(self):return len(self.weft)
    @property
    def shared(self):return len(self.warp&self.weft)
    @property
    def dw(self):return max(0,2*self.qw-self.nw)
    @property
    def de(self):return max(0,2*self.qe-self.ne)
    @property
    def min_bad(self):return self.dw+self.de-min(self.shared,self.dw,self.de)
    @property
    def quorum_intersecting(self):return self.dw>=1 and self.de>=1
    def vote_safety_guarantee(self,bad:frozenset[str]):
        return len(bad&self.warp)<self.dw or len(bad&self.weft)<self.de
    def guaranteed_ability_to_form_quorum(self,bad:frozenset[str]):
        return len(self.warp-bad)>=self.qw and len(self.weft-bad)>=self.qe
    def verified_min_bad(self):
        if self.nw>6 or self.ne>6:raise ValueError('finite enumeration for small committees only')
        W=[frozenset(x) for x in combinations(sorted(self.warp),self.qw)]
        E=[frozenset(x) for x in combinations(sorted(self.weft),self.qe)]
        return min(len((wa&wb)|(ea&eb)) for wa in W for wb in W for ea in E for eb in E)

def canonical_rosters(nw:int,ne:int,shared:int):
    if any(type(x) is not int for x in (nw,ne,shared)) or nw<1 or ne<1 or shared<0 or shared>min(nw,ne):raise ValueError('committee shape')
    w={f'x{i}' for i in range(nw)}
    e={f'x{i}' for i in range(shared)}|{f'y{i}' for i in range(ne-shared)}
    qw=nw-(nw-1)//3;qe=ne-(ne-1)//3
    return CommitteeCensus(frozenset(w),frozenset(e),qw,qe)

def multivariate_hypergeom(N:int,K:int,nw:int,ne:int):
    """Uniform K compromised identities over N fixed distinct operators; disjoint committees."""
    if any(type(x) is not int for x in (N,K,nw,ne)) or not 0<=K<=N or min(nw,ne)<0 or nw+ne>N:raise ValueError('bad population')
    den=comb(N,K);out={}
    for i in range(min(K,nw)+1):
        for j in range(min(K-i,ne)+1):
            k=K-i-j
            if 0<=k<=N-nw-ne:
                out[(i,j)]=Fraction(comb(nw,i)*comb(ne,j)*comb(N-nw-ne,k),den)
    assert sum(out.values(),Fraction())==1
    return out

def exact_risks(N,K,nw,ne):
    dist=multivariate_hypergeom(N,K,nw,ne)
    dw=2*(nw-(nw-1)//3)-nw
    de=2*(ne-(ne-1)//3)-ne
    both=sum((p for (i,j),p in dist.items() if i>=dw and j>=de),Fraction())
    either=sum((p for (i,j),p in dist.items() if i>=dw or j>=de),Fraction())
    live_both=sum((p for (i,j),p in dist.items() if i<=nw-(nw-(nw-1)//3) and j<=ne-(ne-(ne-1)//3)),Fraction())
    return dict(N=N,K=K,nw=nw,ne=ne,delta_w=dw,delta_e=de,
      both_unsafe_fraction=str(both),both_unsafe_probability=float(both),
      either_unsafe_fraction=str(either),either_unsafe_probability=float(either),
      both_available_under_silent_faults_fraction=str(live_both),
      both_available_under_silent_faults_probability=float(live_both),
      model='uniform fixed K corrupt operators; two disjoint designated committees; exact hypergeometric, not real-world attack rate')


def enumerate_corrupt_positions(census:CommitteeCensus):
    """Exhaustively count corruption sets by absolute size for a small operator census."""
    pop=sorted(census.warp|census.weft)
    if len(pop)>14:raise ValueError('too many operators')
    out=[]
    for b in range(len(pop)+1):
        unsafe=0;dead=0
        for idx in combinations(pop,b):
            S=frozenset(idx)
            if not census.vote_safety_guarantee(S):unsafe+=1
            if not census.guaranteed_ability_to_form_quorum(S):dead+=1
        out.append(dict(bad_identities=b,total_assignments=comb(len(pop),b),
             fork_feasible_membership_assignments=unsafe,stall_feasible_assignments=dead))
    return out

if __name__=='__main__':
    import json
    print(json.dumps({'n4':[{'overlap':s,'cost':canonical_rosters(4,4,s).min_bad,'enumerated':canonical_rosters(4,4,s).verified_min_bad()} for s in range(5)],'sampling':exact_risks(30,8,10,10)},indent=2))
File 43 — src/delivery_simulator.py
Original byte size: 4678 Original SHA-256: 7bd59225bb72969fdb673bd0f8e9c51750733e60d0d91a961ebc452aa88bd71a Representation: Exact UTF-8 text
"""Deterministic message-delivery simulator, NOT a Byzantine pacemaker or network stack.

This simulator signs a *previously authorized single candidate* with V3 durable
signers after V4 preflight, delivers vote packets at specified tick delays, and
commits only after both quorums arrive. Competing candidates can stall forever.
"""
from __future__ import annotations
from dataclasses import dataclass
from collections import defaultdict
from typing import Sequence
import woven_census_bridge as B
import woven_safe_v3 as V3

@dataclass(frozen=True)
class Packet:
    delivery_tick: int
    vote: V3.Vote

class SimulatedLink:
    def __init__(self):
        self.tick=0
        self.pending=[]
        self.delivered=[]
    def send(self,vote:V3.Vote,delay:int=0):
        if type(delay) is not int or delay<0:raise ValueError('delay')
        self.pending.append(Packet(self.tick+delay,vote))
    def advance(self,steps=1):
        if type(steps) is not int or steps<0:raise ValueError('steps')
        self.tick+=steps
        ready=[p for p in self.pending if p.delivery_tick<=self.tick]
        self.pending=[p for p in self.pending if p.delivery_tick>self.tick]
        self.delivered.extend(ready)
        return ready

class SingleCandidateSimulator:
    def __init__(self,ledger,warps,wefts):
        self.ledger=ledger;self.signers={'warp':list(warps),'weft':list(wefts)}
        self.link=SimulatedLink();self.votes={'warp':{},'weft':{}}
        self.wave=None;self.approvals=None;self.receipt=None
        self.invalid_packets=0;self.double_vote_attempts=0
    def start(self,wave,approvals,receipt):
        if self.wave is not None:raise ValueError('one candidate per simulator')
        state=self.ledger.audit()
        B.verify_application_step(self.ledger.genesis,state['resources'],state['seen_requests'],state['head'],state['geometry'],wave,approvals,receipt)
        self.wave=wave;self.approvals=approvals;self.receipt=receipt
    def solicit(self,axis,signer_index,delay=0):
        if self.wave is None:raise ValueError('no proposal')
        signer=self.signers[axis][signer_index]
        state=self.ledger.audit()
        B.verify_application_step(self.ledger.genesis,state['resources'],state['seen_requests'],state['head'],state['geometry'],self.wave,self.approvals,self.receipt)
        try:
            vote=signer.vote(self.wave,self.approvals,[x.certificate for x in self.ledger.bundles])
        except V3.DoubleVote:
            self.double_vote_attempts+=1;raise
        self.link.send(vote,delay)
    def receive(self):
        self.link.advance(0)
        fresh=self.link.delivered
        self.link.delivered=[]
        for packet in fresh:
            v=packet.vote;committee=self.ledger.genesis.committee(v.axis) if v.axis in ('warp','weft') else {}
            if v.signer not in committee or v.wave_hash!=self.wave.digest() or not V3.crypto_verify(committee[v.signer],
                    V3.vote_message(self.wave.network,v.axis,self.wave.epoch,self.wave.height,self.wave.digest()),v.signature):
                self.invalid_packets+=1;continue
            old=self.votes[v.axis].get(v.signer)
            if old is not None and old.signature!=v.signature:raise V3.InvalidCertificate('duplicate signer with conflicting signatures')
            self.votes[v.axis][v.signer]=v
        return {axis:len(d) for axis,d in self.votes.items()}
    def advance(self,steps=1):
        self.link.advance(steps)
        return self.receive()
    def ready(self):
        return all(len(self.votes[axis])>=self.ledger.genesis.quorum(axis) for axis in ('warp','weft'))
    def finalize(self):
        self.receive()
        if not self.ready():return None
        c=V3.Certificate(self.wave,tuple(self.approvals),tuple(self.votes['warp'].values()),tuple(self.votes['weft'].values()))
        b=B.CertifiedBundle(c,self.receipt)
        return self.ledger.append(b)

if __name__=='__main__':
 import tempfile,json
 import woven_policy_v01 as G
 with tempfile.TemporaryDirectory() as d:
    l,ws,es,keys=B.build_demo_bridge(d)
    p=G.Proposal(l.genesis.network,'network-demo',0,l.initial_geometry.hash(),(G.Move('red',0,G.Coordinate(0,0),G.Coordinate(0,1)),))
    sig=tuple(G.sign_proposal(p,who,keys[who]) for who in ('alice','dave'))
    wave,ap,receipt=l.prepare(p,sig,keys)
    sim=SingleCandidateSimulator(l,ws,es)
    sim.start(wave,ap,receipt)
    for j in range(3):sim.solicit('warp',j,j);sim.solicit('weft',j,2*j)
    for tick in range(5):sim.advance(1)
    print(json.dumps({'votes':{x:len(y) for x,y in sim.votes.items()},'ready':sim.ready(),
       'finalize_height':sim.finalize()['height'],'simulated_ticks':sim.link.tick},indent=2))
File 44 — src/experiments.py
Original byte size: 4850 Original SHA-256: e60fd599fccb8b2f478de3acf6ef35bbd668e77e583ff1ea16777c1e55f99a2a Representation: Exact UTF-8 text
"""Deterministic executable evidence for accepted and intentionally failed properties."""
from __future__ import annotations
from pathlib import Path
import json,tempfile,time,sys,hashlib
from dataclasses import asdict
import woven_census_bridge as B
import woven_policy_v01 as G
from census_math import canonical_rosters, exact_risks, enumerate_corrupt_positions
from weighted_census import WeightedAxis,exact_weighted_bicensus_min_compromises

ROOT=Path(__file__).resolve().parents[1];RESULT=ROOT/'results';RESULT.mkdir(exist_ok=True)

# Explicitly import test construction to avoid two different attacks producing different evidence.
sys.path.insert(0,str(ROOT/'tests'))
from test_byzantine_counterexamples import forge_over_limit


def report():
  exact={'uniform_overlap':[], 'risk_30_8_10_10':exact_risks(30,8,10,10),
         'uniform_corruption_census':enumerate_corrupt_positions(canonical_rosters(4,4,2))}
  for i in range(5):
   c=canonical_rosters(4,4,i)
   exact['uniform_overlap'].append(dict(overlap=i,warp_quorum=c.qw,weft_quorum=c.qe,
                      theoretical_min_bad=c.min_bad,independent_exhaustive_result=c.verified_min_bad()))
  v=WeightedAxis((('big',4),('a',1),('b',1),('c',1)),5)
  exact['weighted_counterexample']={'generic_overlap_lower_bound':v.weight_overlap_lower_bound,
             'actual_exhaustive_minimum':v.minimum_intersection_weight(),
             'minimum_compromised_keys':v.minimum_intersection_identity_count()}
  (RESULT/'EXACT_QUORUM_CENSUS.json').write_text(json.dumps(exact,indent=2))

  attacks={}
  for overlap in (0,2):
    with tempfile.TemporaryDirectory() as t:
      g,left,right,evidence=forge_over_limit(Path(t),shared=overlap)
      name='disjoint_committees' if overlap==0 else 'two_shared_signing_keys'
      attacks[name]={ 'status':'TWO_CONFLICTING_VALID_CREDENTIAL_CERTIFICATES_ABOVE_FAULT_BOUND',
         'genesis_hash':g.hash,'overlap_key_count':g.overlap(),'network':g.network,
         'genesis_public':{'network':g.network,'warp_keys':dict(g.warp_keys),'weft_keys':dict(g.weft_keys),
                           'owner_keys':dict(g.owner_keys),'resources':{k:asdict(v) for k,v in g.resources.items()},'epoch':g.epoch},
         'left_certificate':asdict(left),'right_certificate':asdict(right),
         'signed_double_vote_evidence':evidence,
         'physical_corrupted_key_count':len({g.warp_keys[k] for k in evidence['warp']}|{g.weft_keys[k] for k in evidence['weft']})}
  (RESULT/'ACTUAL_SIGNED_FORK_COUNTEREXAMPLES.json').write_text(json.dumps(attacks,indent=2))

  with tempfile.TemporaryDirectory() as t:
    l,ws,es,k=B.build_demo_bridge(t)
    history=[];start=time.perf_counter()
    for i in range(24):
      old=l.audit()['geometry'];thread=next(q for q in old.threads if q.id=='red')
      new=G.Coordinate(0,1 if i%2==0 else 2)
      p=G.Proposal(l.genesis.network,'bench-round-'+str(i),old.height,old.hash(),(G.Move('red',thread.version,thread.coord,new),))
      ap=tuple(G.sign_proposal(p,n,k[n]) for n in ('alice','dave'))
      wave,oa,receipt=l.prepare(p,ap,k)
      tic=time.perf_counter()
      bb=B.sign_and_certify(l,wave,oa,receipt,ws,es)
      l.append(bb)
      dt=time.perf_counter()-tic
      history.append({'height':i+1,'certify_append_wall_seconds':dt,'wave_hash':wave.digest(),
          'warp_vote_signatures':len(bb.certificate.warp_votes),'weft_vote_signatures':len(bb.certificate.weft_votes),
          'v3_owner_signatures':len(oa),'geometry_authorization_signatures':len(ap),
          'composite_root':receipt.new_state_root})
    sec=time.perf_counter()-start
    perf={'model':'single-process deterministic CPU-only cryptographic fixture; full history reverified every height; no networking, durable production keys, throughput, latency or scalability claims',
      'n_heights':len(history),'elapsed_wall_seconds':sec,'illustrative_signed_wave_steps_per_second':len(history)/sec,
      'final_height':l.audit()['height'],'final_root':l.audit()['root'],'steps':history}
    (RESULT/'SINGLE_PROCESS_EXECUTION_TRACE.json').write_text(json.dumps(perf,indent=2))
  summary={'census_min_bad_disjoint_n4':exact['uniform_overlap'][0]['theoretical_min_bad'],
          'census_min_bad_shared_two_n4':exact['uniform_overlap'][2]['theoretical_min_bad'],
          'fork_evidence_exists':{k:v['physical_corrupted_key_count'] for k,v in attacks.items()},
          'sampling_example':exact['risk_30_8_10_10'],
          'signed_state_transitions':perf['n_heights'],
          'final_state_root':perf['final_root'],
          'elapsed_seconds':perf['elapsed_wall_seconds'],
          'disposition':'CONDITIONAL STATIC-CERTIFICATE SAFETY ONLY; LIVE BYZANTINE CONSENSUS AND LIVENESS NOT PROVED'}
  (RESULT/'EXECUTION_SUMMARY.json').write_text(json.dumps(summary,indent=2))
  print(json.dumps(summary,indent=2))

if __name__=='__main__':report()
File 45 — src/operator_census.py
Original byte size: 1789 Original SHA-256: b1fb778b511ed91e2fb080cebbf740e710f7bf9ed11b6cc5f080e0247ba49126 Representation: Exact UTF-8 text
"""Failure-domain census: signing keys are not a census of independent operators."""
from itertools import combinations
from census_math import CommitteeCensus

def min_compromised_operators(c:CommitteeCensus,operator_of:dict[str,str]):
    if set(operator_of)!=c.warp|c.weft or any(type(v) is not str or not v for v in operator_of.values()):
       raise ValueError('complete operator registry required')
    if c.nw>7 or c.ne>7:raise ValueError('exhaustive small-census only')
    qW=[frozenset(v) for v in combinations(sorted(c.warp),c.qw)]
    qE=[frozenset(v) for v in combinations(sorted(c.weft),c.qe)]
    lowest=None;proof=None
    for wa in qW:
      for wb in qW:
        required_w=wa&wb
        for ea in qE:
          for eb in qE:
            required=required_w|(ea&eb)
            operators={operator_of[s] for s in required}
            if lowest is None or len(operators)<lowest:
                lowest=len(operators)
                proof={'double_signing_keys':sorted(required),'compromised_operator_ids':sorted(operators),
                       'warp_certificate_members':sorted(wa),'warp_conflicting_members':sorted(wb),
                       'weft_certificate_members':sorted(ea),'weft_conflicting_members':sorted(eb)}
    return {'min_corrupted_operators':lowest,'witness':proof,
       'assumption':'all keys assigned to one named operator are simultaneously compromised; signed key-based census does not authenticate this grouping'}

if __name__=='__main__':
 import json
 from census_math import canonical_rosters
 c=canonical_rosters(4,4,0)
 ops={k:k for k in c.warp|c.weft}
 for k in ['x0','x1','y0','y1']:ops[k]='one_operator_four_keys'
 print(json.dumps({'key_identity_threshold':c.min_bad,'operator_threshold':min_compromised_operators(c,ops)},indent=2))
File 46 — src/pack_release.py
Original byte size: 5093 Original SHA-256: 1c80533b794229964e5261c28a683f2189dc15e5fc6371e4cc089a4193165cb9 Representation: Exact UTF-8 text
from pathlib import Path
from PIL import Image
import zipfile,hashlib,csv,json,sys
ROOT=Path(__file__).resolve().parents[1]
EXCLUDE={'WOVEN_CENSUS_ALL_SOURCES_FLAT.md','MANIFEST_SHA256.csv'}

def sha(p):return hashlib.sha256(Path(p).read_bytes()).hexdigest()
def files():
 out=[]
 for p in ROOT.rglob('*'):
  if not p.is_file() or p.name in EXCLUDE or '__pycache__' in p.parts or '.pytest_cache' in p.parts or p.suffix=='.pyc':continue
  if p.is_relative_to(ROOT/'qa') and p.name.startswith('pdf_page_'):continue
  if p.is_relative_to(ROOT/'baseline_v3') and p.name=='requirements.txt':pass
  out.append(p)
 return sorted(out,key=lambda p:str(p.relative_to(ROOT)))

def manifest(fs):
 p=ROOT/'MANIFEST_SHA256.csv'
 with p.open('w',newline='',encoding='utf8') as f:
  wr=csv.writer(f);wr.writerow(['relative_file','byte_count','sha256','representation_in_flat'])
  for x in fs:
   text=x.suffix.lower() in ('.py','.md','.tex','.json','.csv','.txt','.xml','.ipynb') or x.name in ('requirements.txt','README.md')
   wr.writerow([x.relative_to(ROOT).as_posix(),x.stat().st_size,sha(x),'Exact text' if text else 'PDF text extraction' if x.suffix.lower()=='.pdf' else 'Binary metadata only'])
 return p

def flatten(fs,man):
 out=ROOT/'WOVEN_CENSUS_ALL_SOURCES_FLAT.md'
 hdr=['# Woven Census / Byzantine Audit — Every File in One Markdown Source',
      '', '**Generated 13 November 2026.** The original PDF and PNG remain binary files in the ZIP; the PDF is represented below by page-by-page extracted text, PNG images by byte count and SHA-256. All other text, code, notebook JSON and proof sources are represented verbatim in separate fenced sections.',
      '', '**Status:** This is an experimental quorum/certificate/state-verification programme, NOT a production Byzantine consensus implementation. Source manuscripts, prior V3 and policy V01 were not edited.',
      '', f'**Archive entries:** {len(fs)+2} (including this flat Markdown and manifest); **source files:** {len(fs)}; **manifest entries:** {len(fs)}.',
      '', '## File index', '', '| # | Original relative path | Bytes | SHA-256 | Representation |','|---:|---|---:|---|---|']
 records=[]
 for i,p in enumerate(fs+[man],1):
  name=p.relative_to(ROOT).as_posix();h=sha(p);b=p.stat().st_size
  if p.suffix.lower()=='.pdf':mode='PDF page text'
  elif p.suffix.lower() in ('.png','.jpg','.jpeg','.svg') and p.suffix.lower()!='.svg':mode='Image metadata only'
  else:mode='Exact UTF-8 text'
  records.append((i,p,name,b,h,mode))
  hdr.append(f'| {i} | `{name}` | {b} | `{h}` | {mode} |')
 body=['','---','','## Full file representations', '']
 for i,p,name,b,h,mode in records:
  body.extend([f'### File {i:02d} — `{name}`','',f'**Original byte size:** {b}  ','**Original SHA-256:** `'+h+'`  ',f'**Representation:** {mode}',''])
  if mode=='Exact UTF-8 text':
   t=p.read_text(encoding='utf8')
   lang={'.py':'python','.tex':'latex','.json':'json','.ipynb':'json','.csv':'csv','.xml':'xml','.md':'markdown'}.get(p.suffix.lower(),'text')
   fence='~'*max(7,max((len(k.group()) for k in __import__('re').finditer(r'~{3,}',t)),default=0)+2)
   body.extend([fence+lang,t.rstrip('\n'),fence,''])
  elif mode=='PDF page text':
   import fitz
   doc=fitz.open(p)
   for j,page in enumerate(doc,1):
    fence='~~~~~~~~~~~~~'
    body.extend([f'#### Extracted PDF page {j} / {len(doc)}', '',fence+'text',page.get_text(sort=True).rstrip('\n'),fence,''])
   body.extend(['*PDF layout/fonts/vector drawings are NOT embedded in the flat text edition. The complete original binary PDF is in the research ZIP.*',''])
  else:
   from PIL import Image
   try:
    im=Image.open(p);d=f'Image: {im.width}×{im.height}, {im.mode}'
   except Exception:d='Binary media'
   body.extend([f'*{d}; the exact {b}-byte binary file is retained in the ZIP and fingerprinted above.*',''])
 out.write_text('\n'.join(hdr+body),encoding='utf8')
 return out

def pack():
 fs=files();man=manifest(fs);flat=flatten(fs,man)
 output=ROOT.parent/'WOVEN_CENSUS_BFT_PROOFS_COUNTERPROOFS_EXECUTABLE_2026-11-13.zip'
 with zipfile.ZipFile(output,'w',compression=zipfile.ZIP_DEFLATED,compresslevel=8) as z:
  for p in fs+[man,flat]:z.write(p,arcname=p.relative_to(ROOT).as_posix())
 with zipfile.ZipFile(output) as z:
  assert z.testzip() is None
  record=list(csv.DictReader(z.read('MANIFEST_SHA256.csv').decode().splitlines()))
  assert len(record)==len(fs)
  for r in record:
   assert hashlib.sha256(z.read(r['relative_file'])).hexdigest()==r['sha256'],r['relative_file']
  assert z.read('WOVEN_CENSUS_ALL_SOURCES_FLAT.md').startswith(b'# Woven Census')
 info={'archive':str(output),'archive_sha256':sha(output),'archive_bytes':output.stat().st_size,
       'files_in_archive':len(z.namelist()),'manifest_sha256':sha(man),'manifest_source_entries':len(record),
       'flat_markdown_bytes':flat.stat().st_size,'flat_markdown_sha256':sha(flat),
       'verified_all_manifest_hashes':True,'zip_crc_ok':True}
 (ROOT/'logs/FINAL_PACKAGE_VERIFICATION.json').write_text(json.dumps(info,indent=2))
 print(json.dumps(info,indent=2))
 return info

if __name__=='__main__':pack()
File 47 — src/plot_figures.py
Original byte size: 1539 Original SHA-256: c62f74ff01d0c4a33117b0b638d1639a389bcf6e287812d3a38f0693c891ffb6 Representation: Exact UTF-8 text
from pathlib import Path
import json
import matplotlib.pyplot as plt
from census_math import canonical_rosters,exact_risks
ROOT=Path(__file__).resolve().parents[1];out=ROOT/'figures';out.mkdir(exist_ok=True)
s=list(range(5));cost=[canonical_rosters(4,4,i).min_bad for i in s]
fig,ax=plt.subplots(figsize=(7.3,3.6));ax.plot(s,cost,marker='o',linewidth=2)
ax.set_xticks(s);ax.set_yticks(range(1,6));ax.set_ylim(1,5.2);ax.set_xlabel('Number of identical public keys shared across the two committees')
ax.set_ylabel('Minimum compromised signing identities');ax.set_title('Exact certificate-fork threshold, two 3-of-4 axes')
ax.grid(alpha=.22);fig.tight_layout();fig.savefig(out/'EXACT_KEY_OVERLAP_THRESHOLD.png',dpi=180);plt.close(fig)
K=list(range(0,13));both=[exact_risks(30,k,10,10)['both_unsafe_probability'] for k in K]
either=[exact_risks(30,k,10,10)['either_unsafe_probability'] for k in K]
fig,ax=plt.subplots(figsize=(7.3,3.6));ax.plot(K,both,marker='o',label='Both axes reach fork-feasible corruption')
ax.plot(K,either,marker='s',label='At least one axis reaches it')
ax.set_xlabel('Number of corrupted operators among 30 (fixed uniform-placement model)')
ax.set_ylabel('Exact membership-placement probability');ax.set_ylim(0,1);ax.grid(alpha=.22)
ax.legend(fontsize=8);ax.set_title('Safety barrier versus availability pressure')
fig.tight_layout();fig.savefig(out/'EXACT_MODEL_RISK_CURVES.png',dpi=180);plt.close(fig)
print(json.dumps({'files':[str(x.name) for x in out.glob('*.png')],'values_at_8':[both[8],either[8]]},indent=2))
File 48 — src/produce_release.py
Original byte size: 3350 Original SHA-256: 57781d37868182b4496cdda05a5324f263958a261042c33533bde92f8810bbea Representation: Exact UTF-8 text
from pathlib import Path
import hashlib,sys,json,os,zipfile,csv,subprocess,re
from collections import Counter
ROOT=Path(__file__).resolve().parents[1];out=ROOT/'results'

def sha(path):
    h=hashlib.sha256()
    with open(path,'rb') as f:
        for x in iter(lambda:f.read(1<<20),b''):h.update(x)
    return h.hexdigest()

r23=Path('/mnt/data/WE_COME_APART_V5_2_8_R23_PRINCIPIA_ONE_TOME_2026-11-12_WIP(4).md')
sv3=Path('/mnt/data/WOVEN_LEDGER_V3_FORMAL_PROOFS_ADVERSARIAL_2026-11-12.zip')
assert sha(r23)=='efce8412ca72f7bea6bdc134686161cd016ddc9f80b21b2ce530417362240534'
assert sha(sv3)=='5657a669e5c8bde62a184ff028c0ad3b6527cbce5e69a0ad75d90eba78ae95e1'
s=r23.read_text();span=s[s.index('# Chapter 15: The Central Test'):s.index('# Interlude II:',s.index('# Chapter 15: The Central Test'))]
assert hashlib.sha256(span.encode()).hexdigest()=='b8a662009a2f0a82e944102de69aaa0baeef2ea52426c27a934a93ab6fadc054'
assert sha(ROOT/'source_unchanged/woven_safe_v3.py')=='c74e1f55d99a17e4dbbf48fb79e2009572f32495423e07db32cc55ec0df82474'
assert sha(ROOT/'source_unchanged/woven_policy_v01.py')=='1ba1e94dcb11270c4b81ae65e5f25c19ccfeac3983cb5b7b6c41d2b6ec7ad21d'
pub={'uploaded_R23_sha256':sha(r23),'frozen_ch15_sha256':hashlib.sha256(span.encode()).hexdigest(),
'previous_V3_research_archive_sha256':sha(sv3),'V3_source_unchanged_sha256':sha(ROOT/'source_unchanged/woven_safe_v3.py'),
'geometry_policy_V01_unchanged_sha256':sha(ROOT/'source_unchanged/woven_policy_v01.py'),
'format_scope':'source copied, original source files never written'}
(out/'PROVENANCE.json').write_text(json.dumps(pub,indent=2))
import xml.etree.ElementTree as ET
x=ET.parse(out/'V4_NEW_TESTS_JUNIT.xml').getroot();y=ET.parse(out/'BASELINE_V3_TESTS_JUNIT.xml').getroot()
def stats(x):
 z=x.find('.//testsuite') if x.tag!='testsuite' else x
 return dict(tests=int(z.attrib['tests']),errors=int(z.attrib['errors']),failures=int(z.attrib['failures']),skipped=int(z.attrib['skipped']))
a=stats(x);b=stats(y)
assert a['tests']==224 and b['tests']==57 and sum(v for k,v in a.items() if k not in ('tests',))==0 and sum(v for k,v in b.items() if k not in ('tests',))==0
attack=json.loads((out/'ADVERSARIAL_SUMMARY.json').read_text())
nb=json.loads((out/'NOTEBOOK_EXECUTION.json').read_text())
assert attack['total_attacks']==61 and attack['min_per_group']>=4 and nb['status']=='executed-successfully'
math=json.loads((out/'EXACT_QUORUM_CENSUS.json').read_text())
assert all(q['theoretical_min_bad']==q['independent_exhaustive_result'] for q in math['uniform_overlap'])
execu=json.loads((out/'EXECUTION_SUMMARY.json').read_text())
assert execu['signed_state_transitions']==24
run={'run_date':'2026-11-13','new_suite':a,'original_V3_suite':b,'total_passed_tests':a['tests']+b['tests'],
  'attack_groups':attack['claim_groups'],'attacks':attack['total_attacks'],
  'notebook':nb,'experimental_signed_heights':24,
  'actual_overlimit_fork_evidence_verified':(ROOT/'logs/VERIFY_SIGNED_FORK_EVIDENCE.txt').exists(),
  'theorem':'static certificate safety conditional on identity/key quorum; not a live BFT consensus protocol',
  'disposition':'GO theoretical verification / NO-GO standalone Byzantine consensus deployment',
  'manuscript_status':'untouched', 'source_checksums':pub}
(out/'FINAL_VERIFICATION_SUMMARY.json').write_text(json.dumps(run,indent=2))
print(json.dumps(run,indent=2))
File 49 — src/verify_signed_evidence.py
Original byte size: 2027 Original SHA-256: dfd761ab47b4a5bb46c1f6a6f8db0f24ae40a7a06ed26cbd7cb5f4afd4add006 Representation: Exact UTF-8 text
"""Verify archived raw signatures and two conflicting QCs without any private keys."""
from pathlib import Path
import json
import woven_safe_v3 as V3
ROOT=Path(__file__).resolve().parents[1]

def decode_certificate(obj):
    w=obj['wave']
    wave=V3.Wave(w['network'],w['epoch'],w['height'],w['parent'],tuple(
       V3.Intent(q['network'],q['request_id'],q['expires_at_height'],tuple(V3.Transfer(**t) for t in q['transfers'])) for q in w['intents']))
    return V3.Certificate(wave,tuple(V3.OwnerApproval(**a) for a in obj['approvals']),
         tuple(V3.Vote(**v) for v in obj['warp_votes']),tuple(V3.Vote(**v) for v in obj['weft_votes']))

def verify(path):
    data=json.loads(Path(path).read_text());report={}
    for name,d in data.items():
      pub=d['genesis_public'];g=V3.Genesis(pub['network'],pub['warp_keys'],pub['weft_keys'],pub['owner_keys'],
             {k:V3.Resource(**v) for k,v in pub['resources'].items()},pub['epoch'])
      assert g.hash==d['genesis_hash'],name+' trusted genesis mismatch'
      a=decode_certificate(d['left_certificate']);b=decode_certificate(d['right_certificate'])
      assert V3.check_certificate(g,[],a)
      assert V3.check_certificate(g,[],b)
      assert a.wave.height==b.wave.height and a.wave.parent==b.wave.parent
      assert a.wave.digest()!=b.wave.digest()
      eq=V3.equivocation_evidence(g,[],a,b)
      assert eq==d['signed_double_vote_evidence']
      physical_bad_keys={g.warp_keys[k] for k in eq['warp']}|{g.weft_keys[k] for k in eq['weft']}
      assert len(physical_bad_keys)==d['physical_corrupted_key_count']
      report[name]={'genesis_verified':True,'left_QC_valid':True,'right_QC_valid':True,
                    'different_waves_same_slot':True,'double_signers_per_axis':{x:sorted(eq[x]) for x in eq},
                    'distinct_corrupted_public_keys':len(physical_bad_keys),'security_assumption_violated':True}
    return report

if __name__=='__main__':
 print(json.dumps(verify(ROOT/'results/ACTUAL_SIGNED_FORK_COUNTEREXAMPLES.json'),indent=2))
File 50 — src/weighted_census.py
Original byte size: 2932 Original SHA-256: 661c111284b1f304077fc9ab89fd9d66b9cfbafb14078a667758906bb1df4cab Representation: Exact UTF-8 text
"""Bounded exhaustive weighted-quorum census; analysis-only, not V3 stake voting."""
from dataclasses import dataclass
from itertools import combinations

@dataclass(frozen=True)
class WeightedAxis:
    member_weights:tuple[tuple[str,int],...]
    quorum_weight:int
    def __post_init__(self):
        names=[n for n,w in self.member_weights]
        if len(set(names))!=len(names) or not names:raise ValueError('duplicate/empty members')
        if any(type(n) is not str or not n or type(w) is not int or w<=0 for n,w in self.member_weights):raise ValueError('bad membership weight')
        if type(self.quorum_weight) is not int or not 1<=self.quorum_weight<=self.total_weight:raise ValueError('bad quorum')
    @property
    def total_weight(self):return sum(w for _,w in self.member_weights)
    @property
    def weight_overlap_lower_bound(self):return max(0,2*self.quorum_weight-self.total_weight)
    def quorums(self):
        if len(self.member_weights)>10:raise ValueError('limit 10 weighted members in exact search')
        members=[x for x,_ in self.member_weights];ww=dict(self.member_weights)
        return [frozenset(c) for n in range(1,len(members)+1) for c in combinations(members,n) if sum(ww[k] for k in c)>=self.quorum_weight]
    def minimum_intersection_weight(self):
        quorums=self.quorums();weight=dict(self.member_weights)
        return min(sum(weight[x] for x in a&b) for a in quorums for b in quorums)
    def minimum_intersection_identity_count(self):
        quorums=self.quorums()
        return min(len(a&b) for a in quorums for b in quorums)


def exact_weighted_bicensus_min_compromises(w:WeightedAxis,e:WeightedAxis,cost=None):
    """Exact minimal compromised-operator cost for two conflicting dual QCs."""
    a=w.quorums();b=e.quorums()
    if len(a)**2*len(b)**2>1_000_000:raise ValueError('exhaustive weighted census too large')
    names={n for n,_ in w.member_weights}|{n for n,_ in e.member_weights}
    cc={n:1 for n in names} if cost is None else cost
    if set(cc)!=names or any(type(x) not in (int,float) or x<=0 for x in cc.values()):raise ValueError('invalid compromise costs')
    best=None;witness=None
    for wa in a:
     for wb in a:
      iw=wa&wb
      for ea in b:
       for eb in b:
        bad=iw|(ea&eb);score=sum(cc[x] for x in bad)
        if best is None or score<best:
            best=score;witness={'warp_A':sorted(wa),'warp_B':sorted(wb),'weft_A':sorted(ea),'weft_B':sorted(eb),'compromised_identities':sorted(bad)}
    return {'minimal_compromise_cost':best,'witness':witness,'quorum_pair_cases':len(a)**2*len(b)**2}

if __name__=='__main__':
 import json
 a=WeightedAxis((('big',4),('a',1),('b',1),('c',1)),5)
 print(json.dumps({'weighted_simple_bound':a.weight_overlap_lower_bound,'actual_min_intersection_weight':a.minimum_intersection_weight(),
                   'minimum_compromised_signers':a.minimum_intersection_identity_count()},indent=2))
File 51 — src/woven_census_bridge.py
Original byte size: 10672 Original SHA-256: 7c5a1d44b9288f38e9ced568a7242668ed6ae864aba6236bcbc9c37d1cb97b6a Representation: Exact UTF-8 text
"""V4 Census Bridge: deterministic verification of signed V3 waves + typed geometry.

Research-only application verifier. No network, view changes, true consensus,
production keys, or legal rights claims. Existing V3 and policy V01 remain unchanged.
"""
from __future__ import annotations
from dataclasses import dataclass, asdict
from pathlib import Path
from typing import Sequence
import sys

# Keeps both archived source modules unchanged and importable from this package.
SOURCE=Path(__file__).resolve().parents[1]/'source_unchanged'
if str(SOURCE) not in sys.path:sys.path.insert(0,str(SOURCE))
import woven_safe_v3 as V3
import woven_policy_v01 as G

class BridgeError(ValueError):pass

DOMAIN='WOVEN_CENSUS_BRIDGE_V4_EXPERIMENTAL'

@dataclass(frozen=True)
class GeometryReceipt:
    wave_hash:str
    proposal:G.Proposal
    policy_approvals:tuple[G.Approval,...]
    previous_state_root:str
    new_state_root:str
    def __post_init__(self):
        if type(self.policy_approvals) is not tuple:raise BridgeError('approvals must be immutable tuple')
        if type(self.proposal) is not G.Proposal:raise BridgeError('proposal type')

@dataclass(frozen=True)
class CertifiedBundle:
    certificate:V3.Certificate
    receipt:GeometryReceipt


def combined_root(genesis:V3.Genesis, resource_state:dict,seen_requests:set, geo_state:G.State, head_hash:str):
    if geo_state.network!=genesis.network:raise BridgeError('network mismatch')
    resources={k:asdict(v) for k,v in sorted(resource_state.items())}
    return V3.sha(DOMAIN,{'genesis':genesis.hash,'head':head_hash,
          'resources':resources,'seen':sorted(seen_requests),'geometry_hash':geo_state.hash(),
          'geometry_policy_schema':G.DOMAIN,'bridge_protocol':DOMAIN})


def affected_resources(proposal:G.Proposal)->set[str]:
    touched={m.thread_id for m in proposal.moves}
    for x in proposal.crossing_changes:touched.update((x.warp,x.weft))
    for x in proposal.gap_changes:
        for gap in [x.expected,x.new]:
            if gap is not None:touched.update((gap.a,gap.b))
    return touched


def verify_application_step(genesis, prev_resources,prev_seen, prev_head, previous_geometry,
                            wave:V3.Wave,owner_approvals:tuple[V3.OwnerApproval,...],receipt:GeometryReceipt):
    if previous_geometry.network!=genesis.network or previous_geometry.height+1!=wave.height:
        raise BridgeError('geometry / ledger height mismatch')
    if wave.parent!=prev_head or wave.epoch!=genesis.epoch or wave.network!=genesis.network:
        raise BridgeError('wave does not follow head')
    if type(wave.intents) is not tuple or len(wave.intents)!=1:
        raise BridgeError('bridge accepts exactly one geometry intent per wave')
    it=wave.intents[0];p=receipt.proposal
    if type(it.expires_at_height) is not int or it.expires_at_height<wave.height:
        raise BridgeError('invalid expiry type/range')
    if it.request_id!=G.anchor_request_id(p) or p.network!=wave.network:
        raise BridgeError('proposal hash not anchored into validator signed wave')
    if receipt.wave_hash!=wave.digest():raise BridgeError('receipt wave digest mismatch')
    if receipt.previous_state_root!=combined_root(genesis,prev_resources,prev_seen,previous_geometry,prev_head):
        raise BridgeError('receipt previous composite state mismatch')
    geom_threads={t.id:t for t in previous_geometry.threads}
    if set(geom_threads)!=set(prev_resources):raise BridgeError('resource/geometry population mismatch')
    if any(geom_threads[t].owner!=r.owner for t,r in prev_resources.items()):
        raise BridgeError('resource ownership mismatch between interpreters')
    changed=affected_resources(p)
    if not changed or changed!=set(t.resource for t in it.transfers) or len(changed)!=len(it.transfers):
        raise BridgeError('all geometry dependencies must be touched in V3 resource census')
    for t in it.transfers:
        r=prev_resources.get(t.resource)
        if r is None or t.from_owner!=r.owner or t.to_owner!=r.owner or t.expected_version!=r.version:
            raise BridgeError('V4 bridge currently requires exact owner-preserving resource touch')
    try:
        postgeo=G.apply(previous_geometry,p,receipt.policy_approvals,dict(genesis.owner_keys))
        postres,postseen=V3._apply_wave(wave,owner_approvals,genesis,prev_resources,prev_seen)
    except (G.PolicyError,V3.InvalidMove,ValueError,TypeError) as e:
        raise BridgeError('policy or resource execution rejected: '+str(e)) from e
    if postgeo.height!=wave.height:raise BridgeError('invalid new height')
    actual=combined_root(genesis,postres,postseen,postgeo,wave.digest())
    if actual!=receipt.new_state_root:raise BridgeError('receipt post-state root incorrect')
    return postres,postseen,postgeo,actual


class CensusLedger:
    """Replicated deterministic verifier, not a validator transport or round protocol."""
    def __init__(self,genesis:V3.Genesis,initial_geometry:G.State):
        if initial_geometry.height!=0 or initial_geometry.network!=genesis.network:raise BridgeError('bad geometry genesis')
        if set(t.id for t in initial_geometry.threads)!=set(genesis.resources):raise BridgeError('geometry vs V3 genesis resources')
        if any(t.owner!=genesis.resources[t.id].owner for t in initial_geometry.threads):raise BridgeError('ownership mismatch at genesis')
        if any(t.version!=genesis.resources[t.id].version for t in initial_geometry.threads):raise BridgeError('version mismatch at genesis')
        if initial_geometry.used_requests:raise BridgeError('nonempty genesis geometry replay list')
        self.genesis=genesis
        self.initial_geometry=initial_geometry
        self.bundles:list[CertifiedBundle]=[]
        self.audit()

    def audit(self,bundles:Sequence[CertifiedBundle]|None=None):
        records=self.bundles if bundles is None else bundles
        resources=dict(self.genesis.resources);seen=set();head=self.genesis.hash;geo=self.initial_geometry
        prefix=[]
        for i,bundle in enumerate(records,1):
            c=bundle.certificate;receipt=bundle.receipt
            if c.wave.height!=i:raise BridgeError('nonconsecutive height')
            try:V3.check_certificate(self.genesis,prefix,c)
            except (V3.InvalidCertificate,V3.InvalidMove) as e:raise BridgeError('V3 certificate invalid: '+str(e)) from e
            resources,seen,geo,root=verify_application_step(self.genesis,resources,seen,head,geo,c.wave,c.approvals,receipt)
            head=c.wave.digest();prefix.append(c)
        return {'height':len(records),'head':head,'root':combined_root(self.genesis,resources,seen,geo,head),
                'resources':resources,'seen_requests':seen,'geometry':geo,
                'certificate_hashes':[c.wave.digest() for c in prefix]}

    def append(self,b:CertifiedBundle):
        self.audit([*self.bundles,b])
        self.bundles.append(b)
        return self.audit()

    def prepare(self,proposal:G.Proposal,policy_approvals:tuple[G.Approval,...],owner_private_keys:dict):
        """Deterministically construct an unsigned wave/receipt; testing only."""
        state=self.audit();h=state['height']+1
        changed=affected_resources(proposal)
        if not changed:raise BridgeError('no affected geometry resource')
        try:postgeo=G.apply(state['geometry'],proposal,policy_approvals,dict(self.genesis.owner_keys))
        except G.PolicyError as e:raise BridgeError(str(e)) from e
        operations=tuple(V3.Transfer(t,state['resources'][t].owner,state['resources'][t].owner,state['resources'][t].version) for t in sorted(changed))
        it=V3.Intent(self.genesis.network,G.anchor_request_id(proposal),h,operations)
        wave=V3.Wave(self.genesis.network,self.genesis.epoch,h,state['head'],(it,))
        owners=sorted({state['resources'][t].owner for t in changed})
        approvals=tuple(V3.approve_intent(self.genesis,it,who,owner_private_keys[who]) for who in owners)
        postres,postseen=V3._apply_wave(wave,approvals,self.genesis,state['resources'],state['seen_requests'])
        pre=state['root'];post=combined_root(self.genesis,postres,postseen,postgeo,wave.digest())
        receipt=GeometryReceipt(wave.digest(),proposal,policy_approvals,pre,post)
        verify_application_step(self.genesis,state['resources'],state['seen_requests'],state['head'],state['geometry'],wave,approvals,receipt)
        return wave,approvals,receipt


def sign_and_certify(ledger:CensusLedger,wave,owner_approvals,receipt,
                 warp_signers:Sequence[V3.HonestSigner],weft_signers:Sequence[V3.HonestSigner]):
    """Test-only synchronous signing harness. It does NOT guarantee all signatures arrive."""
    st=ledger.audit()
    verify_application_step(ledger.genesis,st['resources'],st['seen_requests'],st['head'],st['geometry'],wave,owner_approvals,receipt)
    c=V3.make_cert(ledger.genesis,[b.certificate for b in ledger.bundles],wave,owner_approvals,warp_signers,weft_signers)
    bundle=CertifiedBundle(c,receipt)
    ledger.audit([*ledger.bundles,bundle])
    return bundle


def build_demo_bridge(tmp_dir):
    """Test fixtures: weak test keys and local SQLite; NEVER use as production keys."""
    root=Path(tmp_dir);root.mkdir(exist_ok=True,parents=True)
    genesis,wp,ep,owners=V3.build_demo_genesis()
    geometry=G.State(genesis.network,0,(
       G.Thread('red','warp','alice',G.Coordinate(0,0)),
       G.Thread('blue','weft','bob',G.Coordinate(1,0)),
       G.Thread('green','warp','carol',G.Coordinate(2,0)),
       G.Thread('gold','weft','alice',G.Coordinate(3,0))),
       (G.Crossing('red','blue','CROSS_WITNESS','dave'),),
       (G.Gap('red_blue','red','blue',1,5),))
    ledger=CensusLedger(genesis,geometry)
    warps=[V3.HonestSigner(genesis,k,'warp',wp[k],root/f'vote_w_{k}.sqlite') for k in list(wp)[:3]]
    wefts=[V3.HonestSigner(genesis,k,'weft',ep[k],root/f'vote_e_{k}.sqlite') for k in list(ep)[:3]]
    return ledger,warps,wefts,owners

if __name__=='__main__':
 import tempfile,json
 with tempfile.TemporaryDirectory() as t:
    l,ws,es,k=build_demo_bridge(t)
    old=l.initial_geometry
    proposal=G.Proposal(l.genesis.network,'demo-geometry-001',0,old.hash(),(G.Move('red',0,G.Coordinate(0,0),G.Coordinate(0,1)),))
    gs=tuple(G.sign_proposal(proposal,who,k[who]) for who in ('alice','dave'))
    wave,ap,receipt=l.prepare(proposal,gs,k)
    result=l.append(sign_and_certify(l,wave,ap,receipt,ws,es))
    print(json.dumps({'height':result['height'],'head':result['head'],'composite_root':result['root'],
           'geometry_root':result['geometry'].hash(),'red_resource_version':result['resources']['red'].version},indent=2))
File 52 — tests/conftest.py
Original byte size: 171 Original SHA-256: 68adc4ab11a2f36af618c740fa4ff26b9a22613a5cc4fdeb6518767161b8d7b6 Representation: Exact UTF-8 text
from pathlib import Path
import sys
R=Path(__file__).resolve().parents[1]
for p in (R/'src',R/'source_unchanged'):
    if str(p) not in sys.path:sys.path.insert(0,str(p))
File 53 — tests/test_bridge.py
Original byte size: 9035 Original SHA-256: 4d097f02f2dabbdeda35508b63ef1486d322615c3ea05e85dd0005f583fd8025 Representation: Exact UTF-8 text
import pytest, tempfile
from dataclasses import replace
import woven_safe_v3 as V3
import woven_policy_v01 as G
from woven_census_bridge import (build_demo_bridge,CensusLedger,BridgeError,GeometryReceipt,CertifiedBundle,sign_and_certify,
                                  verify_application_step,combined_root)

@pytest.fixture
def env(tmp_path):
    return build_demo_bridge(tmp_path)


def move_red(ledger,owners,at=0,request='r1',to=G.Coordinate(0,1),signers=('alice','dave')):
    state=ledger.audit();t=next(t for t in state['geometry'].threads if t.id=='red')
    p=G.Proposal(ledger.genesis.network,request,state['height'],state['geometry'].hash(),
                   (G.Move('red',t.version,t.coord,to),))
    ap=tuple(G.sign_proposal(p,x,owners[x]) for x in signers)
    return p,ap


def certify_move(env,request='r1',dest=G.Coordinate(0,1)):
    ledger,w,e,keys=env
    p,ap=move_red(ledger,keys,request=request,to=dest)
    wave,owners,receipt=ledger.prepare(p,ap,keys)
    bundle=sign_and_certify(ledger,wave,owners,receipt,w,e)
    ledger.append(bundle)
    return ledger,bundle


def test_first_geometry_wave_commits(env):
    l,b=certify_move(env)
    assert l.audit()['height']==1
    assert l.audit()['resources']['red'].version==1
    assert next(t for t in l.audit()['geometry'].threads if t.id=='red').coord==G.Coordinate(0,1)


def test_multiple_heights_preserve_linked_roots(env):
    l,_=certify_move(env)
    p,ap=move_red(l,env[3],request='r2',to=G.Coordinate(0,2))
    wave,owner,receipt=l.prepare(p,ap,env[3]);bundle=sign_and_certify(l,wave,owner,receipt,env[1],env[2]);l.append(bundle)
    assert l.audit()['height']==2
    assert l.audit()['resources']['red'].version==2
    assert l.audit()['geometry'].hash()!=l.initial_geometry.hash()


def test_tamper_after_valid_cert_changes_receipt_and_is_rejected(env):
    l,b=certify_move(env)
    malicious=replace(b.receipt,new_state_root='0'*64)
    with pytest.raises(BridgeError,match='post-state root'):
        l.audit([CertifiedBundle(b.certificate,malicious)])


def test_missing_receipt_rejected(env):
    l,b=certify_move(env)
    with pytest.raises((BridgeError,AttributeError,TypeError)):
        l.audit([CertifiedBundle(b.certificate,None)])


def test_swapped_policy_sidecar_rejected(env):
    l,b=certify_move(env)
    p=replace(b.receipt.proposal,request_id='changed')
    with pytest.raises(BridgeError,match='proposal hash not anchored'):
        l.audit([CertifiedBundle(b.certificate,replace(b.receipt,proposal=p))])


def test_tamper_cert_parent_breaks_signature(env):
    l,b=certify_move(env)
    evilwave=replace(b.certificate.wave,parent='1'*64)
    evcert=replace(b.certificate,wave=evilwave)
    with pytest.raises(BridgeError):l.audit([CertifiedBundle(evcert,b.receipt)])


def test_wrong_policy_approval_rejected_early(env):
    l,w,e,k=env
    p,ap=move_red(l,k,signers=('alice',))
    with pytest.raises(BridgeError,match='missing or extraneous'):
        l.prepare(p,ap,k)


def test_unauthorized_owner_rejected(env):
    l,w,e,k=env
    p,ap=move_red(l,k,signers=('bob','dave'))
    with pytest.raises(BridgeError,match='missing or extraneous'):
        l.prepare(p,ap,k)


def test_unauthenticated_policy_sig_rejected(env):
    l,w,e,k=env
    p,ap=move_red(l,k)
    wrong=replace(ap[0],signature='00'*64)
    with pytest.raises(BridgeError,match='invalid signature'):
        l.prepare(p,(wrong,ap[1]),k)


def test_outside_gap_rejected(env):
    l,w,e,k=env
    p,ap=move_red(l,k,to=G.Coordinate(100,100))
    with pytest.raises(BridgeError,match='gap contract violation'):
        l.prepare(p,ap,k)


def test_occupied_coordinate_rejected(env):
    l,w,e,k=env
    p,ap=move_red(l,k,to=G.Coordinate(1,0))
    with pytest.raises(BridgeError,match='coordinate occupancy collision'):
        l.prepare(p,ap,k)


def test_replay_request_blocked_by_geometry_and_v3(env):
    l,_=certify_move(env)
    # State can never reuse an already observed request identifier.
    p,ap=move_red(l,env[3],request='r1',to=G.Coordinate(0,2))
    with pytest.raises(BridgeError,match='request replay'):
        l.prepare(p,ap,env[3])


def test_pinned_genesis_derived_root(env):
    l,w,e,k=env
    s=l.audit()
    assert s['root']==combined_root(l.genesis,dict(l.genesis.resources),set(),l.initial_geometry,l.genesis.hash)


def test_owner_mapping_mismatch_rejected(env):
    l,w,e,k=env
    old=l.initial_geometry
    badgeo=replace(old,threads=tuple(replace(t,owner='bob') if t.id=='red' else t for t in old.threads))
    with pytest.raises(BridgeError,match='ownership mismatch'):
        CensusLedger(l.genesis,badgeo)


def test_crossing_contract_change_requires_both_owners_and_old_witness(env):
    l,w,e,k=env
    p=G.Proposal(l.genesis.network,'unbind-01',0,l.initial_geometry.hash(),(),
          (G.CrossingChange('red','blue','CROSS_WITNESS','UNBOUND'),))
    a=tuple(G.sign_proposal(p,name,k[name]) for name in ('alice','bob','dave'))
    wave,own,receipt=l.prepare(p,a,k)
    assert {t.resource for t in wave.intents[0].transfers}=={'red','blue'}
    bundle=sign_and_certify(l,wave,own,receipt,w,e)
    l.append(bundle)
    assert l.audit()['height']==1
    assert l.audit()['geometry'].crossings[0].mode=='UNBOUND'
    assert l.audit()['resources']['red'].version==1
    assert l.audit()['resources']['blue'].version==1


def test_crossing_change_without_endpoint_owner_fails(env):
    l,w,e,k=env
    p=G.Proposal(l.genesis.network,'unbind',0,l.initial_geometry.hash(),(),
          (G.CrossingChange('red','blue','CROSS_WITNESS','UNBOUND'),))
    a=tuple(G.sign_proposal(p,name,k[name]) for name in ('alice','dave'))
    with pytest.raises(BridgeError,match='missing or extraneous'):
        l.prepare(p,a,k)


def test_added_gap_claim_requires_both_owners(env):
    l,w,e,k=env
    p=G.Proposal(l.genesis.network,'tighten',0,l.initial_geometry.hash(),(),(),
          (G.GapChange('red_blue',l.initial_geometry.gaps[0],G.Gap('red_blue','red','blue',1,2)),))
    a=tuple(G.sign_proposal(p,name,k[name]) for name in ('alice','bob'))
    wave,own,receipt=l.prepare(p,a,k);b=sign_and_certify(l,wave,own,receipt,w,e);l.append(b)
    assert l.audit()['height']==1
    assert l.audit()['geometry'].gaps[0].maximum==2


def test_geometry_move_under_old_cross_witness_requires_witness(env):
    l,w,e,k=env
    p,ap=move_red(l,k,signers=('alice','bob'))
    with pytest.raises(BridgeError):l.prepare(p,ap,k)


def test_old_replay_receipt_again_after_height1_fails(env):
    l,b=certify_move(env)
    with pytest.raises(BridgeError,match='nonconsecutive'):
        l.audit([*l.bundles,b])


def test_duplicate_approval_rejected(env):
    l,w,e,k=env
    p,ap=move_red(l,k)
    with pytest.raises(BridgeError,match='duplicate signature'):
        l.prepare(p,(ap[0],ap[0],ap[1]),k)


def test_no_resource_touch_skipped_rejected(env):
    l,w,e,k=env
    p,ap=move_red(l,k)
    wave,approvals,receipt=l.prepare(p,ap,k)
    fakeit=replace(wave.intents[0],transfers=())
    badwave=replace(wave,intents=(fakeit,))
    with pytest.raises(BridgeError):
        verify_application_step(l.genesis,dict(l.genesis.resources),set(),l.genesis.hash,l.initial_geometry,badwave,approvals,receipt)


def test_owner_transfer_not_supported_by_bridge(env):
    l,w,e,k=env
    p,ap=move_red(l,k)
    wave,approvals,receipt=l.prepare(p,ap,k)
    old=wave.intents[0];tr=old.transfers[0];bad=replace(tr,to_owner='bob');intent=replace(old,transfers=(bad,))
    wave=replace(wave,intents=(intent,))
    with pytest.raises(BridgeError,match='owner-preserving'):
        verify_application_step(l.genesis,dict(l.genesis.resources),set(),l.genesis.hash,l.initial_geometry,wave,approvals,replace(receipt,wave_hash=wave.digest()))


def test_policy_only_claim_does_not_skip_v3_signatures(env):
    l,w,e,k=env
    p,ap=move_red(l,k)
    wave,own,receipt=l.prepare(p,ap,k)
    c=V3.Certificate(wave,own,(),())
    with pytest.raises(BridgeError,match='certificate invalid'):
        l.append(CertifiedBundle(c,receipt))


def test_owner_v3_signature_dropped_with_valid_geometry_rejected(env):
    l,w,e,k=env
    p,ap=move_red(l,k);wave,own,receipt=l.prepare(p,ap,k)
    c=V3.Certificate(wave,(),(),())
    with pytest.raises(BridgeError,match='certificate invalid'):
        l.append(CertifiedBundle(c,receipt))


def test_geometry_key_not_in_roster_rejected(env):
    l,w,e,k=env
    p,ap=move_red(l,k)
    ap2=replace(ap[0],signer='intruder')
    with pytest.raises(BridgeError,match='unrecognized'):
        l.prepare(p,(ap2,ap[1]),k)


def test_genesis_version_mismatch_fails(env):
    l,w,e,k=env
    bad=replace(l.initial_geometry,threads=tuple(replace(t,version=2) if t.id=='red' else t for t in l.initial_geometry.threads))
    with pytest.raises(BridgeError,match='version mismatch'):
        CensusLedger(l.genesis,bad)


def test_genesis_replay_list_nonempty_rejected(env):
    l,w,e,k=env
    bad=replace(l.initial_geometry,used_requests=('preloaded',))
    with pytest.raises(BridgeError,match='nonempty genesis'):
        CensusLedger(l.genesis,bad)
File 54 — tests/test_byzantine_counterexamples.py
Original byte size: 9219 Original SHA-256: a3fe52a86254f6dbfe111acc01448a61301ec6f0726bc63cae565252741b28eb Representation: Exact UTF-8 text
from pathlib import Path
from itertools import combinations
import pytest
from dataclasses import replace
import woven_safe_v3 as V3
from census_math import canonical_rosters


def conflicting_waves(genesis,owners):
    def item(to,tag):
        intent=V3.Intent(genesis.network,'owner-approved-'+tag,1,(V3.Transfer('red','alice',to,0),))
        wave=V3.Wave(genesis.network,genesis.epoch,1,genesis.hash,(intent,))
        approvals=(V3.approve_intent(genesis,intent,'alice',owners['alice']),)
        return wave,approvals
    return item('bob','A'),item('carol','B')


def badvote(genesis,axis,who,private,wave):
    return V3.Vote(axis,who,wave.digest(),private.sign(V3.vote_message(wave.network,axis,wave.epoch,wave.height,wave.digest())).hex())


def hsign(genesis,axis,who,private,path,wave,approvals):
    return V3.HonestSigner(genesis,who,axis,private,path).vote(wave,approvals,[])


def forge_over_limit(tmp_path,shared=0):
    genesis,wp,ep,owners=V3.build_demo_genesis(shared=shared)
    (a,pa),(b,pb)=conflicting_waves(genesis,owners)
    def cert(wave,approval,which):
        ws=[badvote(genesis,'warp',name,wp[name],wave) for name in ['w0','w1']]
        es=[badvote(genesis,'weft',name,ep[name],wave) for name in ['e0','e1']]
        wname='w2' if which=='A' else 'w3';ename='e2' if which=='A' else 'e3'
        ws.append(hsign(genesis,'warp',wname,wp[wname],tmp_path/(wname+'.db'),wave,approval))
        es.append(hsign(genesis,'weft',ename,ep[ename],tmp_path/(ename+'.db'),wave,approval))
        c=V3.Certificate(wave,approval,tuple(ws),tuple(es))
        assert V3.check_certificate(genesis,[],c)
        return c
    left=cert(a,pa,'A');right=cert(b,pb,'B')
    assert left.wave.digest()!=right.wave.digest()
    eq=V3.equivocation_evidence(genesis,[],left,right)
    return genesis,left,right,eq


def test_overlimit_fork_exists_both_axes_disjoint(tmp_path):
    g,a,b,ev=forge_over_limit(tmp_path,shared=0)
    assert set(ev['warp'])=={'w0','w1'}
    assert set(ev['weft'])=={'e0','e1'}
    assert g.overlap()==0


def test_overlimit_fork_exists_shared_operators(tmp_path):
    g,a,b,ev=forge_over_limit(tmp_path,shared=2)
    assert g.overlap()==2
    assert {g.warp_keys[k] for k in ev['warp']}=={g.weft_keys[k] for k in ev['weft']}
    assert len({g.warp_keys[k] for k in ev['warp']}|{g.weft_keys[k] for k in ev['weft']})==2


def test_only_one_bad_cannot_form_both_qcs(tmp_path):
    g,wp,ep,owners=V3.build_demo_genesis()
    (a,pa),(b,pb)=conflicting_waves(g,owners)
    signed=[]
    for axis,priv,prefix in [('warp',wp,'w'),('weft',ep,'e')]:
        h2=hsign(g,axis,prefix+'2',priv[prefix+'2'],tmp_path/(axis+'2.db'),a,pa)
        h3=hsign(g,axis,prefix+'3',priv[prefix+'3'],tmp_path/(axis+'3.db'),b,pb)
        byza=badvote(g,axis,prefix+'0',priv[prefix+'0'],a)
        byzb=badvote(g,axis,prefix+'0',priv[prefix+'0'],b)
        # With one bad key, each certificate has at most two votes, below quorum=3.
        with pytest.raises(V3.InvalidCertificate):
            V3._check_votes(axis,(byza,h2),a,g)
        with pytest.raises(V3.InvalidCertificate):
            V3._check_votes(axis,(byzb,h3),b,g)
        with pytest.raises(V3.DoubleVote):
            hsign(g,axis,prefix+'2',priv[prefix+'2'],tmp_path/(axis+'2.db'),b,pb)
        signed.append(axis)
    assert signed==['warp','weft']


def test_honest_split_votes_stall_without_byzantines(tmp_path):
    g,wp,ep,owners=V3.build_demo_genesis()
    (a,pa),(b,pb)=conflicting_waves(g,owners)
    for axis,priv,prefix in [('warp',wp,'w'),('weft',ep,'e')]:
        vote_a=[hsign(g,axis,prefix+str(j),priv[prefix+str(j)],tmp_path/f'{axis}{j}.db',a,pa) for j in (0,1)]
        vote_b=[hsign(g,axis,prefix+str(j),priv[prefix+str(j)],tmp_path/f'{axis}{j}.db',b,pb) for j in (2,3)]
        with pytest.raises(V3.InvalidCertificate):V3._check_votes(axis,vote_a,a,g)
        with pytest.raises(V3.InvalidCertificate):V3._check_votes(axis,vote_b,b,g)
        # All four honestly signed once. New view is not implemented; cannot switch this height.
        for j in range(4):
            other=b if j<2 else a;approval=pb if j<2 else pa
            with pytest.raises(V3.DoubleVote):
                hsign(g,axis,prefix+str(j),priv[prefix+str(j)],tmp_path/f'{axis}{j}.db',other,approval)


def test_two_honest_committees_with_disjoint_roster_dont_share_validators():
    c=canonical_rosters(4,4,0)
    assert c.shared==0 and c.dw==2 and c.de==2
    assert c.min_bad==4


def test_one_axis_breach_still_fork_barrier():
    c=canonical_rosters(4,4,0)
    assert c.vote_safety_guarantee(c.warp)


def test_double_voting_is_provable_signed_equivocation(tmp_path):
    genesis,left,right,ev=forge_over_limit(tmp_path,shared=0)
    for axis in ('warp','weft'):
        for ident,proof in ev[axis].items():
            assert proof['left']['wave_hash']!=proof['right']['wave_hash']
            for side in ('left','right'):
                d=proof[side]
                wave=left.wave if side=='left' else right.wave
                assert V3.crypto_verify(genesis.committee(axis)[ident],
                   V3.vote_message(genesis.network,axis,wave.epoch,wave.height,wave.digest()),d['signature'])


def test_foreign_genesis_does_not_accept_signatures(tmp_path):
    g,wp,ep,owners=V3.build_demo_genesis()
    (a,pa),_=conflicting_waves(g,owners)
    w=[hsign(g,'warp','w'+str(i),wp['w'+str(i)],tmp_path/f'w{i}.db',a,pa) for i in range(3)]
    e=[hsign(g,'weft','e'+str(i),ep['e'+str(i)],tmp_path/f'e{i}.db',a,pa) for i in range(3)]
    cert=V3.Certificate(a,pa,tuple(w),tuple(e))
    assert V3.check_certificate(g,[],cert)
    fake_g=V3.Genesis('another-network',dict(g.warp_keys),dict(g.weft_keys),dict(g.owner_keys),dict(g.resources))
    with pytest.raises((V3.InvalidCertificate,V3.InvalidMove)):
        V3.check_certificate(fake_g,[],cert)


def test_cross_axis_replay_of_vote_forbidden(tmp_path):
    g,wp,ep,owners=V3.build_demo_genesis(shared=4)
    (a,pa),_=conflicting_waves(g,owners)
    w=hsign(g,'warp','w0',wp['w0'],tmp_path/'w0.db',a,pa)
    with pytest.raises(V3.InvalidCertificate):V3._check_votes('weft',(w,),a,g)


def test_height_replay_signature_domain(tmp_path):
    g,wp,ep,owners=V3.build_demo_genesis()
    (a,pa),_=conflicting_waves(g,owners)
    vote=hsign(g,'warp','w0',wp['w0'],tmp_path/'w0.db',a,pa)
    altered=replace(a,height=2)
    fake=replace(vote,wave_hash=altered.digest())
    assert not V3.crypto_verify(g.warp_keys['w0'],V3.vote_message(g.network,'warp',0,2,altered.digest()),vote.signature)
    with pytest.raises(V3.InvalidCertificate):V3._check_votes('warp',(fake,),altered,g)


def test_same_validator_db_reboot_does_not_double_sign(tmp_path):
    g,wp,ep,owners=V3.build_demo_genesis()
    (a,pa),(b,pb)=conflicting_waves(g,owners)
    v=V3.HonestSigner(g,'w0','warp',wp['w0'],tmp_path/'persist.db')
    v.vote(a,pa,[])
    reboot=V3.HonestSigner(g,'w0','warp',wp['w0'],tmp_path/'persist.db')
    with pytest.raises(V3.DoubleVote):reboot.vote(b,pb,[])


def test_db_rollback_can_double_sign_demonstration(tmp_path):
    g,wp,ep,owners=V3.build_demo_genesis()
    (a,pa),(b,pb)=conflicting_waves(g,owners)
    p=tmp_path/'rollback.db'
    v=V3.HonestSigner(g,'w0','warp',wp['w0'],p)
    left=v.vote(a,pa,[])
    # Simulate loss of all persistent state, including WAL/shm, by starting with a new path.
    restarted=V3.HonestSigner(g,'w0','warp',wp['w0'],tmp_path/'lost.db')
    right=restarted.vote(b,pb,[])
    assert left.wave_hash!=right.wave_hash
    assert V3.crypto_verify(g.warp_keys['w0'],V3.vote_message(g.network,'warp',0,1,a.digest()),left.signature)
    assert V3.crypto_verify(g.warp_keys['w0'],V3.vote_message(g.network,'warp',0,1,b.digest()),right.signature)


def test_byzantine_all_genesis_is_not_a_trustworthy_census(tmp_path):
    g,wp,ep,owners=V3.build_demo_genesis()
    (a,pa),(b,pb)=conflicting_waves(g,owners)
    # Whoever selected all roster keys can sign all apparent votes. Verification only
    # proves possession of the pinned private keys, not decentralized governance.
    for wave,ap in ((a,pa),(b,pb)):
        W=tuple(badvote(g,'warp',name,wp[name],wave) for name in wp)
        E=tuple(badvote(g,'weft',name,ep[name],wave) for name in ep)
        assert V3.check_certificate(g,[],V3.Certificate(wave,ap,W,E))


def test_invalid_qc_two_votes_fails_even_if_signed(tmp_path):
    g,wp,ep,owners=V3.build_demo_genesis()
    (a,pa),_=conflicting_waves(g,owners)
    W=tuple(hsign(g,'warp','w'+str(i),wp['w'+str(i)],tmp_path/f'W{i}.db',a,pa) for i in range(2))
    E=tuple(hsign(g,'weft','e'+str(i),ep['e'+str(i)],tmp_path/f'E{i}.db',a,pa) for i in range(2))
    with pytest.raises(V3.InvalidCertificate):V3.check_certificate(g,[],V3.Certificate(a,pa,W,E))


def test_proposer_pause_without_votes_can_recover_one_honest_round(tmp_path):
    g,wp,ep,owners=V3.build_demo_genesis()
    (a,pa),_=conflicting_waves(g,owners)
    # Silent leader never collected votes; external honest proposer can collect quorum.
    W=tuple(hsign(g,'warp','w'+str(i),wp['w'+str(i)],tmp_path/f'W{i}.db',a,pa) for i in range(3))
    E=tuple(hsign(g,'weft','e'+str(i),ep['e'+str(i)],tmp_path/f'E{i}.db',a,pa) for i in range(3))
    assert V3.check_certificate(g,[],V3.Certificate(a,pa,W,E))
File 55 — tests/test_census_math.py
Original byte size: 3603 Original SHA-256: e5cfea4b3e8ba2012ee01f56e0cb901bae590110b32adafff06ba37fcce07fd1 Representation: Exact UTF-8 text
import pytest
from fractions import Fraction
from itertools import combinations
from census_math import canonical_rosters,exact_risks,multivariate_hypergeom,CommitteeCensus,enumerate_corrupt_positions

@pytest.mark.parametrize('n',[3,4,5,6])
@pytest.mark.parametrize('s',[0,1,2,3])
def test_exact_min_attack_matches_enumeration(n,s):
    if s<=n:
        c=canonical_rosters(n,n,s)
        assert c.min_bad==c.verified_min_bad()

@pytest.mark.parametrize('n',[4,5,6])
def test_full_identical_committee_cost(n):
    c=canonical_rosters(n,n,n)
    assert c.min_bad==c.dw==c.de

@pytest.mark.parametrize('nw,ne,s',[ (4,4,0),(4,4,1),(4,4,2),(4,4,3),(4,4,4),
                                     (4,5,0),(5,4,2),(5,6,4)])
def test_mixed_size_min_cost(nw,ne,s):
    c=canonical_rosters(nw,ne,s)
    assert c.min_bad==c.verified_min_bad()

@pytest.mark.parametrize('n',[4,5,6])
def test_quorum_bad_identity_threshold_tight(n):
    c=canonical_rosters(n,n,0)
    a=enumerate_corrupt_positions(c)
    assert all(x['fork_feasible_membership_assignments']==0 for x in a if x['bad_identities']<c.min_bad)
    assert any(x['fork_feasible_membership_assignments']>0 for x in a if x['bad_identities']==c.min_bad)

@pytest.mark.parametrize('n,s',[ (4,0),(4,2),(4,4),(5,0),(5,3)])
def test_corruption_monotone(n,s):
    arr=enumerate_corrupt_positions(canonical_rosters(n,n,s))
    assert all(0<=z['fork_feasible_membership_assignments']<=z['total_assignments'] for z in arr)
    rates=[z['fork_feasible_membership_assignments']/z['total_assignments'] for z in arr]
    assert all(rates[i]<=rates[i+1] for i in range(len(rates)-1))

@pytest.mark.parametrize('N,K,nw,ne',[(30,8,10,10),(12,5,4,4),(16,7,6,6),(8,2,4,4),(10,0,4,4)])
def test_multivariate_distribution_exact(N,K,nw,ne):
    v=multivariate_hypergeom(N,K,nw,ne)
    assert sum(v.values(),Fraction())==1
    assert all(p>=0 for p in v.values())


def test_archived_example_exact_values():
    a=exact_risks(30,8,10,10)
    assert a['both_unsafe_fraction']=='196/26013'
    assert a['either_unsafe_fraction']=='302/667'
    assert a['both_available_under_silent_faults_fraction']=='365/667'
    assert abs(a['both_unsafe_probability']-0.007534694191365855)<1e-15


def test_both_axes_availability_different_from_safety():
    c=canonical_rosters(4,4,0)
    bad=frozenset({'x0','x1'})
    assert c.vote_safety_guarantee(bad)
    assert not c.guaranteed_ability_to_form_quorum(bad)


def test_overlap_can_reduce_fork_cost_without_changing_quorum_size():
    c0=canonical_rosters(4,4,0);c4=canonical_rosters(4,4,4)
    assert c0.min_bad==4 and c4.min_bad==2
    assert c0.qw==c4.qw==3


def test_improper_quorum_no_intersection():
    c=CommitteeCensus(frozenset('abcd'),frozenset('wxyz'),2,2)
    assert not c.quorum_intersecting
    assert c.min_bad==0

@pytest.mark.parametrize('kwargs', [dict(nw=0,ne=4,shared=0),dict(nw=4,ne=4,shared=5),dict(nw=True,ne=4,shared=0)])
def test_roster_shape_invalid(kwargs):
    with pytest.raises(ValueError):canonical_rosters(**kwargs)

@pytest.mark.parametrize('N,K,nw,ne',[(5,7,2,2),(5,0,3,3),(10,True,4,4)])
def test_invalid_population(N,K,nw,ne):
    with pytest.raises(ValueError):multivariate_hypergeom(N,K,nw,ne)


def test_adversarial_single_axis_only_shows_safety_remains():
    c=canonical_rosters(4,4,0)
    bad=frozenset(c.warp)
    assert c.vote_safety_guarantee(bad)
    assert not c.guaranteed_ability_to_form_quorum(bad)


def test_enumeration_records_sum_to_subsets():
    c=canonical_rosters(4,4,2)
    r=enumerate_corrupt_positions(c)
    assert sum(x['total_assignments'] for x in r)==2**len(c.warp|c.weft)
File 56 — tests/test_epoch_without_handoff.py
Original byte size: 1526 Original SHA-256: 4f514619a2cabe7f51961db4ccddd502cb7ab21145eb444fce43fcf5065f267f Representation: Exact UTF-8 text
import pytest
import woven_safe_v3 as V3


def test_unrelated_genesis_rosters_can_each_certify_conflicting_slot(tmp_path):
    g0,w0,e0,o=V3.build_demo_genesis()
    wr={x:V3.demo_private('rot-w:'+x) for x in w0}
    er={x:V3.demo_private('rot-e:'+x) for x in e0}
    g1=V3.Genesis(g0.network,
        {i:V3.public_hex(k) for i,k in wr.items()},
        {i:V3.public_hex(k) for i,k in er.items()},dict(g0.owner_keys),dict(g0.resources))
    assert g0.hash!=g1.hash
    def signed_commit(g,wp,ep,who):
        it=V3.Intent(g.network,'epoch-fork'+who,1,(V3.Transfer('red','alice',who,0),))
        b=V3.Wave(g.network,0,1,g.hash,(it,))
        ap=(V3.approve_intent(g,it,'alice',o['alice']),)
        ww=tuple(V3.HonestSigner(g,i,'warp',wp[i],tmp_path/(g.hash[:5]+'w'+i)).vote(b,ap,[]) for i in list(wp)[:3])
        ee=tuple(V3.HonestSigner(g,i,'weft',ep[i],tmp_path/(g.hash[:5]+'e'+i)).vote(b,ap,[]) for i in list(ep)[:3])
        cert=V3.Certificate(b,ap,ww,ee)
        assert V3.check_certificate(g,[],cert)
        return cert
    c0=signed_commit(g0,w0,e0,'bob')
    c1=signed_commit(g1,wr,er,'carol')
    assert c0.wave.digest()!=c1.wave.digest()
    # Both local chains appear valid *to different trusted genesis roots*.
    # That is not a same-root protocol break; it demonstrates why epoch handoff is required.
    with pytest.raises((V3.InvalidMove,V3.InvalidCertificate)):
        V3.check_certificate(g0,[],c1)
    with pytest.raises((V3.InvalidMove,V3.InvalidCertificate)):
        V3.check_certificate(g1,[],c0)
File 57 — tests/test_operator_census.py
Original byte size: 1293 Original SHA-256: 65a06c0be090022e6d74693b5d7b67f758217c73177e6b5b9e7a8e62d77c5055 Representation: Exact UTF-8 text
import pytest
from census_math import canonical_rosters
from operator_census import min_compromised_operators


def test_disjoint_signing_keys_can_share_one_operator():
 c=canonical_rosters(4,4,0)
 op={x:x for x in c.warp|c.weft}
 for k in ['x0','x1','y0','y1']:op[k]='Mallory'
 assert c.min_bad==4
 assert min_compromised_operators(c,op)['min_corrupted_operators']==1


def test_unique_operators_equal_keys():
 c=canonical_rosters(4,4,0)
 result=min_compromised_operators(c,{k:k for k in c.warp|c.weft})
 assert result['min_corrupted_operators']==c.min_bad==4


def test_shared_key_identity_same_operator():
 c=canonical_rosters(4,4,2)
 assert min_compromised_operators(c,{k:k for k in c.warp|c.weft})['min_corrupted_operators']==2


def test_partial_operator_mapping_rejected():
 c=canonical_rosters(4,4,0)
 with pytest.raises(ValueError):min_compromised_operators(c,{'x0':'owner'})


def test_all_signing_keys_controlled_by_one_operator():
 c=canonical_rosters(4,4,0)
 r=min_compromised_operators(c,{k:'one' for k in c.warp|c.weft})
 assert r['min_corrupted_operators']==1


def test_operator_map_each_axis_two_operators():
 c=canonical_rosters(4,4,0)
 r=min_compromised_operators(c,{k:('first' if k in c.warp else 'second') for k in c.warp|c.weft})
 assert r['min_corrupted_operators']==2
File 58 — tests/test_randomized_attacks.py
Original byte size: 3924 Original SHA-256: 91697aa2ec14c76a130953f0255de94f74e6df7abe3af0f081b393013f1bbb3a Representation: Exact UTF-8 text
import random,pytest
from dataclasses import replace
import woven_policy_v01 as G
import woven_safe_v3 as V3
from woven_census_bridge import (build_demo_bridge,CensusLedger,BridgeError,sign_and_certify,CertifiedBundle,verify_application_step)

@pytest.mark.parametrize('seed',range(30))
def test_random_valid_move_plus_adversarial_postroot_mutation(tmp_path,seed):
    rng=random.Random(seed)
    l,warp,weft,owners=build_demo_bridge(tmp_path)
    # red is initially at (0,0), blue at (1,0). Keep red within distance 1..5.
    target=G.Coordinate(0,rng.choice([1,2,3,4]))
    p=G.Proposal(l.genesis.network,'seed-'+str(seed),0,l.initial_geometry.hash(),
                   (G.Move('red',0,G.Coordinate(0,0),target),))
    a=tuple(G.sign_proposal(p,name,owners[name]) for name in ('alice','dave'))
    wave,oa,receipt=l.prepare(p,a,owners)
    bundle=sign_and_certify(l,wave,oa,receipt,warp,weft)
    bad=replace(receipt,new_state_root='%064x'%(seed+1))
    with pytest.raises(BridgeError,match='post-state root'):
        l.append(CertifiedBundle(bundle.certificate,bad))
    assert l.audit()['height']==0
    l.append(bundle)
    assert l.audit()['height']==1

@pytest.mark.parametrize('seed',range(30))
def test_mutating_source_proposal_breaks_signed_anchor(tmp_path,seed):
    l,warp,weft,owners=build_demo_bridge(tmp_path)
    p=G.Proposal(l.genesis.network,'seed-'+str(seed),0,l.initial_geometry.hash(),
        (G.Move('red',0,G.Coordinate(0,0),G.Coordinate(0,1)),))
    a=tuple(G.sign_proposal(p,name,owners[name]) for name in ('alice','dave'))
    wave,oa,receipt=l.prepare(p,a,owners)
    bundle=sign_and_certify(l,wave,oa,receipt,warp,weft)
    fake=replace(p,request_id='forged'+str(seed))
    with pytest.raises(BridgeError,match='proposal hash not anchored'):
        l.append(CertifiedBundle(bundle.certificate,replace(receipt,proposal=fake)))

@pytest.mark.parametrize('seed',range(30))
def test_random_out_of_range_positions_never_mutate_state(tmp_path,seed):
    l,ws,es,keys=build_demo_bridge(tmp_path)
    rng=random.Random(seed)
    target=G.Coordinate(rng.randint(6,100),rng.randint(6,100))
    p=G.Proposal(l.genesis.network,'far'+str(seed),0,l.initial_geometry.hash(),
        (G.Move('red',0,G.Coordinate(0,0),target),))
    sig=tuple(G.sign_proposal(p,name,keys[name]) for name in ('alice','dave'))
    with pytest.raises(BridgeError):l.prepare(p,sig,keys)
    assert l.audit()['height']==0


def test_bool_expiry_rejected_even_though_v3_accepts_python_bool(tmp_path):
    l,ws,es,keys=build_demo_bridge(tmp_path)
    p=G.Proposal(l.genesis.network,'bool-expiry',0,l.initial_geometry.hash(),
       (G.Move('red',0,G.Coordinate(0,0),G.Coordinate(0,1)),))
    a=tuple(G.sign_proposal(p,name,keys[name]) for name in ('alice','dave'))
    w,ap,receipt=l.prepare(p,a,keys)
    it=replace(w.intents[0],expires_at_height=True)
    fake=replace(w,intents=(it,))
    assert V3._apply_wave(fake,(V3.approve_intent(l.genesis,it,'alice',keys['alice']),),l.genesis,dict(l.genesis.resources),set())
    with pytest.raises(BridgeError,match='invalid expiry type'):
      verify_application_step(l.genesis,dict(l.genesis.resources),set(),l.genesis.hash,l.initial_geometry,fake,ap,replace(receipt,wave_hash=fake.digest()))


def test_mutated_pinned_roster_quorum_cannot_sign_accidentally(tmp_path):
    l,ws,es,owners=build_demo_bridge(tmp_path)
    p=G.Proposal(l.genesis.network,'r',0,l.initial_geometry.hash(),(G.Move('red',0,G.Coordinate(0,0),G.Coordinate(0,1)),))
    a=tuple(G.sign_proposal(p,name,owners[name]) for name in ('alice','dave'))
    wave,ap,receipt=l.prepare(p,a,owners)
    cert=sign_and_certify(l,wave,ap,receipt,ws,es)
    fake_signer=replace(cert.certificate.warp_votes[0],signer='fake')
    bad=replace(cert.certificate,warp_votes=(fake_signer,)+cert.certificate.warp_votes[1:])
    with pytest.raises(BridgeError,match='certificate invalid'):
        l.append(CertifiedBundle(bad,receipt))
File 59 — tests/test_simulated_network.py
Original byte size: 3334 Original SHA-256: 14588ea199c47e212fc250a8f3b2db47f68063a150433417c23d5a6f1a433379 Representation: Exact UTF-8 text
from pathlib import Path
from dataclasses import replace
import pytest
import woven_policy_v01 as G
import woven_safe_v3 as V3
from woven_census_bridge import build_demo_bridge
from delivery_simulator import SingleCandidateSimulator,SimulatedLink

def setup_sim(tmp_path):
 l,w,e,k=build_demo_bridge(tmp_path)
 p=G.Proposal(l.genesis.network,'sim001',0,l.initial_geometry.hash(),(G.Move('red',0,G.Coordinate(0,0),G.Coordinate(0,1)),))
 a=tuple(G.sign_proposal(p,x,k[x]) for x in ('alice','dave'))
 wave,owners,receipt=l.prepare(p,a,k)
 sim=SingleCandidateSimulator(l,w,e);sim.start(wave,owners,receipt)
 return sim,l,w,e,k


def test_all_quorum_after_delays(tmp_path):
 sim,l,w,e,k=setup_sim(tmp_path)
 for i in range(3):sim.solicit('warp',i,delay=i);sim.solicit('weft',i,delay=4-i)
 assert sim.finalize() is None
 sim.advance(1);assert not sim.ready()
 sim.advance(3);assert sim.ready()
 assert sim.finalize()['height']==1


def test_dup_packets_do_not_count_twice(tmp_path):
 sim,l,w,e,k=setup_sim(tmp_path)
 sim.solicit('warp',0);sim.solicit('warp',0)
 sim.solicit('weft',0);sim.solicit('weft',0)
 assert sim.advance(0)=={'warp':1,'weft':1}
 assert not sim.ready()


def test_up_to_one_silent_validator_per_axis_still_commits(tmp_path):
 sim,l,w,e,k=setup_sim(tmp_path)
 for i in range(3):sim.solicit('warp',i);sim.solicit('weft',i)
 assert sim.advance(0)=={'warp':3,'weft':3}
 assert sim.finalize()['height']==1


def test_two_silent_validators_on_warp_stall(tmp_path):
 sim,l,w,e,k=setup_sim(tmp_path)
 for i in range(1):sim.solicit('warp',i)
 for i in range(3):sim.solicit('weft',i)
 sim.advance(1000)
 assert sim.finalize() is None and not sim.ready()


def test_proposal_omission_cannot_commit(tmp_path):
 sim,l,w,e,k=setup_sim(tmp_path)
 sim.advance(100000)
 assert sim.finalize() is None


def test_fake_signature_packet_is_discarded(tmp_path):
 sim,l,w,e,k=setup_sim(tmp_path)
 sim.solicit('warp',0)
 fake=replace(sim.link.pending[-1].vote,signature='01'*64)
 sim.link.send(fake)
 sim.advance(0)
 assert sim.invalid_packets==1
 assert len(sim.votes['warp'])==1


def test_foreign_roster_packet_is_discarded(tmp_path):
 sim,l,w,e,k=setup_sim(tmp_path)
 sim.solicit('warp',0)
 fake=replace(sim.link.pending[-1].vote,signer='sybil')
 sim.link.send(fake)
 sim.advance(0)
 assert sim.invalid_packets==1


def test_bad_hash_packet_is_discarded(tmp_path):
 sim,l,w,e,k=setup_sim(tmp_path)
 sim.solicit('warp',0)
 fake=replace(sim.link.pending[-1].vote,wave_hash='0'*64)
 sim.link.send(fake)
 sim.advance(0)
 assert sim.invalid_packets==1


def test_simulated_network_not_real_liveness(tmp_path):
 sim,l,w,e,k=setup_sim(tmp_path)
 # This sim has no view-change and no mechanism forcing a proposer to solicit votes.
 assert sim.wave is not None and sim.finalize() is None
 assert all(len(v)==0 for v in sim.votes.values())

@pytest.mark.parametrize('n',[0,1,2,3,4,5,8,10])
def test_delay_bounds(tmp_path,n):
 sim,l,w,e,k=setup_sim(tmp_path)
 for i in range(3):sim.solicit('warp',i,delay=n);sim.solicit('weft',i,delay=n)
 assert sim.advance(max(0,n-1))==({'warp':3,'weft':3} if n==0 else {'warp':0,'weft':0})
 sim.advance(1)
 assert sim.ready()

@pytest.mark.parametrize('delay',[True,-1,1.5,'2'])
def test_invalid_link_delay(delay):
 link=SimulatedLink()
 with pytest.raises(ValueError):link.send(V3.Vote('warp','x','h','s'),delay)
File 60 — tests/test_weighted_census.py
Original byte size: 1782 Original SHA-256: d15a94e0cab80e7a557e88fe906ef8dcf16462c6df04368eae7c0044cac94508 Representation: Exact UTF-8 text
import pytest
from weighted_census import WeightedAxis,exact_weighted_bicensus_min_compromises


def test_weighted_lower_bound_can_be_strict():
 a=WeightedAxis((('big',4),('a',1),('b',1),('c',1)),5)
 assert a.weight_overlap_lower_bound==3
 assert a.minimum_intersection_weight()==4
 assert a.minimum_intersection_identity_count()==1


def test_disjoint_weighted_4_of_4_min_cost_4():
 w=WeightedAxis(tuple((f'w{i}',1) for i in range(4)),3)
 e=WeightedAxis(tuple((f'e{i}',1) for i in range(4)),3)
 assert exact_weighted_bicensus_min_compromises(w,e)['minimal_compromise_cost']==4


def test_shared_weighted_4_of_4_min_cost_2():
 w=WeightedAxis(tuple((f's{i}',1) for i in range(4)),3)
 e=WeightedAxis(tuple((f's{i}',1) for i in range(4)),3)
 assert exact_weighted_bicensus_min_compromises(w,e)['minimal_compromise_cost']==2


def test_weighted_attack_cost_not_same_as_identity_count():
 w=WeightedAxis((('big',4),('a',1),('b',1),('c',1)),5)
 e=WeightedAxis((('big',4),('p',1),('q',1),('r',1)),5)
 r=exact_weighted_bicensus_min_compromises(w,e,cost={'big':10,'a':1,'b':1,'c':1,'p':1,'q':1,'r':1})
 assert r['minimal_compromise_cost']==10
 assert r['witness']['compromised_identities']==['big']

@pytest.mark.parametrize('vals,quorum',[((),1),((('x',0),),1),((('x',1),('x',2)),2),((('x',1),),2)])
def test_invalid_weighted_axis(vals,quorum):
 with pytest.raises(ValueError):WeightedAxis(vals,quorum)


def test_weighted_no_intersection_when_quorum_below_half():
 a=WeightedAxis((('a',1),('b',1),('c',1),('d',1)),2)
 assert a.weight_overlap_lower_bound==0
 assert a.minimum_intersection_weight()==0


def test_weighted_subset_choice_changes_true_threshold():
 a=WeightedAxis((('x',9),('a',1),('b',1)),10)
 assert a.minimum_intersection_weight()==9
 assert a.weight_overlap_lower_bound==9
File 61 — MANIFEST_SHA256.csv
Original byte size: 6820 Original SHA-256: 0d1de7881339153b7ccaab883ac41849d0fbdab47fe2a64a605ef6f751b2b418 Representation: Exact UTF-8 text
relative_file,byte_count,sha256,representation_in_flat
README.md,3088,2dbb9770d801b3c7ff88089d89636d07fe231e38f58293e177eff59814a6b536,Exact text
baseline_v3/requirements.txt,88,01afc43af381f4c42cfd28b176541c88b0772d6e2c4581b54377376b323cab6c,Exact text
baseline_v3/src/information_theory.py,2402,6d5f364e4eb1e3da92c18486ae31808ef6ef60d9e9c180c794834028a944ee1f,Exact text
baseline_v3/src/math_analysis.py,4145,bf027a5b231a47a4581bb82d24844711001531cb9b3a6f66caa5ec2f4559b945,Exact text
baseline_v3/src/wave_scheduler.py,1483,ba34463f86674963e6b4959c0d9d3b001e2efca2ea76e8de2a54b56e05c2b675,Exact text
baseline_v3/src/woven_safe.py,16919,c74e1f55d99a17e4dbbf48fb79e2009572f32495423e07db32cc55ec0df82474,Exact text
baseline_v3/tests/test_adversarial_extended.py,11072,83b996f0ae84f4eb6436da3860cc3156573e43c8de97d58747c5420bf1abc3f5,Exact text
baseline_v3/tests/test_math_extensions.py,938,55c003aa1e82f949c6d58d7ab70b478fbef2f4f69572cd3af97d1148e64b5875,Exact text
baseline_v3/tests/test_woven_safe.py,11054,138e912cfe47f6a741bf561c15d60a5a2f433566ddd150695fc9b51d0a4fa6f6,Exact text
docs/ADVERSARIAL_CLAIM_LEDGER.csv,13811,641090c48244e51f599e4801ebdd503dc6ca3559ba68b15ec87eeedebcf6c390,Exact text
docs/ENGINEERING_DEFECT_AND_REPAIR_LOG.md,6039,7ba6ceb5cd0a68f1ebe0c8ec3418fcc334a719ed5cfac37ff86e52ee68628bfa,Exact text
docs/REPRODUCE.md,3946,7e343a904840617a7551c39ebd7c7702482ea7bcbcb3bcf486a0eb2194b20119,Exact text
docs/WOVEN_CENSUS_THEOREM_PAPER.md,27810,827db0a28fce5091c77635ff699c91167f8c7d8b3cd31cd2f6cb07e13f586811,Exact text
docs/WOVEN_CENSUS_THEOREM_PAPER.pdf,230695,4ff6ecad091dd51ac4a82fa63c283bb7ac4ed1975c356c342fc1fe4855bf049f,PDF text extraction
figures/EXACT_KEY_OVERLAP_THRESHOLD.png,59061,f8906eb4cbeb56f7ec79bd3e9145d7232c7c882f4e89a7eb89cce7cc9b52f18c,Binary metadata only
figures/EXACT_MODEL_RISK_CURVES.png,80357,2afee30b11f7fbf7cf20a9c18510900ad92361e9227c593ec5d3e8a8c0b71c46,Binary metadata only
logs/BASELINE_V3_57_TESTS.txt,99,27a3532517b41555165d1114d5b264ec01240a451f7eb5a7dd29746606f6145d,Exact text
logs/EXPERIMENTS_CONSOLE.txt,1025,736ab2613bc12df8d257a37b8b9a4498ab1d28d19419223de9e7a50893c0ce25,Exact text
logs/FIGURE_RENDER.txt,167,6451940565e0b161d8c6cd6f7a658c775af73fe48e38ea255ee84db8f290b60f,Exact text
logs/NEW_CENSUS_BRIDGE_TESTS.txt,340,130125d2d12c4fcf8210a2ea73a74865c8aa167f8264a7f6969c7241ed31fd0e,Exact text
logs/ORIGINAL_V3_BASELINE_TESTS.txt,99,eab0a78a2394fa2371381ea7f95321315948a5c245341aaa97e4c06fe05c794a,Exact text
logs/PDF_STDERR.txt,0,e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855,Exact text
logs/PDF_STDOUT.txt,0,e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855,Exact text
logs/VERIFY_SIGNED_FORK_EVIDENCE.txt,769,f9f3d0146bac6ca727beabf9f9b4deba94c477e6b1bea1d6138cb41dda65500c,Exact text
notebook/WOVEN_CENSUS_EXECUTED.ipynb,13432,4a3e78bb45bc6e1ea21cd811c723bbc2d3a1f0603efe7934685a5893d2efb23d,Exact text
qa/PDF_CONTACT.png,801063,0288f201db9c2fc9d419b1a99ea26b3d9745dc346268aeebcb90c0580a60189b,Binary metadata only
requirements.txt,83,2b84612254ccced91a1cfc52dbb1bf8b5e155929bca23c3bfdc6736de9b950a8,Exact text
results/ACTUAL_SIGNED_FORK_COUNTEREXAMPLES.json,21504,94c0c494b2ffe3893f5f17c146cd210d291379fc7b65f43da01bc619e98ce994,Exact text
results/ADVERSARIAL_SUMMARY.json,923,4802a9559df35160c0cce5566b7c72179029592b46bc7f8f67161bc0087a44d8,Exact text
results/BASELINE_V3_TESTS_JUNIT.xml,6560,aa167996b99d8c99d0251df8a717ffd3b22a724f6b4db4fae0ed9d1606a852ed,Exact text
results/EXACT_QUORUM_CENSUS.json,2663,52ef823bfb279fe5e66a0ab6be93db934cd3a29e7bca99f4b94a955a61fa54dc,Exact text
results/EXECUTION_SUMMARY.json,1024,5040f455d5b0780bace2d7741722cad143a4e2a501d639fbc797a7ebd2ef5829,Exact text
results/FINAL_VERIFICATION_SUMMARY.json,1367,88cc85ef05e6bb32dec78a657b1e77c602e05a4ffde68a28c467300d08a53742,Exact text
results/NOTEBOOK_EXECUTION.json,99,02f55223e2586be5993b1d8951a9a00f041b17cee970037529800b6ede2fbef1,Exact text
results/PROVENANCE.json,578,24bfe4d46368d5dd761601077d2aa255628feb89fe1bd96462269cf03900f38c,Exact text
results/SINGLE_PROCESS_EXECUTION_TRACE.json,10338,b4583074f0d1d475cc94456eb940806b88bb6d18bd558bb5e61f3462d5fbdca7,Exact text
results/V4_NEW_TESTS_JUNIT.xml,26903,aea7b21cc331a320e83034e337d9b2ca28445e69b4669aebd938f75f178bd01f,Exact text
source_unchanged/woven_policy_v01.py,12311,1ba1e94dcb11270c4b81ae65e5f25c19ccfeac3983cb5b7b6c41d2b6ec7ad21d,Exact text
source_unchanged/woven_safe_v3.py,16919,c74e1f55d99a17e4dbbf48fb79e2009572f32495423e07db32cc55ec0df82474,Exact text
src/build_attack_matrix.py,7893,04a2d3fd4ce770d71bc73f4fcfd1be5ec13c02e58a626363c3d55ee64b9fb062,Exact text
src/build_notebook.py,5784,b280c9000170d04d9f7c1d81a84ced775ae5188376bbf1c86ae11950839903d7,Exact text
src/census_math.py,4575,8ba0c69e44d39957259395208201191758e43206e63122d560092609c7f4fcb7,Exact text
src/delivery_simulator.py,4678,7bd59225bb72969fdb673bd0f8e9c51750733e60d0d91a961ebc452aa88bd71a,Exact text
src/experiments.py,4850,e60fd599fccb8b2f478de3acf6ef35bbd668e77e583ff1ea16777c1e55f99a2a,Exact text
src/operator_census.py,1789,b1fb778b511ed91e2fb080cebbf740e710f7bf9ed11b6cc5f080e0247ba49126,Exact text
src/pack_release.py,5093,1c80533b794229964e5261c28a683f2189dc15e5fc6371e4cc089a4193165cb9,Exact text
src/plot_figures.py,1539,c62f74ff01d0c4a33117b0b638d1639a389bcf6e287812d3a38f0693c891ffb6,Exact text
src/produce_release.py,3350,57781d37868182b4496cdda05a5324f263958a261042c33533bde92f8810bbea,Exact text
src/verify_signed_evidence.py,2027,dfd761ab47b4a5bb46c1f6a6f8db0f24ae40a7a06ed26cbd7cb5f4afd4add006,Exact text
src/weighted_census.py,2932,661c111284b1f304077fc9ab89fd9d66b9cfbafb14078a667758906bb1df4cab,Exact text
src/woven_census_bridge.py,10672,7c5a1d44b9288f38e9ced568a7242668ed6ae864aba6236bcbc9c37d1cb97b6a,Exact text
tests/conftest.py,171,68adc4ab11a2f36af618c740fa4ff26b9a22613a5cc4fdeb6518767161b8d7b6,Exact text
tests/test_bridge.py,9035,4d097f02f2dabbdeda35508b63ef1486d322615c3ea05e85dd0005f583fd8025,Exact text
tests/test_byzantine_counterexamples.py,9219,a3fe52a86254f6dbfe111acc01448a61301ec6f0726bc63cae565252741b28eb,Exact text
tests/test_census_math.py,3603,e5cfea4b3e8ba2012ee01f56e0cb901bae590110b32adafff06ba37fcce07fd1,Exact text
tests/test_epoch_without_handoff.py,1526,4f514619a2cabe7f51961db4ccddd502cb7ab21145eb444fce43fcf5065f267f,Exact text
tests/test_operator_census.py,1293,65a06c0be090022e6d74693b5d7b67f758217c73177e6b5b9e7a8e62d77c5055,Exact text
tests/test_randomized_attacks.py,3924,91697aa2ec14c76a130953f0255de94f74e6df7abe3af0f081b393013f1bbb3a,Exact text
tests/test_simulated_network.py,3334,14588ea199c47e212fc250a8f3b2db47f68063a150433417c23d5a6f1a433379,Exact text
tests/test_weighted_census.py,1782,d15a94e0cab80e7a557e88fe906ef8dcf16462c6df04368eae7c0044cac94508,Exact text