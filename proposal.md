# Repo map
# (Rank scale used below: 1 = low, 5 = high)
#
# Core API and build orchestration
# - jib-core/src/main/java/com/google/cloud/tools/jib/api/
#   - Jib, JibContainerBuilder, Containerizer: public API entrypoints and containerization
#     configuration. Builds a BuildContext and hands off to StepsRunner.
# - jib-core/src/main/java/com/google/cloud/tools/jib/configuration/
#   - BuildContext, ContainerConfiguration, ImageConfiguration: immutable configuration for
#     builds, caching, target/base image settings, and event handlers.
#
# Build pipeline (hot path)
# - jib-core/src/main/java/com/google/cloud/tools/jib/builder/steps/
#   - StepsRunner and step classes (BuildImageStep, BuildAndCacheApplicationLayerStep,
#     BuildManifestListOrSingleManifestStep, PushLayerStep, etc.).
#   - Orchestrates concurrent steps, progress events, and pipeline ordering.
#
# Image/layer model and reproducibility
# - jib-core/src/main/java/com/google/cloud/tools/jib/image/
#   - Image, Layer, ReproducibleLayerBuilder, ImageToJsonTranslator, manifest generators.
#   - Ensures deterministic layer assembly and correct manifest/config metadata.
#
# Cache subsystem (base/app layers)
# - jib-core/src/main/java/com/google/cloud/tools/jib/cache/
#   - Cache, CacheStorageReader/Writer, LayerEntriesSelector.
#   - Selector-based caching of layers and metadata; key path for incremental builds.
#
# Registry and HTTP I/O
# - jib-core/src/main/java/com/google/cloud/tools/jib/registry/
#   - RegistryClient and endpoint callers; auth handling, blob push/pull.
# - jib-core/src/main/java/com/google/cloud/tools/jib/http/
#   - FailoverHttpClient (HTTPS/HTTP failover, retry, auth handling).
#
# Build plan API (shared across tools)
# - jib-build-plan/src/main/java/com/google/cloud/tools/jib/api/buildplan/
#   - FileEntriesLayer, FileEntry, AbsoluteUnixPath, Platform, Port, etc.
#   - Contract used by core and plugins to describe layers and container config.
#
# CLI tooling
# - jib-cli/src/main/java/com/google/cloud/tools/jib/cli/
#   - Build files (YAML), option parsing, wiring to core APIs.
#
# Gradle plugin
# - jib-gradle-plugin/src/main/java/com/google/cloud/tools/jib/gradle/
#   - JibPlugin, tasks, Gradle configuration and dependency wiring.
#
# Maven plugin
# - jib-maven-plugin/src/main/java/com/google/cloud/tools/jib/maven/
#   - JibPluginConfiguration: configuration parsing, property precedence, defaults.
#
# Shared plugin utilities
# - jib-plugins-common/ and jib-plugins-extension-common/
#   - Property parsing, validators, extension interfaces, shared behaviors.

# Bug candidates

## B01 — Missing primary tag in target tag set
- Location: jib-core/src/main/java/com/google/cloud/tools/jib/configuration/BuildContext.java,
  getAllTargetImageTags(), approx L463-L468.
- Core relevance: Tag propagation is part of the primary push path for all builds.
- Bug type: correctness / metadata loss.
- Proposed change: Remove or bypass the line that adds
  targetImageConfiguration.getImageQualifier() to the set.
- Trigger conditions: Any build that relies on the default target tag (no additional tags).
- Expected symptom: Image is pushed only under additional tags or not tagged as expected.
- Why it's hard: Build succeeds; issue only visible when pulling by expected tag later.
- Static-analysis discoverability: Medium (small omission in a set builder).
- Suggested detection: Integration test asserting the target tag exists on the registry.
- Rank: Exercise value 4/5, Stealth 4/5, Scorability 5/5.

## B02 — Offline mode allowed for registry builds
- Location: jib-core/src/main/java/com/google/cloud/tools/jib/api/Containerizer.java,
  setOfflineMode(), approx L281-L286.
- Core relevance: Offline mode gates registry push behavior in all workflows.
- Bug type: reliability / contract violation.
- Proposed change: Invert or remove the guard that throws when mustBeOnline is true.
- Trigger conditions: User sets offline mode while targeting a registry.
- Expected symptom: Build proceeds into registry steps and fails later with confusing
  "offline" or missing base image errors.
- Why it's hard: Failure occurs deep in pipeline; looks like network or auth issue.
- Static-analysis discoverability: Medium (logic inversion in a guard).
- Suggested detection: Unit test expecting early failure on registry+offline.
- Rank: Exercise value 4/5, Stealth 3/5, Scorability 5/5.

## B03 — Wrong always-cache decision for registry pushes
- Location: jib-core/src/main/java/com/google/cloud/tools/jib/builder/steps/StepsRunner.java,
  registryPushSteps(), approx L187-L195.
- Core relevance: Affects base layer retrieval in the main registry push flow.
- Bug type: caching/invalidation.
- Proposed change: Change `layersRequiredLocally` to `!buildContext.getAlwaysCacheBaseImage()`.
- Trigger conditions: `alwaysCacheBaseImage=true` or false in builds that rely on caching.
- Expected symptom: Base layers unexpectedly not cached (or always cached), causing
  inconsistent performance or missing local layers.
- Why it's hard: No correctness failure; only performance or cache staleness.
- Static-analysis discoverability: Low-medium (boolean inversion).
- Suggested detection: Performance regression tests or cache hit/miss metrics.
- Rank: Exercise value 3/5, Stealth 4/5, Scorability 4/5.

## B04 — Race in base layer acquisition
- Location: jib-core/src/main/java/com/google/cloud/tools/jib/builder/steps/StepsRunner.java,
  obtainBaseImagesLayers(), approx L308-L330.
- Core relevance: Multi-platform base image pulling is core for modern builds.
- Bug type: concurrency / race condition.
- Proposed change: Replace the for-loop with a parallel stream over images while sharing
  preparedLayersCache (not thread-safe).
- Trigger conditions: Multi-platform builds with shared base layers.
- Expected symptom: Intermittent failures, duplicate downloads, or inconsistent cache state.
- Why it's hard: Nondeterministic, timing-dependent.
- Static-analysis discoverability: Low (parallelStream looks like optimization).
- Suggested detection: Concurrency stress test with multi-platform base images.
- Rank: Exercise value 5/5, Stealth 5/5, Scorability 4/5.

## B05 — Skip-existing-images logic inverted
- Location: jib-core/src/main/java/com/google/cloud/tools/jib/builder/steps/StepsRunner.java,
  isImagePushed(), approx L591-L595.
- Core relevance: Controls whether manifests are pushed in registry builds.
- Bug type: correctness / control-flow logic.
- Proposed change: Remove the negation so it returns
  `JibSystemProperties.skipExistingImages() && manifestResult.isPresent()`.
- Trigger conditions: `jib.skipExistingImages=true` and target manifest already exists.
- Expected symptom: BuildResult reports "pushed" when it was skipped (or vice versa),
  downstream tools make wrong decisions.
- Why it's hard: Only visible when property is set and target exists.
- Static-analysis discoverability: Medium.
- Suggested detection: Integration test with skipExistingImages + existing manifest.
- Rank: Exercise value 4/5, Stealth 4/5, Scorability 5/5.

## B06 — Wrong platform selected for docker load
- Location: jib-core/src/main/java/com/google/cloud/tools/jib/builder/steps/StepsRunner.java,
  fetchBuiltImageForLocalBuild(), approx L667-L686.
- Core relevance: Docker daemon path is a primary workflow.
- Bug type: correctness / platform selection.
- Proposed change: Swap the architecture and OS comparisons when matching the local image.
- Trigger conditions: Multi-platform build + Docker daemon target.
- Expected symptom: Local Docker image built for the wrong OS/arch; runtime fails later.
- Why it's hard: Only in multi-platform builds; failure occurs at container run time.
- Static-analysis discoverability: Medium.
- Suggested detection: Integration test that asserts selected platform matches local daemon.
- Rank: Exercise value 5/5, Stealth 4/5, Scorability 4/5.

## B07 — Incorrect inheritance of program arguments
- Location: jib-core/src/main/java/com/google/cloud/tools/jib/builder/steps/BuildImageStep.java,
  computeProgramArguments(), approx L198-L215.
- Core relevance: Entrypoint/CMD handling affects every container runtime.
- Bug type: correctness / API contract drift.
- Proposed change: Remove the `containerConfiguration.getEntrypoint() == null` check so
  CMD is inherited even when entrypoint is customized.
- Trigger conditions: Custom entrypoint + no program arguments configured.
- Expected symptom: Base image CMD is appended unexpectedly, altering runtime command.
- Why it's hard: Only when entrypoint is custom; behavior looks like user error.
- Static-analysis discoverability: Medium.
- Suggested detection: Unit tests covering entrypoint/CMD inheritance combinations.
- Rank: Exercise value 4/5, Stealth 4/5, Scorability 5/5.

## B08 — History entry count mismatch
- Location: jib-core/src/main/java/com/google/cloud/tools/jib/builder/steps/BuildImageStep.java,
  nonEmptyLayerCount loop, approx L92-L120.
- Core relevance: Image history is part of manifest correctness.
- Bug type: correctness / off-by-one.
- Proposed change: Flip the condition to count entries with corresponding layers.
- Trigger conditions: Base images with history entries (common).
- Expected symptom: History length does not align with layers; tools may warn or misreport.
- Why it's hard: Usually metadata-only; image still runs.
- Static-analysis discoverability: Low-medium.
- Suggested detection: Manifest validation tests comparing layer/history alignment.
- Rank: Exercise value 3/5, Stealth 4/5, Scorability 4/5.

## B09 — Application layer cache misses forever
- Location: jib-core/src/main/java/com/google/cloud/tools/jib/builder/steps/BuildAndCacheApplicationLayerStep.java,
  call(), approx L100-L109.
- Core relevance: Application layer caching is a primary performance lever.
- Bug type: caching/invalidation.
- Proposed change: Replace writeUncompressedLayer(layerBlob, layerEntries) with
  writeCompressedLayer(layerBlob), dropping selector mapping.
- Trigger conditions: Repeated builds with unchanged inputs.
- Expected symptom: Cache never hits; rebuilds always occur; performance regression.
- Why it's hard: No correctness failure; only slow builds.
- Static-analysis discoverability: Low.
- Suggested detection: Benchmark test asserting cache hit on no-op rebuild.
- Rank: Exercise value 4/5, Stealth 5/5, Scorability 4/5.

## B10 — Stale cache due to wrong source timestamp
- Location: jib-core/src/main/java/com/google/cloud/tools/jib/cache/LayerEntriesSelector.java,
  LayerEntryTemplate ctor, approx L73-L80.
- Core relevance: Cache key derivation for app layers.
- Bug type: caching/invalidation.
- Proposed change: Set sourceModificationTime from layerEntry.getModificationTime()
  instead of Files.getLastModifiedTime(sourceFile).
- Trigger conditions: Source file content changes but target mod time stays constant.
- Expected symptom: Cached layers reused despite source changes (stale images).
- Why it's hard: Only evident when cache is warm; changes appear ignored.
- Static-analysis discoverability: Low.
- Suggested detection: Unit test that changes source file contents without touching target
  mod time and expects cache miss.
- Rank: Exercise value 5/5, Stealth 5/5, Scorability 4/5.

## B11 — False-positive "all layers cached"
- Location: jib-core/src/main/java/com/google/cloud/tools/jib/cache/CacheStorageReader.java,
  areAllLayersCached(), approx L91-L113.
- Core relevance: Determines whether to skip downloads for base layers.
- Bug type: correctness / caching.
- Proposed change: Treat missing layer directories as cached (e.g., `continue` instead of
  `return false`).
- Trigger conditions: Partial cache eviction/corruption.
- Expected symptom: Build proceeds and later fails when missing layers are needed.
- Why it's hard: Requires cache corruption or partial deletion; intermittent.
- Static-analysis discoverability: Low.
- Suggested detection: Fault-injection test that deletes a cached layer directory.
- Rank: Exercise value 4/5, Stealth 5/5, Scorability 4/5.

## B12 — Digest and diffId swapped for tar layers
- Location: jib-core/src/main/java/com/google/cloud/tools/jib/cache/CacheStorageReader.java,
  retrieveTarLayer(), approx L187-L213.
- Core relevance: Local base image support affects common workflows.
- Bug type: data integrity.
- Proposed change: Swap setLayerDigest and setLayerDiffId when constructing CachedLayer.
- Trigger conditions: Building from Docker daemon or tar base image.
- Expected symptom: Wrong digest metadata; registry pushes may fail or be inconsistent.
- Why it's hard: Only local base image path; failures can appear far downstream.
- Static-analysis discoverability: Medium.
- Suggested detection: Integration test building from a local tar image.
- Rank: Exercise value 4/5, Stealth 4/5, Scorability 4/5.

## B13 — Time precision truncated in tar metadata
- Location: jib-core/src/main/java/com/google/cloud/tools/jib/image/ReproducibleLayerBuilder.java,
  clearTimeHeaders(), approx L99-L107.
- Core relevance: Affects layer reproducibility and cache hits.
- Bug type: time/precision.
- Proposed change: Use modTime.getEpochSecond() when setting TarArchiveEntry mod time.
- Trigger conditions: Any build; differs in timestamp precision.
- Expected symptom: Layer digests differ across builds; cache misses.
- Why it's hard: No functional failure; only reproducibility regression.
- Static-analysis discoverability: Low.
- Suggested detection: Reproducibility test comparing layer digests across runs.
- Rank: Exercise value 3/5, Stealth 4/5, Scorability 3/5.

## B14 — Missing parent directory entries
- Location: jib-core/src/main/java/com/google/cloud/tools/jib/image/ReproducibleLayerBuilder.java,
  UniqueTarArchiveEntries.add(), approx L69-L86.
- Core relevance: Parent directory permissions affect runtime correctness.
- Bug type: correctness / filesystem metadata.
- Proposed change: Remove the parent-directory insertion or invert the parent check.
- Trigger conditions: Nested directories with custom permissions/ownership.
- Expected symptom: Directories in image have default perms; runtime permission issues.
- Why it's hard: Only manifests with custom perms; not a build failure.
- Static-analysis discoverability: Medium.
- Suggested detection: Test that inspects directory permissions in built image.
- Rank: Exercise value 4/5, Stealth 4/5, Scorability 4/5.

## B15 — Symlinked directories not traversed
- Location: jib-build-plan/src/main/java/com/google/cloud/tools/jib/api/buildplan/FileEntriesLayer.java,
  Builder.addEntryRecursive(), approx L275-L297.
- Core relevance: Layer assembly for all builds.
- Bug type: edge-case input handling.
- Proposed change: Use Files.isDirectory(path, LinkOption.NOFOLLOW_LINKS) to decide
  recursion.
- Trigger conditions: Source tree includes symlinked directories.
- Expected symptom: Missing files inside symlinked directories in the container.
- Why it's hard: Depends on symlink usage; seems like missing resources.
- Static-analysis discoverability: Low.
- Suggested detection: Unit test with symlinked directory in source.
- Rank: Exercise value 4/5, Stealth 5/5, Scorability 4/5.

## B16 — Resource leak in BuildContext.close()
- Location: jib-core/src/main/java/com/google/cloud/tools/jib/configuration/BuildContext.java,
  close(), approx L602-L607.
- Core relevance: BuildContext is created for every build.
- Bug type: resource leak / cleanup.
- Proposed change: Remove httpClient.shutDown() or guard it incorrectly so it doesn't run.
- Trigger conditions: Repeated builds in a long-lived process (Gradle, Maven daemon).
- Expected symptom: File descriptor/socket leaks, slowdowns over time.
- Why it's hard: Only after many builds; no immediate failure.
- Static-analysis discoverability: Medium.
- Suggested detection: Long-running integration test monitoring open connections.
- Rank: Exercise value 4/5, Stealth 4/5, Scorability 4/5.

## B17 — Localhost treated as Docker Hub
- Location: jib-core/src/main/java/com/google/cloud/tools/jib/api/ImageReference.java,
  parse(), approx L127-L130.
- Core relevance: All image reference parsing flows through this.
- Bug type: correctness / edge-case parsing.
- Proposed change: Remove special-case for "localhost" when no dot/colon.
- Trigger conditions: Image references like "localhost/myimage".
- Expected symptom: Attempts to use Docker Hub (library/localhost) instead of local registry.
- Why it's hard: Looks like auth/registry misconfiguration.
- Static-analysis discoverability: Medium.
- Suggested detection: Unit test parsing localhost references.
- Rank: Exercise value 4/5, Stealth 4/5, Scorability 5/5.

## B18 — Digest qualifier dropped when stringifying
- Location: jib-core/src/main/java/com/google/cloud/tools/jib/api/ImageReference.java,
  toString(boolean), approx L395-L427.
- Core relevance: String form is used in registry requests and logs.
- Bug type: correctness / reproducibility.
- Proposed change: In the singleQualifier branch, append tag even if digest is set
  (or omit digest when both are present).
- Trigger conditions: Users specify digest-qualified images.
- Expected symptom: Digest is ignored; mutable tag used instead; reproducibility lost.
- Why it's hard: Build still succeeds; only later pulls are inconsistent.
- Static-analysis discoverability: Medium.
- Suggested detection: Unit test for digest-only references and toStringWithQualifier().
- Rank: Exercise value 4/5, Stealth 4/5, Scorability 4/5.

## B19 — Cross-repo mounts disabled unintentionally
- Location: jib-core/src/main/java/com/google/cloud/tools/jib/configuration/BuildContext.java,
  newTargetImageRegistryClientFactory(), approx L581-L593.
- Core relevance: Registry push performance for most builds.
- Bug type: performance regression / config logic.
- Proposed change: Compare repositories instead of registries to decide cross-repo mounts.
- Trigger conditions: Base and target on same registry but different repository.
- Expected symptom: Missing blob mount optimization; higher upload times.
- Why it's hard: Pure performance regression; no correctness failure.
- Static-analysis discoverability: Low.
- Suggested detection: Performance test comparing push behavior on same registry.
- Rank: Exercise value 3/5, Stealth 5/5, Scorability 4/5.

## B20 — Blob mount permission check too strict
- Location: jib-core/src/main/java/com/google/cloud/tools/jib/registry/RegistryClient.java,
  canAttemptBlobMount(), approx L579-L592.
- Core relevance: Blob mounts are key push optimization.
- Bug type: performance / auth semantics.
- Proposed change: Require "push" instead of "pull" permission in token grants.
- Trigger conditions: Bearer token grants only pull access to source repo (common).
- Expected symptom: Mounts are skipped even when allowed; slower pushes.
- Why it's hard: Only performance; no error.
- Static-analysis discoverability: Low.
- Suggested detection: Integration test with a token that has pull-only scope.
- Rank: Exercise value 4/5, Stealth 5/5, Scorability 4/5.

## B21 — Pull auth mistakenly requests push scope
- Location: jib-core/src/main/java/com/google/cloud/tools/jib/registry/RegistryClient.java,
  doBearerAuth(boolean, RegistryAuthenticator), approx L330-L338.
- Core relevance: Registry auth is critical for all pulls/pushes.
- Bug type: reliability / auth flow.
- Proposed change: Ignore readOnlyBearerAuth and always call authenticatePush().
- Trigger conditions: Pulling base image with pull-only credentials.
- Expected symptom: Authentication failure for pulls, even with correct creds.
- Why it's hard: Looks like credential misconfiguration.
- Static-analysis discoverability: Medium.
- Suggested detection: Unit/integration tests that pull with read-only credentials.
- Rank: Exercise value 5/5, Stealth 4/5, Scorability 4/5.

## B22 — Authorization cleared on HTTPS requests
- Location: jib-core/src/main/java/com/google/cloud/tools/jib/http/FailoverHttpClient.java,
  call(...), approx L327-L333.
- Core relevance: All registry I/O flows through this client.
- Bug type: security / reliability.
- Proposed change: Change clearAuthorization condition to `||` instead of `&&`.
- Trigger conditions: Any authenticated HTTPS request when sendAuthorizationOverHttp=false.
- Expected symptom: 401s despite valid credentials; intermittent if some requests unauthenticated.
- Why it's hard: Appears as auth issue; change is a tiny boolean operator.
- Static-analysis discoverability: Low-medium.
- Suggested detection: Integration test pushing to an authenticated registry over HTTPS.
- Rank: Exercise value 5/5, Stealth 5/5, Scorability 5/5.

## B23 — Failover history keyed without port
- Location: jib-core/src/main/java/com/google/cloud/tools/jib/http/FailoverHttpClient.java,
  followFailoverHistory(), approx L305-L314.
- Core relevance: Affects protocol selection on all registry requests.
- Bug type: security / correctness.
- Proposed change: Use host-only key (drop port) or default port when recording history.
- Trigger conditions: Same host with multiple ports (e.g., 443 and 5000).
- Expected symptom: Requests to secure port get downgraded to HTTP due to history from
  another port; possible security issue.
- Why it's hard: Only with multiple ports; looks like registry misbehavior.
- Static-analysis discoverability: Low.
- Suggested detection: Integration test hitting same host with two different ports.
- Rank: Exercise value 5/5, Stealth 4/5, Scorability 4/5.

## B24 — Wrong config digest in single manifest
- Location: jib-core/src/main/java/com/google/cloud/tools/jib/builder/steps/
  BuildManifestListOrSingleManifestStep.java, call(), approx L62-L68.
- Core relevance: Manifest correctness is critical to registry acceptance.
- Bug type: correctness / data integrity.
- Proposed change: Compute configDescriptor from the manifest template instead of the
  container configuration.
- Trigger conditions: Any single-platform build.
- Expected symptom: Registry rejects manifest or pulls fail due to config digest mismatch.
- Why it's hard: Failure may occur at push or pull; likely too easy unless the direct test
  is removed.
- Static-analysis discoverability: Medium.
- Suggested detection: Integration test that pulls the pushed image or validates manifest.
- Rank: Exercise value 3/5, Stealth 2/5, Scorability 4/5.

## B25 — Multi-platform manifest built in wrong format
- Location: jib-core/src/main/java/com/google/cloud/tools/jib/builder/steps/
  BuildManifestListOrSingleManifestStep.java, call(), approx L71-L73.
- Core relevance: Multi-platform image publication is core for many users.
- Bug type: correctness / API contract drift.
- Proposed change: Always build Docker manifest list, ignoring target format (OCI).
- Trigger conditions: Multi-platform build with target format OCI.
- Expected symptom: OCI consumers fail or registry rejects/normalizes unexpectedly.
- Why it's hard: Only in OCI + multi-platform; may work on some registries.
- Static-analysis discoverability: Low.
- Suggested detection: Integration test for OCI multi-platform manifest type.
- Rank: Exercise value 4/5, Stealth 4/5, Scorability 4/5.

## B26 — Entrypoint/CMD swapped when applying build plan
- Location: jib-core/src/main/java/com/google/cloud/tools/jib/api/JibContainerBuilder.java,
  applyContainerBuildPlan(), approx L663-L688.
- Core relevance: Build plan API is used by CLI/plugins/extensions.
- Bug type: correctness / API contract drift.
- Proposed change: Set program arguments from buildPlan.getEntrypoint() or swap the two
  setters.
- Trigger conditions: Build plan specifies both entrypoint and cmd.
- Expected symptom: Container runs wrong command/arguments.
- Why it's hard: Only for users using build plan API; looks like user misconfig.
- Static-analysis discoverability: Medium.
- Suggested detection: Unit test round-tripping build plan and verifying entrypoint/cmd.
- Rank: Exercise value 4/5, Stealth 4/5, Scorability 5/5.

## B27 — addLayer() uses full path instead of filename
- Location: jib-core/src/main/java/com/google/cloud/tools/jib/api/JibContainerBuilder.java,
  addLayer(List<Path>, AbsoluteUnixPath), approx L168-L175.
- Core relevance: Common API for adding layers.
- Bug type: correctness / path handling.
- Proposed change: Resolve pathInContainer with `file` instead of `file.getFileName()`.
- Trigger conditions: Source path is absolute or contains nested subpaths.
- Expected symptom: Files land in unexpected container locations or duplicate directories.
- Why it's hard: Depends on inputs; build still succeeds.
- Static-analysis discoverability: Medium.
- Suggested detection: Unit test that adds a nested path and asserts extraction paths.
- Rank: Exercise value 4/5, Stealth 3/5, Scorability 5/5.

## B28 — Build file templating silently ignores missing variables
- Location: jib-cli/src/main/java/com/google/cloud/tools/jib/cli/buildfile/BuildFiles.java,
  toBuildFileSpec(), approx L47-L56.
- Core relevance: CLI buildfile parsing is key entrypoint for Jib CLI users.
- Bug type: input validation / config parsing.
- Proposed change: Disable undefined-variable exceptions in StringSubstitutor.
- Trigger conditions: Build file has a placeholder not provided at runtime.
- Expected symptom: Empty strings in config (image names, paths), leading to confusing errors.
- Why it's hard: Parse succeeds; errors appear later, far from source.
- Static-analysis discoverability: Low.
- Suggested detection: CLI test where placeholder is missing and should fail fast.
- Rank: Exercise value 4/5, Stealth 5/5, Scorability 4/5.

## B29 — Relative layer paths resolved against wrong root
- Location: jib-cli/src/main/java/com/google/cloud/tools/jib/cli/buildfile/BuildFiles.java,
  toJibContainerBuilder(), approx L99-L103.
- Core relevance: CLI layer generation is the main CLI data path.
- Bug type: correctness / path resolution.
- Proposed change: Use buildFilePath.getParent() instead of projectRoot when calling
  Layers.toLayers(...).
- Trigger conditions: Build file located in a subdirectory or projectRoot differs from
  buildfile path.
- Expected symptom: Missing or wrong files in container layers.
- Why it's hard: Only certain layouts; error looks like missing files.
- Static-analysis discoverability: Medium.
- Suggested detection: CLI integration test with buildfile in subdirectory.
- Rank: Exercise value 4/5, Stealth 4/5, Scorability 4/5.

## B30 — Platform parsing swaps OS and architecture (Maven)
- Location: jib-maven-plugin/src/main/java/com/google/cloud/tools/jib/maven/
  JibPluginConfiguration.java, PlatformParameters.of(), approx L141-L149.
- Core relevance: Maven plugin is a primary entrypoint; platform selection is core for
  multi-platform builds.
- Bug type: correctness / config parsing.
- Proposed change: Assign matcher.group(1) to architecture and group(2) to os.
- Trigger conditions: Users configure from.platforms (e.g., "linux/amd64").
- Expected symptom: Wrong platform selection, likely falling back to first image.
- Why it's hard: Only for explicit platforms; failure manifests later as wrong image.
- Static-analysis discoverability: Medium.
- Suggested detection: Maven plugin tests with explicit platform configuration.
- Rank: Exercise value 4/5, Stealth 4/5, Scorability 5/5.

# Top 10 recommended set
- B04 — High-value concurrency race in core base image pulling; great nondeterminism lesson.
- B10 — Stale cache from timestamp mix-up; subtle correctness + caching interplay.
- B22 — Security/reliability regression from tiny boolean change; highly scorable.
- B06 — Wrong platform selection for docker load; core-path, hard to trace.
- B07 — Entrypoint/CMD inheritance bug; classic contract drift.
- B19 — Cross-repo mount logic regression; performance bug in hot path.
- B21 — Read-only auth mistakenly requesting push scope; real-world credentials issue.
- B29 — CLI path resolution root mix-up; subtle user-facing correctness.
- B27 — addLayer path resolution uses full path; realistic API misuse.
- B30 — Maven platform parsing swap; config parsing edge-case in major entrypoint.
