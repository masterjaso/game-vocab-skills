# Sources and scope

This adaptation preserves the game-development vocabulary from the source list and adds related terms. The cited posts are the source of the vocabulary. The technical references below support selected definitions, measurements, and implementation details. [Original game-development vocabulary list](https://x.com/i/status/2129076297951322265), [Earlier vocabulary post](https://x.com/i/status/2128224903812006072)

## Specifications and industry guidance

- Skill packaging follows the Agent Skills format and its on-demand reference model. [Agent Skills specification](https://agentskills.io/specification)
- Xbox guidance covers text sizing and contrast, alternatives for visual and audio cues, input, subtitles, motion settings, and photosensitivity. Apply the requirements and guidance for the project's actual platforms. [Xbox Accessibility Guidelines](https://learn.microsoft.com/en-us/xbox/accessibility/guidelines)
- Khronos defines the glTF material channels and texture treatment. ITU-R BS.1770 defines how to measure programme loudness and true peak. Delivery targets for an interactive mix come from the applicable platform or brief. [glTF 2.0 materials](https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html#materials), [ITU-R BS.1770](https://www.itu.int/rec/R-REC-BS.1770-5-202311-I)
- For UI wait-time heuristics, use Nielsen's published guidance. For frame capture, check the tools' own measurement points and label the statistics used. [Nielsen's response-time guidance](https://www.nngroup.com/articles/response-times-3-important-limits/), [PresentMon output metrics](https://github.com/GameTechDev/PresentMon/blob/main/README-ConsoleApplication.md#csv-columns)

## Technical references

- Compare concurrency guarantees and application retry behavior with the original linearizability paper and the AWS engineering write-up on idempotent APIs. Use GGPO as a reference for one rollback implementation. [Herlihy and Wing](https://www.cs.columbia.edu/~wing/publications/HerlihyWing90.pdf), [AWS Builders' Library](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/), [GGPO](https://github.com/pond3r/ggpo)
- For lighting and color, consult the path-tracing text, Khronos ray-tracing guidance, and ACES documentation. [Physically Based Rendering](https://pbr-book.org/4ed/Light_Transport_I_Surface_Reflection/Path_Tracing), [Khronos Vulkan guide](https://docs.vulkan.org/guide/latest/extensions/ray_tracing.html), [ACES system overview](https://docs.acescentral.com/background/overview/)
- For engine implementation, use the project's versioned documentation and verify the compiled or exported target. [Godot archive and versioned docs](https://godotengine.org/download/archive/)
