
## 2026-11-23 Unlimited stack size
- khoaapilibs: `khoa.api.stack.KhoaStackLimit.enable()` lifts the 99 cap (max_stack_size component codec, ItemStack count codec, Container default) up to 1,000,000,000. Opt-in. Mixins: DataComponentsStackSizeMixin, ItemStackCountMixin (redirect ExtraCodecs.intRange in lambda$static$1), ContainerStackLimitMixin; config khoaapi.mixins.json.
- This mod calls enable() in onInitialize and depends on khoaapi (libs/KhoaAPILibs-1.0.0.jar).
- Verified in dev client: mixins load, max_stack_size codec accepts 1000, rejects 2e9, Container.getMaxStackSize = 1e9. NOT verified: stack count codec, /give in a world, save/load, chest/shulker.
