# Contributions

## Merged Upstream

- [KnownFPClass] Teach `KnownFPClass` that `sinh(non-positive) = non-positive` | [Issue #229536](https://github.com/llvm/llvm-project/issues/229536) | [PR #230627](https://github.com/llvm/llvm-project/pull/230627)
- [InstCombine] Teach `frem` that `frem(x, y)` == `frem(x, -y)` | [Issue #235856](https://github.com/llvm/llvm-project/issues/235856) | [PR #237329](https://github.com/llvm/llvm-project/pull/237329)
- [ValueTracking] Teach LLVM that `rem_euclid` is always positive | [Issue #224449](https://github.com/llvm/llvm-project/issues/224449) | [PR #236900](https://github.com/llvm/llvm-project/pull/236900) + [PR #241890](https://github.com/llvm/llvm-project/pull/241890)
- [KnownFPClass] Add `KnownFPClass::fadd(x, CRHS)` to rule out subnormal results | [Issue #234364](https://github.com/llvm/llvm-project/issues/234364) | [PR #237966](https://github.com/llvm/llvm-project/pull/237966)
- [KnownFPClass] Add `KnownFPClass::sinpi/cospi` | [Issue #225014](https://github.com/llvm/llvm-project/issues/225014) | [PR #242696](https://github.com/llvm/llvm-project/pull/242696)
- [InstCombine] Use input denormal mode when demanding subnormals for `frexp` in `SimplifyDemandedUseFPClass` | [Issue #229317](https://github.com/llvm/llvm-project/issues/229317) | [PR #242696](https://github.com/llvm/llvm-project/pull/242696)
- [KnownFPClass] Add `KnownFPClass::fsub(CLHS, y)` to rule out subnormal results | [Issue #234364](https://github.com/llvm/llvm-project/issues/234364) | [PR #245855](https://github.com/llvm/llvm-project/pull/245855)

## Submitted Patches


## Ongoing Work

- [KnownFPClass] Teach `KnownFPClass::fadd` that `fadd(x, 1.0)` never overflows to infinity | [Issue #245295](https://github.com/llvm/llvm-project/issues/245295)
- [X86][InstCombine] Relax conditions for folding `x86.sse.(min|max).ps` to `(min|max)num.v4f32` | [Issue #247050](https://github.com/llvm/llvm-project/issues/247050)
