<template>
    <section>
        <VueDraggable
            :class="{
                'container-atom-list': true,
                readonly: !reactiveData.editable
            }"
            :data-baseos="container.baseOS || container.classType"
            v-model="mainAtomList"
            v-bind="dragOptions"
            :move="checkMove"
        >
            <atom
                @atom-skip-change="handleAtomSkipChange"
                v-for="(atom, index) in mainAtomList"
                :key="atom.id"
                :stage="stage"
                :container="container"
                :atom="atom"
                :stage-index="stageIndex"
                :container-index="containerIndex"
                :container-group-index="containerGroupIndex"
                :atom-index="getAtomIndex(atom)"
                :container-disabled="containerDisabled"
                :is-waiting="isWaiting"
                :is-last-atom="index === mainAtomList.length - 1 && !hasHookAtom"
                :prev-atom="index > 0 ? mainAtomList[index - 1] : null"
                @insert-after="handleInsertAfter"
                @[COPY_EVENT_NAME]="handleCopy"
                @[DELETE_EVENT_NAME]="handleDelete"
            />

            <span
                v-if="reactiveData.editable"
                :class="{
                    'add-atom-entry': true,
                    'block-add-entry': mainAtomList.length === 0,
                    'row-add-entry': mainAtomList.length > 0
                }"
                @click="editAtom(mainAtomList.length - 1, true)"
            >
                <i class="add-plus-icon" />
                <span
                    v-if="mainAtomList.length > 0"
                    class="add-atom-label"
                >{{ t("addAtom") }}</span>
                <template v-else>
                    <span class="add-atom-label">{{ t("addAtom") }}</span>
                    <Logo
                        class="atom-invalid-icon"
                        name="exclamation-triangle-shape"
                    />
                </template>
            </span>
            <span
                v-if="hookToggleSegment === 'main'"
                :style="`top: ${hookToggleTop}`"
                :class="hookToggleCls"
                @click.stop="togglePostAction"
                v-bk-tooltips="hookToggleTips"
            >
                <logo
                    class="toggle-post-action-icon"
                    size="6"
                    name="angle-down"
                ></logo>
            </span>
        </VueDraggable>
        <div
            v-if="hasPostSteps"
            :class="{
                'job-post-zone': true,
                'is-exec-detail': isExecDetail,
                'is-open': postStepsVisible
            }"
        >
            <div
                class="job-post-zone-header"
                @click.stop="togglePostSteps"
            >
                <Logo
                    v-if="isExecDetail"
                    class="job-post-zone-toggle-icon"
                    size="10"
                    name="angle-down"
                />
                <span
                    class="job-post-zone-title"
                    v-bk-tooltips="postStepsTips"
                >
                    <span class="job-post-zone-title-text">{{ t("jobPostSteps") }}</span>
                    <span class="job-post-zone-summary">{{ t("jobPostStepsCount", [postStepCount]) }}</span>
                    <span
                        v-if="isExecDetail && postStepFailedCount > 0"
                        class="job-post-zone-fail"
                    >· {{ t("jobPostStepsFailed", [postStepFailedCount]) }}</span>
                </span>
            </div>
            <VueDraggable
                v-show="postStepsVisible"
                :class="{
                    'container-atom-list': true,
                    'job-post-atom-list': true,
                    readonly: !reactiveData.editable
                }"
                :data-baseos="container.baseOS || container.classType"
                v-model="postAtomList"
                v-bind="postDragOptions"
                :move="checkMove"
            >
                <atom
                    @atom-skip-change="handleAtomSkipChange"
                    v-for="(atom, index) in postAtomList"
                    :key="atom.id"
                    :stage="stage"
                    :container="container"
                    :atom="atom"
                    :stage-index="stageIndex"
                    :container-index="containerIndex"
                    :container-group-index="containerGroupIndex"
                    :atom-index="getAtomIndex(atom)"
                    :container-disabled="containerDisabled"
                    :is-waiting="isWaiting"
                    :is-last-atom="index === postAtomList.length - 1 && !hasHookAtom"
                    :prev-atom="index > 0 ? postAtomList[index - 1] : null"
                    @insert-after="handleInsertAfter"
                    @[COPY_EVENT_NAME]="handleCopy"
                    @[DELETE_EVENT_NAME]="handleDelete"
                />
                <span
                    v-if="reactiveData.editable"
                    class="add-atom-entry add-post-step-entry"
                    @click="editAtom(container.elements.length - 1, true, true)"
                >
                    <i class="add-plus-icon" />
                    <span class="add-atom-label">{{ t("addJobPostStep") }}</span>
                </span>
                <span
                    v-if="hookToggleSegment === 'post'"
                    :style="`top: ${hookToggleTop}`"
                    :class="hookToggleCls"
                    @click.stop="togglePostAction"
                    v-bk-tooltips="hookToggleTips"
                >
                    <logo
                        class="toggle-post-action-icon"
                        size="6"
                        name="angle-down"
                    ></logo>
                </span>
            </VueDraggable>
        </div>
    </section>
</template>

<script>
    import { VueDraggable } from "vue-draggable-plus"
    import Atom from "./Atom"
    import Logo from "./Logo"
    import {
        ATOM_ADD_EVENT_NAME,
        COPY_EVENT_NAME,
        DELETE_EVENT_NAME,
        QUALITY_IN_ATOM_CODE,
        QUALITY_OUT_ATOM_CODE,
        STATUS_MAP,
    } from "./constants"
    import { localeMixins } from "./locale"
    import { eventBus } from "./util"
    const JOB_POST_STEP_FAILED_STATUS = [
        STATUS_MAP.FAILED,
        STATUS_MAP.TERMINATE,
        STATUS_MAP.EXEC_TIMEOUT,
        STATUS_MAP.HEARTBEAT_TIMEOUT,
        STATUS_MAP.QUEUE_TIMEOUT,
    ]
    export default {
        name: "AtomList",
        components: {
            VueDraggable,
            Logo,
            Atom,
        },
        inject: ["reactiveData", "emitPipelineChange"],
        mixins: [localeMixins],
        props: {
            stage: {
                type: Object,
                required: true,
            },
            container: {
                type: Object,
                required: true,
            },
            stageIndex: {
                type: Number,
                required: true,
            },
            containerIndex: {
                type: Number,
                required: true,
            },
            containerGroupIndex: Number,
            containerStatus: String,
            containerDisabled: Boolean,
            handleChange: {
                type: Function,
                required: true,
            },
        },
        data () {
            return {
                atomMap: {},
                showPostAction: false,
                showPostSteps: null,
                DELETE_EVENT_NAME,
                COPY_EVENT_NAME,
            }
        },
        computed: {
            isWaiting () {
                return this.containerStatus === STATUS_MAP.PREPARE_ENV
            },
            isInstanceEditable () {
                return (
                    !this.reactiveData.editable
                    && this.pipeline
                    && this.pipeline.instanceFromTemplate
                )
            },
            hasHookAtom () {
                return this.container.elements.some(this.isHookAtom)
            },
            hookToggleTips () {
                return this.t(`${this.showPostAction ? "fold" : "open"}POST`)
            },
            isExecDetail () {
                return !!this.reactiveData.isExecDetail
            },
            hasPostSteps () {
                return this.container.elements.some(this.isJobPostStep)
            },
            postStepsVisible () {
                if (!this.isExecDetail) return true
                const isLocated = this.container.elements.some(
                    (atom) => this.isJobPostStep(atom) && (atom.locateActive || atom.locateHighlightActive)
                )
                if (isLocated) return true
                return !!this.showPostSteps
            },
            postStepCount () {
                return this.container.elements.filter(
                    (atom) => this.isJobPostStep(atom) && !this.isHookAtom(atom)
                ).length
            },
            postStepFailedCount () {
                return this.container.elements.filter(
                    (atom) => this.isJobPostStep(atom) && JOB_POST_STEP_FAILED_STATUS.includes(atom.status)
                ).length
            },
            postStepsTips () {
                return {
                    content: [
                        ["jobPostStepsTipsWhenLabel", "jobPostStepsTips1"],
                        ["jobPostStepsTipsIsolationLabel", "jobPostStepsTips2"],
                        ["jobPostStepsTipsUsageLabel", "jobPostStepsTips3"],
                    ].map(([label, text]) => `<b>${this.t(label)}</b>&nbsp;&nbsp;${this.t(text)}`).join("<br/>"),
                    maxWidth: 360,
                    allowHTML: true,
                }
            },
            hookToggleSegment () {
                const firstHook = this.container.elements.find(this.isHookAtom)
                if (!firstHook) return ""
                return this.isJobPostStep(firstHook) ? "post" : "main"
            },
            hookToggleCls () {
                return {
                    "post-action-arrow": true,
                    [this.postActionStatus]: true,
                    "post-action-arrow-show": this.showPostAction,
                }
            },
            hookToggleTop () {
                const isPost = this.hookToggleSegment === "post"
                const segment = this.container.elements.filter(
                    (atom) => this.isJobPostStep(atom) === isPost
                )
                const firstHookIndex = segment.findIndex(this.isHookAtom)
                if (firstHookIndex > -1) {
                    const hookToggleSize = 7
                    const top = segment.slice(0, firstHookIndex).reduce(
                        (sum, atom) => sum + (this.isQualityGate(atom) ? 35 : 53),
                        0
                    )
                    return `${top - hookToggleSize}px`
                }
                return 0
            },
            mainAtomList: {
                get () {
                    return this.getVisibleAtoms(false)
                },
                set (atoms) {
                    this.handleChange(this.container, {
                        elements: [
                            ...atoms,
                            ...this.container.elements.filter(this.isJobPostStep),
                        ],
                    })
                },
            },
            postAtomList: {
                get () {
                    return this.getVisibleAtoms(true)
                },
                set (atoms) {
                    this.handleChange(this.container, {
                        elements: [
                            ...this.container.elements.filter((atom) => !this.isJobPostStep(atom)),
                            ...atoms,
                        ],
                    })
                },
            },
            postActionStatus () {
                if (this.hasHookAtom) {
                    const postAtoms = this.container.elements.filter(this.isHookAtom)
                    for (let i = 0; i < postAtoms.length; i++) {
                        const atom = postAtoms[i]
                        switch (atom.status) {
                            case STATUS_MAP.FAILED:
                            case STATUS_MAP.CANCELED:
                                return atom.status
                            case STATUS_MAP.SUCCEED:
                                if (i === postAtoms.length - 1) {
                                    return atom.status
                                }
                                break
                            case STATUS_MAP.RUNNING:
                                return atom.status
                        }
                    }
                }
                return ""
            },
            dragOptions () {
                return {
                    group: "pipeline-atom",
                    ghostClass: "sortable-ghost-atom",
                    chosenClass: "sortable-chosen-atom",
                    animation: 130,
                    disabled: !this.reactiveData.editable,
                }
            },
            postDragOptions () {
                return {
                    ...this.dragOptions,
                    group: "pipeline-post-atom",
                }
            },
        },
        methods: {
            isJobPostStep (atom) {
                return atom?.additionalOptions?.jobPostStepFlag === true
            },
            getVisibleAtoms (isPost) {
                return this.container.elements
                    .filter((atom) => this.isJobPostStep(atom) === isPost
                        && (!this.isHookAtom(atom) || this.showPostAction))
                    .map((atom) => {
                        if (!atom.atomCode) {
                            atom.atomCode = atom["@type"]
                        }
                        return atom
                    })
            },
            getAtomIndex (atom) {
                return this.container.elements.indexOf(atom)
            },
            isHookAtom (atom) {
                try {
                    return !!atom.additionalOptions?.elementPostInfo
                } catch (error) {
                    return false
                }
            },
            isQualityGate (atom) {
                try {
                    return [QUALITY_IN_ATOM_CODE, QUALITY_OUT_ATOM_CODE].includes(
                        atom.atomCode
                    )
                } catch (error) {
                    return false
                }
            },
            handleCopy ({ elementIndex, element }) {
                const newElements = [...this.container.elements]
                newElements.splice(elementIndex + 1, 0, element)
                this.handleChange({
                    ...this.container,
                    elements: newElements,
                })
            },
            handleInsertAfter ({ elementIndex }) {
                this.editAtom(elementIndex, true, this.isJobPostStep(this.container.elements[elementIndex]))
            },
            handleDelete ({ elementIndex }) {
                const newElements = [...this.container.elements]
                newElements.splice(elementIndex, 1)
                this.handleChange({
                    ...this.container,
                    elements: newElements,
                })
            },
            handleAtomSkipChange ({ elementIndex, canElementSkip }) {
                const newElements = [...this.container.elements]
                newElements[elementIndex] = {
                    ...newElements[elementIndex],
                    canElementSkip,
                }
                this.handleChange({
                    ...this.container,
                    elements: newElements,
                })
            },
            checkMove (event) {
                const dragContext = event.draggedContext || {}
                const element = dragContext.element || {}
                const atomCode = element.atomCode || ""
                const os = element.os || []
                const isTriggerAtom = element.category === "TRIGGER"

                const to = event.to || {}
                const dataSet = to.dataset || {}
                const baseOS = dataSet.baseos || ""
                const isJobTypeOk
                    = os.includes(baseOS)
                        || (os.length <= 0 && (!baseOS || baseOS === "normal"))
                return (
                    !!atomCode
                    && ((isTriggerAtom && baseOS === "trigger")
                        || (!isTriggerAtom && isJobTypeOk)
                        || (!isTriggerAtom
                            && baseOS !== "trigger"
                            && os.length <= 0
                            && element.buildLessRunFlag))
                )
            },
            editAtom (atomIndex, isAdd, isPostStep = false) {
                const { stageIndex, containerIndex, container } = this
                const editAction = isAdd ? ATOM_ADD_EVENT_NAME : DELETE_EVENT_NAME
                eventBus.$emit(editAction, {
                    container,
                    atomIndex,
                    stageIndex,
                    containerIndex,
                    isPostStep,
                })
            },
            togglePostSteps () {
                if (this.isExecDetail) {
                    this.showPostSteps = !this.postStepsVisible
                }
            },
            togglePostAction () {
                this.showPostAction = !this.showPostAction
            },
            expandPostAction () {
                this.showPostAction = true
            },
        },
    }
</script>

<style lang="scss">
@import "./conf";
.bk-pipeline .job-post-zone {
  position: relative;
  margin: 8px -8px 8px;
  padding: 8px 7px;
  background: #f0f1f5;
  border: 1px dashed #dcdee5;
  border-radius: 2px;
  .job-post-zone-header {
    position: relative;
    display: flex;
    align-items: center;
    height: 22px;
    padding-left: 32px;
    &::before {
      content: "";
      position: absolute;
      left: 23px;
      top: -17px;
      bottom: -3px;
      width: 2px;
      background: $fontLighterColor;
      z-index: 2;
      pointer-events: none;
    }
  }
  &.is-open .job-post-zone-header {
    margin-bottom: 8px;
  }
  .job-post-zone-title {
    display: inline-flex;
    align-items: center;
    gap: 4px;
    font-size: 14px;
    font-weight: 700;
    line-height: 22px;
    color: #4d4f56;
    cursor: help;
    &:hover {
      color: $primaryColor;
      .job-post-zone-title-text {
        border-bottom-color: $primaryColor;
      }
    }
  }
  .job-post-zone-title-text {
    border-bottom: 1px solid transparent;
  }
  .job-post-zone-summary {
    font-size: 12px;
    font-weight: 400;
    line-height: 20px;
    color: #979ba5;
  }
  .job-post-zone-fail {
    font-size: 12px;
    font-weight: 400;
    color: $dangerColor;
  }
  .job-post-zone-toggle-icon {
    position: absolute;
    left: 19px;
    top: 6px;
    color: #979ba5;
    transform: rotate(-90deg);
    transition: transform 0.2s ease;
    z-index: 3;
  }
  &.is-open .job-post-zone-toggle-icon {
    transform: rotate(0);
  }
  &.is-exec-detail {
    .job-post-zone-header {
      cursor: pointer;
      &::before {
        bottom: auto;
        height: 22px;
      }
    }
    &.is-open .job-post-zone-header::before {
      height: auto;
      bottom: -3px;
      top: 18px;
    }
  }
  .job-post-atom-list > .bk-pipeline-atom:first-child::before {
    top: -11px;
    height: 13px;
  }
  .job-post-atom-list > .bk-pipeline-atom.has-job-post-when:first-child {
    margin-top: 48px;
    &::before {
      top: -51px;
      height: 53px;
    }
  }
  .job-post-atom-list .add-post-step-entry::before {
    display: none;
  }
}
.container-atom-list {
  .add-atom-entry.row-add-entry,
  .add-atom-entry.add-post-step-entry {
    position: relative;
    left: auto;
    bottom: auto;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 4px;
    height: 36px;
    font-size: 14px;
    color: #979ba5;
    background-color: #fff;
    border: 1px dashed $fontLighterColor;
    border-radius: 2px;
    transition: all 0.15s;
    .add-plus-icon {
      @include add-plus-icon(currentColor, currentColor, transparent, 14px, true);
      @include add-plus-icon-hover(transparent, currentColor, currentColor);
    }
    &:hover {
      color: $primaryColor;
      border-color: $primaryColor;
      background-color: #eff5ff;
    }
  }
  .add-atom-entry.row-add-entry::before {
    content: "";
    position: absolute;
    top: -12px;
    left: 22px;
    width: 2px;
    height: 12px;
    background: $fontLighterColor;
  }
}
.container-atom-list {
  position: relative;
  z-index: 3;

  .sortable-ghost-atom {
    opacity: 0.5;
  }
  .sortable-chosen-atom {
    transform: scale(1);
  }
  .add-atom-entry {
    position: absolute;
    bottom: -10px;
    left: calc(50% - 9px);
    cursor: pointer;
    z-index: 3;
    .add-plus-icon {
      @include add-plus-icon(
        $fontLighterColor,
        $fontLighterColor,
        white,
        18px,
        true
      );
      @include add-plus-icon-hover($primaryColor, $primaryColor, white);
    }
    &.block-add-entry {
      display: flex;
      flex-direction: row;
      align-items: center;
      height: $itemHeight;
      margin: 0 0 11px 0;
      background-color: #fff;
      border-radius: 2px;
      font-size: 14px;
      transition: all 0.4s ease-in-out;
      z-index: 2;
      position: static;
      padding-right: 12px;
      border-style: dashed;
      color: $dangerColor;
      border-color: $dangerColor;
      border-width: 1px;
      .add-atom-label {
        flex: 1;
        color: $borderWeightColor;
      }
      .add-plus-icon {
        margin: 12px 13px;
      }
      &:before,
      &:after {
        display: none;
      }
    }

    &:hover {
      border-color: $primaryColor;
      color: $primaryColor;
    }
  }
  .post-action-arrow {
    position: relativecd;
    display: flex;
    align-items: center;
    justify-content: center;
    position: absolute;
    height: 14px;
    width: 14px;
    border: 1px solid $unexecColor;
    color: $unexecColor;
    border-radius: 50%;
    background: white !important;
    top: -7px;
    left: 17px;
    z-index: 3;
    font-weight: bold;
    .toggle-post-action-icon {
      display: block;
      transition: all 0.5s ease;
    }
    &.post-action-arrow-show {
      .toggle-post-action-icon {
        transform: rotate(180deg);
      }
    }
    &::after {
      content: "";
      position: absolute;
      width: 2px;
      height: 6px;
      background-color: $unexecColor;
      left: 5px;
      top: -6px;
    }

    &.FAILED {
      border-color: $dangerColor;
      color: $dangerColor;
      &::after {
        background-color: $dangerColor;
      }
    }
    &.CANCELED {
      border-color: $warningColor;
      color: $warningColor;
      &::after {
        background-color: $warningColor;
      }
    }

    &.SUCCEED {
      border-color: $successColor;
      color: $successColor;
      &::after {
        background-color: $successColor;
      }
    }
    &.RUNNING {
      border-color: $primaryColor;
      color: $primaryColor;
      &::after {
        background-color: $primaryColor;
      }
    }
  }
}
</style>
