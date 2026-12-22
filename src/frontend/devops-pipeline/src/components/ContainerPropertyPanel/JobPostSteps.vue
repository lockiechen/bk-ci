<template>
    <accordion
        show-checkbox
        show-content
        key="jobPostSteps"
    >
        <header
            class="var-header"
            slot="header"
        >
            <span>
                {{ t('editPage.jobPostSteps') }}
                <i
                    class="bk-icon icon-info-circle job-post-steps-info"
                    v-bk-tooltips="postStepsTips"
                    @click.stop
                />
            </span>
            <i
                class="devops-icon icon-angle-down"
                style="display:block"
            ></i>
        </header>
        <div slot="content">
            <ul
                v-if="postSteps.length"
                class="job-post-steps-list"
            >
                <li
                    v-for="step in postSteps"
                    :key="step.id"
                    class="job-post-steps-item"
                >
                    <span class="job-post-steps-name">{{ step.name || t('editPage.pendingAtom') }}</span>
                    <span
                        v-if="getRunWhenText(step)"
                        class="job-post-steps-when"
                    >{{ getRunWhenText(step) }}</span>
                </li>
            </ul>
            <template v-else>
                <p class="job-post-steps-desc">{{ t('editPage.jobPostStepsDesc') }}</p>
                <p class="job-post-steps-desc">{{ t('editPage.jobPostStepsDesc2') }}</p>
            </template>
            <span
                class="job-post-steps-action"
                v-bk-tooltips="{ content: t('editPage.jobPostStepLimitTips', [postAtomLimit]), disabled: !isReachLimit }"
            >
                <bk-button
                    class="job-post-steps-button"
                    text
                    theme="primary"
                    icon="plus-circle"
                    :disabled="disabled || isReachLimit"
                    @click="addPostStep"
                >
                    {{ t('editPage.addJobPostStep') }}
                </bk-button>
            </span>
        </div>
    </accordion>
</template>

<script>
    import { computed } from 'vue'
    import useInstance from '@/hook/useInstance'
    import Accordion from '@/components/atomFormField/Accordion'
    import { JOB_POST_RUN_WHEN_VALUES, normalizeJobPostRunWhen } from '@/utils/pipelineConst'

    export default {
        name: 'job-post-steps',
        components: {
            Accordion
        },
        props: {
            container: {
                type: Object,
                required: true
            },
            stageIndex: Number,
            containerIndex: Number,
            disabled: Boolean
        },
        setup (props) {
            const { proxy, t } = useInstance()
            const postAtomLimit = computed(() => proxy.$store.state.atom.pipelineLimit.postAtomLimit ?? 5)
            const postSteps = computed(() => (props.container.elements ?? [])
                .filter(element => element.additionalOptions?.jobPostStepFlag === true && !element.additionalOptions?.elementPostInfo))
            const isReachLimit = computed(() => postSteps.value.length >= postAtomLimit.value)
            const postStepsTips = computed(() => ({
                content: [t('editPage.jobPostStepsDesc'), t('editPage.jobPostStepsDesc2')].join('<br/>'),
                allowHTML: true,
                maxWidth: 360
            }))
            const RUN_WHEN_LABEL = {
                ON_SUCCESS: 'storeMap.jobPostRunWhenSuccess',
                ON_FAILURE: 'storeMap.jobPostRunWhenFailure',
                ON_CANCEL: 'storeMap.jobPostRunWhenCancel'
            }
            function getRunWhenText (step) {
                const runWhen = normalizeJobPostRunWhen(step.additionalOptions?.runWhen)
                if (!runWhen || runWhen.length === JOB_POST_RUN_WHEN_VALUES.length) return ''
                return runWhen.map(item => t(RUN_WHEN_LABEL[item])).join(' · ')
            }
            function addPostStep () {
                if (props.disabled || isReachLimit.value) return
                proxy.$store.dispatch('atom/addAtom', {
                    stageIndex: props.stageIndex,
                    containerIndex: props.containerIndex,
                    container: props.container,
                    atomIndex: props.container.elements.length - 1,
                    isPostStep: true
                })
            }

            return {
                t,
                postAtomLimit,
                postSteps,
                postStepsTips,
                isReachLimit,
                getRunWhenText,
                addPostStep
            }
        }
    }
</script>

<style lang="scss" scoped>
    .job-post-steps-info {
        margin-left: 4px;
        color: #979BA5;
        cursor: pointer;
    }
    .job-post-steps-desc {
        font-size: 12px;
        line-height: 22px;
        color: #979BA5;
    }
    .job-post-steps-list {
        margin: 0;
        padding: 0;
        list-style: none;
    }
    .job-post-steps-item {
        display: flex;
        align-items: center;
        justify-content: space-between;
        gap: 8px;
        padding: 8px 10px;
        margin-bottom: 6px;
        background: #FAFBFD;
        border: 1px solid #DCDEE5;
        border-radius: 2px;
    }
    .job-post-steps-name {
        font-size: 13px;
        color: #63656E;
        overflow: hidden;
        text-overflow: ellipsis;
        white-space: nowrap;
    }
    .job-post-steps-when {
        flex-shrink: 0;
        height: 18px;
        padding: 0 6px;
        font-size: 12px;
        line-height: 18px;
        color: #63656E;
        background: #F0F1F5;
        border-radius: 2px;
    }
    .job-post-steps-action {
        display: flex;
        width: fit-content;
        margin: 16px auto 0;
    }
    .job-post-steps-button {
        font-size: 12px;
    }
</style>
