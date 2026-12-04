<script setup lang="ts">
import { ref, computed, onMounted, onBeforeUnmount, watch, inject, nextTick } from 'vue'
import { useDashboardStore } from '../stores/dashboard'
import type { ChannelType, ChannelConfig, NotificationSettings, NotificationTriggerRules, AlarmSeverityLevel } from '../types'
import {
  THERMOCOUPLE_TYPES,
  VOLTAGE_RANGES,
  TERMINAL_CONFIGS,
  CURRENT_RANGES,
  RTD_TYPES,
  BRIDGE_CONFIGS,
  DEFAULT_THERMOCOUPLE_CONFIG,
  DEFAULT_VOLTAGE_INPUT_CONFIG,
  DEFAULT_CURRENT_INPUT_CONFIG,
  DEFAULT_RTD_CONFIG,
  DEFAULT_DIGITAL_INPUT_CONFIG,
  DEFAULT_DIGITAL_OUTPUT_CONFIG,
} from '../types/modules'
import { useMqtt } from '../composables/useMqtt'
import { useProjectManager } from '../composables/useProjectManager'
import { useProjectFiles } from '../composables/useProjectFiles'
import { useSafety } from '../composables/useSafety'
import { useTagDependencies } from '../composables/useTagDependencies'
import { useBackendScripts } from '../composables/useBackendScripts'
import { useAuth } from '../composables/useAuth'
import ModbusDeviceConfig from './ModbusDeviceConfig.vue'
import RestApiDeviceConfig from './RestApiDeviceConfig.vue'
import OpcUaDeviceConfig from './OpcUaDeviceConfig.vue'
import EtherNetIPDeviceConfig from './EtherNetIPDeviceConfig.vue'
import CompactFieldpointDeviceConfig from './CompactFieldpointDeviceConfig.vue'
import GcNodeDeviceConfig from './GcNodeDeviceConfig.vue'

const store = useDashboardStore()
const tagDeps = useTagDependencies()
const backendScripts = useBackendScripts()
const { isAdmin } = useAuth()

// =============================================================================
// NI Module Type Mapping
// =============================================================================
// Strict mapping of NI module product types to channel types.
// This is the authoritative source for determining channel types - we don't rely
// on backend data alone. The module's product_type determines the type.
//
// For combo modules (e.g., NI 9207 with both voltage and current inputs),
// use the channel's physical name (ai vs ci) to determine type.
// =============================================================================

interface ModuleTypeInfo {
  channel_type: string       // Primary channel type for this module
  category: string           // Category for grouping/defaults
  alt_channel_type?: string  // For combo modules: alternative type based on channel name
  alt_category?: string      // For combo modules: alternative category
  alt_prefix?: string        // For combo modules: channel prefix that uses alt type (e.g., "ci" for current)
  alt_index_start?: number   // For combo modules: channel index where alt type starts (e.g., 8 for NI 9207 ai8+)
  // For fixed-direction DI+DO combo modules: per-line direction comes from what
  // discovery reported (DAQmx di_lines vs do_lines), not from the module table.
  digital_direction_from_discovery?: boolean
  // Bidirectional DIO module (NI 9401/9402/9403): each line is imported ONCE as
  // digital_input, flagged `bidirectional`, and the user picks DI/DO afterwards.
  bidirectional?: boolean
}

const NI_MODULE_TYPES: Record<string, ModuleTypeInfo> = {
  // ===== DIGITAL INPUT MODULES =====
  // NI 9375: 16 DI + 16 DO combo — each line's direction is taken from discovery
  'NI 9375': { channel_type: 'digital_input', category: 'digital', digital_direction_from_discovery: true },
  'NI 9411': { channel_type: 'digital_input', category: 'digital' },   // 6-ch DI, differential
  'NI 9421': { channel_type: 'digital_input', category: 'digital' },   // 8-ch DI, 24V sinking
  'NI 9422': { channel_type: 'digital_input', category: 'digital' },   // 8-ch DI, 24-60V sinking
  'NI 9423': { channel_type: 'digital_input', category: 'digital' },   // 8-ch DI, TTL
  'NI 9425': { channel_type: 'digital_input', category: 'digital' },   // 32-ch DI, 24V sourcing (Spring)
  'NI 9426': { channel_type: 'digital_input', category: 'digital' },   // 32-ch DI, 24V sinking
  'NI 9435': { channel_type: 'digital_input', category: 'digital' },   // 4-ch universal DI

  // ===== DIGITAL OUTPUT MODULES =====
  'NI 9470': { channel_type: 'digital_output', category: 'digital' },  // 8-ch DO, 24V sourcing
  'NI 9472': { channel_type: 'digital_output', category: 'digital' },  // 8-ch DO, 24V sourcing
  'NI 9474': { channel_type: 'digital_output', category: 'digital' },  // 8-ch DO, 5-30V sourcing
  'NI 9475': { channel_type: 'digital_output', category: 'digital' },  // 8-ch DO, 60V sinking
  'NI 9476': { channel_type: 'digital_output', category: 'digital' },  // 32-ch DO, 24V sourcing
  'NI 9477': { channel_type: 'digital_output', category: 'digital' },  // 32-ch DO, 60V sinking
  'NI 9478': { channel_type: 'digital_output', category: 'digital' },  // 16-ch DO, 24V sourcing

  // ===== BIDIRECTIONAL DIGITAL I/O MODULES =====
  // Direction is user-configured after import (DIO badge + DI/DO selector);
  // imported as input by default.
  'NI 9401': { channel_type: 'digital_input', category: 'digital', bidirectional: true },   // 8-ch bidirectional DIO
  'NI 9402': { channel_type: 'digital_input', category: 'digital', bidirectional: true },   // 4-ch bidirectional DIO
  'NI 9403': { channel_type: 'digital_input', category: 'digital', bidirectional: true },   // 32-ch bidirectional TTL

  // ===== ANALOG INPUT - VOLTAGE =====
  'NI 9201': { channel_type: 'voltage_input', category: 'voltage' },   // 8-ch ±10V
  'NI 9202': { channel_type: 'voltage_input', category: 'voltage' },   // 16-ch ±10V
  'NI 9205': { channel_type: 'voltage_input', category: 'voltage' },   // 32-ch ±10V
  'NI 9206': { channel_type: 'voltage_input', category: 'voltage' },   // 16-ch simultaneous ±10V
  'NI 9215': { channel_type: 'voltage_input', category: 'voltage' },   // 4-ch simultaneous ±10V
  'NI 9220': { channel_type: 'voltage_input', category: 'voltage' },   // 16-ch ±10V
  'NI 9221': { channel_type: 'voltage_input', category: 'voltage' },   // 8-ch ±60V
  'NI 9222': { channel_type: 'voltage_input', category: 'voltage' },   // 4-ch simultaneous ±10V
  'NI 9223': { channel_type: 'voltage_input', category: 'voltage' },   // 4-ch high-speed ±10V
  'NI 9229': { channel_type: 'voltage_input', category: 'voltage' },   // 4-ch ±60V isolated
  'NI 9239': { channel_type: 'voltage_input', category: 'voltage' },   // 4-ch ±10V universal

  // ===== ANALOG INPUT - CURRENT =====
  'NI 9203': { channel_type: 'current_input', category: 'current' },   // 8-ch ±20mA
  'NI 9208': { channel_type: 'current_input', category: 'current' },   // 16-ch ±20mA
  'NI 9227': { channel_type: 'current_input', category: 'current' },   // 8-ch ±20mA
  'NI 9246': { channel_type: 'current_input', category: 'current' },   // 3-phase current
  'NI 9247': { channel_type: 'current_input', category: 'current' },   // 3-phase current
  'NI 9253': { channel_type: 'current_input', category: 'current' },   // 8-ch ±20mA

  // ===== ANALOG INPUT - THERMOCOUPLE =====
  'NI 9210': { channel_type: 'thermocouple', category: 'thermocouple' }, // 4-ch TC
  'NI 9211': { channel_type: 'thermocouple', category: 'thermocouple' }, // 4-ch TC
  'NI 9212': { channel_type: 'thermocouple', category: 'thermocouple' }, // 8-ch TC
  'NI 9213': { channel_type: 'thermocouple', category: 'thermocouple' }, // 16-ch TC
  'NI 9214': { channel_type: 'thermocouple', category: 'thermocouple' }, // 16-ch isothermal TC

  // ===== ANALOG INPUT - RTD =====
  'NI 9216': { channel_type: 'rtd', category: 'rtd' },                 // 8-ch RTD
  'NI 9217': { channel_type: 'rtd', category: 'rtd' },                 // 4-ch RTD
  'NI 9226': { channel_type: 'rtd', category: 'rtd' },                 // 8-ch RTD

  // ===== ANALOG INPUT - STRAIN/BRIDGE =====
  'NI 9235': { channel_type: 'strain_input', category: 'strain' },     // 8-ch quarter-bridge
  'NI 9236': { channel_type: 'strain_input', category: 'strain' },     // 8-ch quarter-bridge
  'NI 9237': { channel_type: 'bridge_input', category: 'bridge' },     // 4-ch bridge

  // ===== ANALOG INPUT - IEPE/ACCELEROMETER =====
  'NI 9230': { channel_type: 'iepe_input', category: 'iepe' },         // 3-ch IEPE
  'NI 9231': { channel_type: 'iepe_input', category: 'iepe' },         // 8-ch IEPE
  'NI 9232': { channel_type: 'iepe_input', category: 'iepe' },         // 3-ch IEPE
  'NI 9233': { channel_type: 'iepe_input', category: 'iepe' },         // 4-ch IEPE
  'NI 9234': { channel_type: 'iepe_input', category: 'iepe' },         // 4-ch IEPE
  'NI 9250': { channel_type: 'iepe_input', category: 'iepe' },         // 2-ch IEPE
  'NI 9251': { channel_type: 'iepe_input', category: 'iepe' },         // 2-ch IEPE

  // ===== ANALOG INPUT - UNIVERSAL/MULTI =====
  'NI 9219': { channel_type: 'bridge_input', category: 'bridge' },     // 4-ch universal AI

  // ===== ANALOG OUTPUT - VOLTAGE =====
  'NI 9260': { channel_type: 'voltage_output', category: 'voltage' },   // 4-ch ±10V
  'NI 9262': { channel_type: 'voltage_output', category: 'voltage' },   // 2-ch ±100V
  'NI 9263': { channel_type: 'voltage_output', category: 'voltage' },   // 4-ch ±10V
  'NI 9264': { channel_type: 'voltage_output', category: 'voltage' },   // 16-ch ±10V
  'NI 9269': { channel_type: 'voltage_output', category: 'voltage' },   // 4-ch isolated ±10V

  // ===== ANALOG OUTPUT - CURRENT =====
  'NI 9265': { channel_type: 'current_output', category: 'current' },  // 4-ch 0-20mA
  'NI 9266': { channel_type: 'current_output', category: 'current' },  // 8-ch 0-20mA

  // ===== RELAY MODULES =====
  // Relay modules are digital outputs - NI-DAQmx treats them as DO channels
  'NI 9481': { channel_type: 'digital_output', category: 'relay' },    // 4-ch SPST relay
  'NI 9482': { channel_type: 'digital_output', category: 'relay' },    // 4-ch SPDT relay
  'NI 9485': { channel_type: 'digital_output', category: 'relay' },    // 8-ch SSR

  // ===== COUNTER MODULES =====
  'NI 9361': { channel_type: 'counter_input', category: 'counter' },   // 8-ch counter

  // ===== COMBO MODULES =====
  // NI 9207: 8 voltage + 8 current inputs (ai0-ai7 = voltage, ai8-ai15 = current)
  'NI 9207': {
    channel_type: 'voltage_input',
    category: 'voltage',
    alt_channel_type: 'current_input',
    alt_category: 'current',
    alt_index_start: 8
  },
}

/**
 * Get channel type info from NI module product type.
 * This is the AUTHORITATIVE source for determining channel types.
 *
 * @param productType - Module product type (e.g., "NI 9472", "NI 9472 (Spring)")
 * @param channelName - Physical channel name (e.g., "Mod4/port0/line0", "Mod1/ai0", "Mod1/ci0")
 * @returns { channel_type, category } or null if module not recognized
 */
function getModuleChannelType(
  productType: string,
  channelName?: string,
  discoveredType?: string  // backend-reported per-channel type/category (e.g. 'do', 'digital_output')
): { channel_type: string, category: string } | null {
  // Extract base model number (e.g., "NI 9472" from "NI 9472 (Spring)")
  const match = productType.match(/^(NI\s*\d{4})/i)
  if (!match) return null

  const baseModel = match[1]!.replace(/\s+/g, ' ')  // Normalize spacing
  const moduleInfo = NI_MODULE_TYPES[baseModel]

  if (!moduleInfo) return null

  // Fixed-direction DI+DO combo (NI 9375): the module table can't know which
  // lines are outputs — DAQmx enumerates them separately (di_lines / do_lines)
  // and discovery tags each one. cDAQ reports 'di'/'do' (+ category
  // 'digital_input'/'digital_output'); cRIO reports 'digital_input'/'digital_output'.
  if (moduleInfo.digital_direction_from_discovery && discoveredType) {
    const t = discoveredType.toLowerCase()
    if (t === 'do' || t === 'digital_output') return { channel_type: 'digital_output', category: 'digital' }
    if (t === 'di' || t === 'digital_input') return { channel_type: 'digital_input', category: 'digital' }
  }

  // Check if this is a combo module with alternate type
  if (channelName) {
    // Method 1: Split by channel prefix (e.g., "ai" vs "ci")
    if (moduleInfo.alt_prefix) {
      const channelMatch = channelName.match(/\/([a-z]+)\d+$/i)
      if (channelMatch && channelMatch[1]!.toLowerCase() === moduleInfo.alt_prefix.toLowerCase()) {
        return {
          channel_type: moduleInfo.alt_channel_type || moduleInfo.channel_type,
          category: moduleInfo.alt_category || moduleInfo.category
        }
      }
    }
    // Method 2: Split by channel index (e.g., NI 9207: ai0-ai7 = voltage, ai8-ai15 = current)
    if (moduleInfo.alt_index_start != null) {
      const indexMatch = channelName.match(/(\d+)$/)
      if (indexMatch && parseInt(indexMatch[1]!) >= moduleInfo.alt_index_start) {
        return {
          channel_type: moduleInfo.alt_channel_type || moduleInfo.channel_type,
          category: moduleInfo.alt_category || moduleInfo.category
        }
      }
    }
  }

  return {
    channel_type: moduleInfo.channel_type,
    category: moduleInfo.category
  }
}

/** True for bidirectional DIO modules (NI 9401/9402/9403) — see ModuleTypeInfo.bidirectional. */
function isBidirectionalModule(productType: string): boolean {
  const match = productType.match(/^(NI\s*\d{4})/i)
  if (!match) return false
  return !!NI_MODULE_TYPES[match[1]!.replace(/\s+/g, ' ')]?.bidirectional
}

/**
 * Channels of a discovered module as shown in the discovery tree. Bidirectional
 * DIO modules list every line twice (di + do, same physical name); collapse
 * those to one row tagged 'dio' so each line appears — and keys — once.
 */
function discoveryTreeChannels(module: any): any[] {
  const chans: any[] = module?.channels || []
  if (!isBidirectionalModule(module?.product_type || '')) return chans
  const seen = new Set<string>()
  const out: any[] = []
  for (const ch of chans) {
    if (seen.has(ch.name)) continue
    seen.add(ch.name)
    out.push({ ...ch, channel_type: 'dio', description: ch.description?.replace(/^Digital (Input|Output)/, 'Digital I/O') })
  }
  return out
}

// MQTT connection - get from parent or create new
const mqtt = useMqtt()

// Safety system - for safety action dropdown
const safety = useSafety()

// Project manager for export/import
const projectManager = useProjectManager()
const projectFiles = useProjectFiles()
const isExporting = ref(false)
const isReloading = ref(false)
const isSaving = ref(false)
const isPopulating = ref(false)
const importFileInput = ref<HTMLInputElement | null>(null)

// Permission-based edit control (injected from App.vue)
const hasEditPermission = inject<{ value: boolean }>('canEditConfig', ref(true))
const showLoginDialog = inject<() => void>('showLoginDialog', () => {})

// Edit mode - only allow editing when explicitly enabled, has permission, and not acquiring
const editMode = ref(false)
const canEdit = computed(() => editMode.value && hasEditPermission.value && !store.isAcquiring)

// Starting acquisition exits Edit mode — structural edits are locked out while
// acquiring anyway, so leaving the toggle "on" was misleading.
watch(() => store.isAcquiring, (acquiring) => {
  if (acquiring) editMode.value = false
})

// Output setpoint column for analog outputs is operational, not structural —
// allow writes whenever the user has edit permission (no editMode toggle, no
// acquiring lockout). When stopped, the value is staged as the startup
// setpoint; when running, it is also live-written to hardware.
const canSetOutput = computed(() => hasEditPermission.value)

// cRIO node IDs actually referenced by channels in this project
const referencedCrioNodeIds = computed(() => {
  const ids = new Set<string>()
  for (const ch of Object.values(store.channels)) {
    if (ch.source_type === 'crio' && ch.node_id) {
      ids.add(ch.node_id)
    }
  }
  return ids
})

// cRIO sync indicator - true if a referenced cRIO is out of sync
const hasCrioOutOfSync = computed(() => {
  if (referencedCrioNodeIds.value.size === 0 || store.status?.simulation_mode) return false
  const syncStatus = mqtt.crioSyncStatus.value
  for (const nodeId of referencedCrioNodeIds.value) {
    if (syncStatus[nodeId] === false) return true
  }
  return false
})

// Current project mode - gates which features are visible/interactive
const projectMode = computed(() => {
  return (store.status?.project_mode as string) || 'cdaq'
})
const isCdaqMode = computed(() => projectMode.value === 'cdaq')
const isRemoteMode = computed(() => projectMode.value === 'crio' || projectMode.value === 'opto22')

// The config payload pushed to remote nodes (cRIO/Opto22). Single source for
// the Push button, save auto-push, and the sync watcher below — the watcher
// must hash exactly what a push sends, or the badge flips to "out of sync"
// right after a confirmed push whenever the channel list is re-rendered.
function buildRemoteConfigPayload() {
  const channelConfigs = Object.values(store.channels || {})
  return {
    channels: channelConfigs,
    scripts: backendScripts.scriptsList.value || [],
    safe_state_outputs: channelConfigs
      .filter((ch) => ch.channel_type === 'digital_output')
      .map((ch) => ch.name),
    scan_rate_hz: store.status?.scan_rate_hz || 4,
    publish_rate_hz: store.status?.publish_rate_hz || 4
  }
}

// Recompute local config hashes for each cRIO node when anything a push
// would send changes. This lets the Push button detect unpushed local edits.
watch(
  () => JSON.stringify(buildRemoteConfigPayload()),
  () => {
    if (referencedCrioNodeIds.value.size === 0) return

    const hash = mqtt.hashConfig(buildRemoteConfigPayload())

    // Update local hash for every referenced cRIO node
    for (const nodeId of referencedCrioNodeIds.value) {
      mqtt.updateLocalCrioHash(nodeId, hash)
    }
  },
  { immediate: true }
)

// Validation report
interface ValidationIssue {
  channel: string
  severity: 'error' | 'warning' | 'info'
  category: string
  message: string
  fix?: string  // Recommended fix action
}

interface ValidationReport {
  timestamp: string
  totalChannels: number
  validChannels: number
  issues: ValidationIssue[]
}

const showValidationModal = ref(false)
const validationReport = ref<ValidationReport | null>(null)
const isValidating = ref(false)

// Import preview
interface ImportAnalysis {
  newChannels: string[]
  overwriteChannels: string[]
  physicalChannelConflicts: Array<{channel: string, physicalChannel: string, conflictsWith: string[]}>
  totalChannels: number
  projectData: any
  file: File
}

const showImportPreview = ref(false)
const importAnalysis = ref<ImportAnalysis | null>(null)

// cRIO connection status - only for cRIO nodes referenced by project channels
// Hidden in simulation mode (no real hardware to track)
const crioStatus = computed(() => {
  const referenced = referencedCrioNodeIds.value
  if (referenced.size === 0 || store.status?.simulation_mode) {
    return { state: 'none' as const, message: '', details: '' }
  }

  const nodes = mqtt.getNodeList()
  const crioNodes = nodes.filter(n => referenced.has(n.nodeId))

  // Referenced cRIO nodes that haven't been discovered yet count as offline
  const discoveredIds = new Set(crioNodes.map(n => n.nodeId))
  const missingNodes = [...referenced].filter(id => !discoveredIds.has(id))

  // Check for offline nodes (no heartbeat in last 15 seconds — matches useMqtt NODE_OFFLINE_THRESHOLD_MS)
  const now = Date.now()
  const offlineDiscovered = crioNodes.filter(n => !n.lastSeen || (now - n.lastSeen) > 15000)
  const totalOffline = offlineDiscovered.length + missingNodes.length

  if (totalOffline > 0) {
    const offlineIds = [...offlineDiscovered.map(n => n.nodeId), ...missingNodes]
    return {
      state: 'offline' as const,
      message: `${totalOffline} cRIO offline`,
      details: offlineIds.join(', ')
    }
  }

  // Check for out of sync nodes
  const syncStatus = mqtt.crioSyncStatus.value
  const outOfSyncNodes = crioNodes.filter(n => syncStatus[n.nodeId] === false)

  if (outOfSyncNodes.length > 0) {
    return {
      state: 'out-of-sync' as const,
      message: `${outOfSyncNodes.length} cRIO out of sync`,
      details: outOfSyncNodes.map(n => n.nodeId).join(', ')
    }
  }

  return {
    state: 'synced' as const,
    message: `${crioNodes.length} cRIO synced`,
    details: crioNodes.map(n => n.nodeId).join(', ')
  }
})

// Toggle edit mode with permission check
function toggleEditMode() {
  if (!hasEditPermission.value) {
    showLoginDialog()
    return
  }
  editMode.value = !editMode.value
}

// Limit colors toggle - show alarm/warning colors based on channel limits
const showLimitColors = ref(true)

async function exportProject() {
  isExporting.value = true
  try {
    const result = await projectManager.downloadProject(store.systemName)
    if (result.success) {
      showFeedback('success', result.message)
    } else {
      showFeedback('error', result.message)
    }
  } catch (e: any) {
    showFeedback('error', e.message || 'Export failed')
  } finally {
    isExporting.value = false
  }
}

function triggerImport() {
  importFileInput.value?.click()
}

async function handleImportFile(event: Event) {
  const input = event.target as HTMLInputElement
  const file = input.files?.[0]
  if (!file) return

  try {
    // Read and parse the file
    const text = await file.text()
    const projectData = JSON.parse(text)

    // Analyze the import
    const analysis = analyzeImport(projectData, file)
    importAnalysis.value = analysis

    // Show preview modal
    showImportPreview.value = true
  } catch (e: any) {
    showFeedback('error', `Failed to read project file: ${e.message}`)
  }

  // Reset input so same file can be selected again
  input.value = ''
}

function analyzeImport(projectData: any, file: File): ImportAnalysis {
  // Import replaces the entire project — no conflict analysis against current config needed
  const importChannels = projectData.channels || {}
  const totalChannels = Object.keys(importChannels).length

  return {
    newChannels: Object.keys(importChannels),
    overwriteChannels: [],
    physicalChannelConflicts: [],
    totalChannels,
    projectData,
    file
  }
}

async function confirmImport() {
  if (!importAnalysis.value) return

  // Auto-export current config as backup before importing
  try {
    await projectManager.downloadProject(store.systemName)
    showFeedback('info', 'Created backup before import')
  } catch (e) {
    console.warn('Failed to create backup:', e)
  }

  // Proceed with import
  const result = await projectManager.loadProjectFromFile(importAnalysis.value.file)
  if (result.success) {
    showFeedback('success', result.message)
  } else {
    showFeedback('error', result.message)
  }

  // Close preview
  showImportPreview.value = false
  importAnalysis.value = null
}

function cancelImport() {
  showImportPreview.value = false
  importAnalysis.value = null
}

// Configuration dirty state tracking
const configDirty = ref(false)
const currentConfigName = ref('system.ini')

// Save As dialog state
const showSaveAsDialog = ref(false)
const saveAsFilename = ref('')

// Unsaved changes dialog state
const showUnsavedChangesDialog = ref(false)
const pendingAction = ref<(() => void) | null>(null)

// Mark configuration as dirty
function markDirty() {
  configDirty.value = true
}

// Check for unsaved changes before action
function checkUnsavedChanges(action: () => void) {
  if (configDirty.value) {
    pendingAction.value = action
    showUnsavedChangesDialog.value = true
  } else {
    action()
  }
}

// Handle unsaved changes dialog response
function handleUnsavedChanges(choice: 'save' | 'discard' | 'cancel') {
  showUnsavedChangesDialog.value = false
  if (choice === 'save') {
    saveToFile()
    if (pendingAction.value) {
      pendingAction.value()
    }
  } else if (choice === 'discard') {
    configDirty.value = false
    if (pendingAction.value) {
      pendingAction.value()
    }
  }
  // 'cancel' does nothing, just closes dialog
  pendingAction.value = null
}

// Add Channel Modal State
const showAddChannelModal = ref(false)
const manualPhysicalChannel = ref('')  // For manual entry when "Enter manually" is selected
const newChannelForm = ref({
  name: '',
  physical_channel: '',
  channel_type: 'thermocouple' as ChannelType,
  // display_name removed - use name (TAG) everywhere
  unit: '',
  group: '',
  description: '',  // For tooltips/documentation only
  source_type: 'cdaq' as 'cdaq' | 'crio' | 'opto22',
  node_id: '',  // For cRIO/Opto22: which remote node
  // Modbus-specific (shown only when channel_type is modbus_register/modbus_coil)
  modbus_device: '',                  // chassis name of the Modbus device on the left
  modbus_slave_id: 1,                 // device/unit address (0-255)
  modbus_function: 'holding' as 'coil' | 'discrete' | 'holding' | 'input' | 'write_register',  // function code (write_register = FC6)
  modbus_address: 0,                  // register/coil address (no offset)
  modbus_data_type: 'float32' as 'uint16' | 'int16' | 'uint32' | 'int32' | 'float32',
  modbus_byte_format: 'big' as 'big' | 'little' | 'byteswap' | 'wordswap',  // 32-bit byte/word order
  // FC6 Write Single Register options (only when function = write_register)
  modbus_write_mode: 'continuous' as 'continuous' | 'onetime',
  modbus_write_value: 0,              // value to write (persisted as output_setpoint)
})

// True when the Add Channel modal is configuring a Modbus channel.
const isModbusChannel = computed(() =>
  newChannelForm.value.channel_type === 'modbus_register' ||
  newChannelForm.value.channel_type === 'modbus_coil'
)

// Gate the "Add Channel" button: require Channel Type, Channel Name, and a
// target (a Modbus device for Modbus channels, otherwise a physical channel —
// with manual entry filled in if "Enter manually" was picked).
const canAddChannel = computed(() => {
  const f = newChannelForm.value
  if (!f.channel_type) return false
  if (!f.name || !f.name.trim()) return false
  if (isModbusChannel.value) return !!f.modbus_device
  if (!f.physical_channel) return false
  if (f.physical_channel === '__manual__' && !manualPhysicalChannel.value.trim()) return false
  return true
})

// Register READ functions (holding/input) carry numeric data spanning 1-2
// registers — they need a data type AND a byte/word-order selector.
const isModbusRegisterFn = computed(() =>
  newChannelForm.value.modbus_function === 'holding' ||
  newChannelForm.value.modbus_function === 'input'
)

// FC6 Write Single Register — a write channel. Single 16-bit register, so it
// needs a data type (16-bit) and the write-mode options, but no byte/word order.
const isModbusWriteFn = computed(() =>
  newChannelForm.value.modbus_function === 'write_register'
)

// Modbus devices = the chassis the DAQ service broadcasts whose type is a
// Modbus connection. These are the devices shown in the left panel.
const modbusDevices = computed(() => {
  const chassis = mqtt.chassisConfigs.value || {}
  return Object.entries(chassis)
    .filter(([, cfg]: [string, any]) => {
      const type = String(cfg?.type || '').toLowerCase()
      const conn = String(cfg?.connection || '').toUpperCase()
      return type.includes('modbus') || conn === 'RTU' || conn === 'MODBUS_RTU' || conn === 'MODBUS_TCP'
    })
    .map(([name, cfg]: [string, any]) => {
      const conn = String(cfg?.connection || '').toUpperCase()
      const isRtu = conn.includes('RTU') || String(cfg?.type || '').toLowerCase().includes('rtu')
      const detail = isRtu
        ? `${cfg?.serial || '?'} @ ${cfg?.modbus_baudrate ?? '?'}`
        : `${cfg?.ip_address || '?'}:${cfg?.modbus_port ?? 502}`
      return { name, label: `${name} (${isRtu ? 'RTU' : 'TCP'} ${detail})` }
    })
})

// True when the sidebar config panel is editing a Modbus channel.
const editingModbus = computed(() => {
  const t = editingConfig.value?.config?.channel_type
  return t === 'modbus_register' || t === 'modbus_coil'
})

// Modbus (and CFP, which is polled via the same Modbus reader) channels can be
// enabled/disabled live during acquisition — the backend adds/removes them from
// the poll set instantly. Every other channel type (NI, etc.) only applies its
// enable state when tasks are rebuilt at the next acquisition start, so its EN
// toggle is gated behind Edit mode (canEdit excludes acquisition).
function isInstantToggleChannel(config: { channel_type?: string; source_type?: string }): boolean {
  return config.channel_type === 'modbus_register'
    || config.channel_type === 'modbus_coil'
    || config.source_type === 'cfp'
}

// Map a Modbus register type + write mode to its function code. The FC — not the
// register-type name — is what distinguishes a read from a write on the same
// register, so it anchors the channel path.
//   holding read = FC3 / write = FC6 (write single register)
//   input  = FC4 (read only)   discrete = FC2 (read only)
//   coil   read = FC1 / write = FC5 (write single coil)
function modbusFunctionCode(registerType?: string | null, writeMode?: string | null): string {
  const rt = String(registerType || 'holding').toLowerCase()
  const isWrite = !!writeMode  // 'continuous' | 'onetime' => write channel
  switch (rt) {
    case 'holding':  return isWrite ? 'FC6' : 'FC3'
    case 'input':    return 'FC4'
    case 'coil':     return isWrite ? 'FC5' : 'FC1'
    case 'discrete': return 'FC2'
    default:         return isWrite ? 'FC6' : 'FC3'
  }
}

// Derived Modbus channel path: [device]:[slave]:[FC]:[reg address].
// The FC lets a read and a write to the same register coexist as distinct
// channels; the slave address keeps the same register on different units apart.
function deriveModbusPath(opts: {
  device?: string | null
  slave?: number | null
  registerType?: string | null
  address?: number | null
  writeMode?: string | null
}): string {
  const device = opts.device || 'modbus'
  const slave = opts.slave ?? 1
  const fc = modbusFunctionCode(opts.registerType, opts.writeMode)
  const addr = opts.address ?? 0
  return `${device}:${slave}:${fc}:${addr}`
}

// Normalize a Modbus unit/slave ID to a valid number, defaulting to 1 (the
// Modbus convention) when missing/invalid so it never persists as null/blank.
function modbusSlaveId(raw: unknown): number {
  const n = Number(raw)
  return Number.isFinite(n) && n > 0 ? n : 1
}

// Build the derived path from a stored channel config (uses module = device name).
function modbusPathForChannel(config: any): string {
  return deriveModbusPath({
    device: config?.module,
    slave: config?.modbus_slave_id,
    registerType: config?.modbus_register_type,
    address: config?.modbus_address,
    writeMode: config?.modbus_write_mode,
  })
}

// Derived Modbus channel path shown in the sidebar — mirrors the CHANNEL column.
// Recomputes live as the device / slave / register type / address change.
const editingModbusPath = computed(() => {
  const c = editingConfig.value?.config
  if (!c) return ''
  return modbusPathForChannel(c)
})

// Function-code options for the sidebar selector. FC bundles register type +
// read/write into one choice (it's what the path is keyed on).
const MODBUS_FC_OPTIONS = [
  { value: 'FC1', label: 'FC1 — Read Coils' },
  { value: 'FC2', label: 'FC2 — Read Discrete Inputs' },
  { value: 'FC3', label: 'FC3 — Read Holding Registers' },
  { value: 'FC4', label: 'FC4 — Read Input Registers' },
  { value: 'FC5', label: 'FC5 — Write Single Coil' },
  { value: 'FC6', label: 'FC6 — Write Single Register' },
]

// FC <-> (register type + channel type + write flag) mapping.
const MODBUS_FC_MAP: Record<string, { regType: 'input' | 'holding' | 'coil' | 'discrete'; chanType: ChannelType; write: boolean }> = {
  FC1: { regType: 'coil',     chanType: 'modbus_coil',     write: false },
  FC2: { regType: 'discrete', chanType: 'modbus_coil',     write: false },
  FC3: { regType: 'holding',  chanType: 'modbus_register', write: false },
  FC4: { regType: 'input',    chanType: 'modbus_register', write: false },
  FC5: { regType: 'coil',     chanType: 'modbus_coil',     write: true  },
  FC6: { regType: 'holding',  chanType: 'modbus_register', write: true  },
}

// Sidebar Function Code selector. Reads back from register type + write mode;
// writing it updates the register type, channel type, and write mode together.
const editingModbusFc = computed<string>({
  get() {
    const c = editingConfig.value?.config
    if (!c) return 'FC3'
    return modbusFunctionCode(c.modbus_register_type, c.modbus_write_mode)
  },
  set(fc: string) {
    const c = editingConfig.value?.config
    if (!c) return
    const m = MODBUS_FC_MAP[fc] ?? MODBUS_FC_MAP.FC3!
    c.modbus_register_type = m.regType
    c.channel_type = m.chanType
    if (m.write) {
      // Keep an existing sub-mode; default a freshly-switched write to continuous.
      if (c.modbus_write_mode !== 'continuous' && c.modbus_write_mode !== 'onetime') {
        c.modbus_write_mode = 'continuous'
      }
    } else {
      c.modbus_write_mode = ''
    }
  },
})

// True when the sidebar's selected FC is a write (FC5/FC6) — gates the write-mode sub-select.
const editingModbusIsWrite = computed(() => {
  const fc = editingModbusFc.value
  return fc === 'FC5' || fc === 'FC6'
})

// Keep channel_type in sync with the chosen Modbus function code so the modbus
// fields stay visible and the data-type selector shows for registers only.
function onModbusFunctionChange() {
  const fn = newChannelForm.value.modbus_function
  // coil/discrete -> modbus_coil; holding/input/write_register -> modbus_register
  newChannelForm.value.channel_type =
    (fn === 'coil' || fn === 'discrete') ? 'modbus_coil' : 'modbus_register'
  // FC6 single register is 16-bit; force a 16-bit data type if a wider one
  // was left over from a read function.
  if (fn === 'write_register' &&
      !['uint16', 'int16'].includes(newChannelForm.value.modbus_data_type)) {
    newChannelForm.value.modbus_data_type = 'uint16'
  }
}

// Get physical channel placeholder based on source type
function getPhysicalChannelHint(sourceType: string): string {
  switch (sourceType) {
    case 'cdaq':
      return 'e.g., cDAQ1Mod1/ai0'
    case 'crio':
      return 'e.g., Mod1/ai0'
    case 'opto22':
      return 'e.g., analogInputs/0/ch0'
    default:
      return 'Physical channel address'
  }
}

// Get available nodes for selected source type
function getAvailableNodes(sourceType: string): Array<{id: string, name: string, status: string}> {
  if (sourceType === 'crio' && discoveryResult.value?.crio_nodes) {
    return discoveryResult.value.crio_nodes.map((n: any) => ({
      id: n.node_id,
      name: `${n.node_id} (${n.product_type})`,
      status: n.status
    }))
  }
  if (sourceType === 'opto22' && discoveryResult.value?.opto22_nodes) {
    return discoveryResult.value.opto22_nodes.map((n: any) => ({
      id: n.node_id,
      name: `${n.node_id} (${n.product_type})`,
      status: n.status
    }))
  }
  return []
}

// Get available physical channels from discovery for Add Channel dropdown
function getAvailablePhysicalChannels(sourceTypeArg?: string, nodeIdArg?: string): Array<{value: string, label: string, type: string, inUse: boolean}> {
  // Default to the Add-Channel form's source, but allow callers (inline row /
  // side-panel editing) to pass the row's own source so the list reflects that
  // channel's hardware, not whatever the add modal last had selected.
  // 'local' NI channels read the same cDAQ discovery as 'cdaq'.
  let sourceType = sourceTypeArg ?? newChannelForm.value.source_type
  if (sourceType === 'local') sourceType = 'cdaq'
  const nodeId = nodeIdArg ?? newChannelForm.value.node_id
  const channels: Array<{value: string, label: string, type: string, inUse: boolean}> = []

  // Build map of physical channels already assigned in current config
  const usedChannels = new Map<string, string>() // physical_channel -> tag_name
  for (const [tagName, config] of Object.entries(store.channels)) {
    if (config.physical_channel) {
      usedChannels.set(config.physical_channel, tagName)
    }
  }

  if (sourceType === 'cdaq') {
    // cDAQ: get channels from chassis/modules
    if (discoveryResult.value?.chassis) {
      for (const chassis of discoveryResult.value.chassis) {
        for (const module of chassis.modules || []) {
          for (const ch of module.channels || []) {
            const assignedTo = usedChannels.get(ch.name)
            const usageLabel = assignedTo ? ` [USED BY: ${assignedTo}]` : ''
            const chType = ch.channel_type || ch.type || ch.category || ''
            channels.push({
              value: ch.name,
              label: `${ch.name}${usageLabel}`,
              type: chType,
              inUse: !!assignedTo
            })
          }
        }
      }
    }
    // Also check standalone devices
    if (discoveryResult.value?.standalone_devices) {
      for (const device of discoveryResult.value.standalone_devices) {
        for (const ch of device.channels || []) {
          const assignedTo = usedChannels.get(ch.name)
          const usageLabel = assignedTo ? ` [USED BY: ${assignedTo}]` : ''
          const chType = ch.channel_type || ch.type || ch.category || ''
          channels.push({
            value: ch.name,
            label: `${ch.name}${usageLabel}`,
            type: chType,
            inUse: !!assignedTo
          })
        }
      }
    }
  } else if (sourceType === 'crio' && nodeId) {
    // cRIO: First try to get channels from cRIO-specific discovery (direct from cRIO node)
    const crioChannels = crioDiscoveryChannels.value[nodeId]
    if (crioChannels?.length) {
      for (const ch of crioChannels) {
        // Check both cRIO's in_use flag AND local config usage
        const assignedTo = usedChannels.get(ch.physical_channel)
        const isUsed = !!assignedTo || !!ch.in_use
        const usageLabel = assignedTo
          ? ` [USED BY: ${assignedTo}]`
          : (ch.in_use ? ' [IN USE]' : '')
        channels.push({
          value: ch.physical_channel,
          label: `${ch.physical_channel}${usageLabel}`,
          type: ch.channel_type,
          inUse: isUsed
        })
      }
    } else {
      // Fallback: get channels from DAQ service's discovery result (may be limited)
      const node = discoveryResult.value?.crio_nodes?.find((n: any) => n.node_id === nodeId)
      if (node?.modules) {
        for (const module of node.modules) {
          for (const ch of module.channels || []) {
            const assignedTo = usedChannels.get(ch.name)
            const usageLabel = assignedTo ? ` [USED BY: ${assignedTo}]` : ''
            const chType = ch.channel_type || ch.type || ch.category || ''
            channels.push({
              value: ch.name,
              label: `${ch.name}${usageLabel}`,
              type: chType,
              inUse: !!assignedTo
            })
          }
        }
      }
    }
  } else if (sourceType === 'opto22' && nodeId) {
    // Opto22: get channels from selected node
    const node = discoveryResult.value?.opto22_nodes?.find((n: any) => n.node_id === nodeId)
    if (node?.modules) {
      for (const module of node.modules) {
        for (const ch of module.channels || []) {
          const assignedTo = usedChannels.get(ch.name)
          const usageLabel = assignedTo ? ` [USED BY: ${assignedTo}]` : ''
          const chType = ch.channel_type || ch.type || ch.category || ''
          channels.push({
            value: ch.name,
            label: `${ch.name}${usageLabel}`,
            type: chType,
            inUse: !!assignedTo
          })
        }
      }
    }
  }

  return channels
}

// Build a robust option list for a hardware channel's physical-channel dropdown:
// the discovery-derived list, plus physical channels already assigned to OTHER
// channels of the same type (so you can see/relocate within a type even when
// discovery hasn't been re-run), plus the channel's own current value so the
// select always has something to show. Other-tag assignments are marked inUse
// (shown but not selectable, preventing accidental conflicts); the current value
// is always selectable.
function augmentPhysicalChannelOptions(
  discovered: Array<{value: string, label: string, type: string, inUse: boolean}>,
  config: any,
): Array<{value: string, label: string, type: string, inUse: boolean}> {
  if (!config || typeof config !== 'object') return discovered
  const byValue = new Map(discovered.map(o => [o.value, { ...o }]))
  const rowType = config.channel_type
  const cur = config.physical_channel || ''

  if (rowType) {
    for (const [tag, c] of Object.entries(store.channels)) {
      const pc = c.physical_channel
      if (!pc || c.channel_type !== rowType || pc === cur) continue
      if (!byValue.has(pc)) {
        byValue.set(pc, { value: pc, label: `${pc} [USED BY: ${tag}]`, type: rowType, inUse: true })
      }
    }
  }

  // Always include the current value, and ensure it's selectable.
  if (cur) {
    const existing = byValue.get(cur)
    if (existing) existing.inUse = false
    else byValue.set(cur, { value: cur, label: cur, type: rowType || '', inUse: false })
  }

  // Sort by physical-channel name (natural/numeric: ai2 before ai10, Mod1 before
  // Mod2) so the list reads in hardware order and the currently-selected channel
  // sits in its natural position among its siblings — not tacked on at the end.
  return Array.from(byValue.values()).sort((a, b) =>
    a.value.localeCompare(b.value, undefined, { numeric: true, sensitivity: 'base' })
  )
}

// Get available physical channels filtered by channel type (for inline editing and add modal)
function getAvailablePhysicalChannelsForType(channelConfigOrType?: any): Array<{value: string, label: string, type: string, inUse: boolean}> {
  const isConfigObj = !!channelConfigOrType && typeof channelConfigOrType === 'object'
  const allChannels = getAvailablePhysicalChannels(
    isConfigObj ? channelConfigOrType.source_type : undefined,
    isConfigObj ? channelConfigOrType.node_id : undefined,
  )

  // Get channel type from config object or use as direct type string
  const channelType = typeof channelConfigOrType === 'string'
    ? channelConfigOrType
    : (channelConfigOrType?.channel_type || newChannelForm.value.channel_type)
  const compatibleTypes: string[] = []

  // Map channel type to compatible discovery types
  // Form values may use short names (voltage, current) or full names (voltage_input, current_input)
  switch (channelType) {
    case 'voltage_input':
    case 'voltage':
    case 'analog_input':
      compatibleTypes.push('analog_input', 'voltage_input', 'voltage', 'AI')
      break
    case 'thermocouple':
      // TC/RTD module channels are discovered as channel_type 'ai' (they're
      // analog inputs); without the 'AI' token they all get filtered out and
      // only the already-assigned channel shows. Mirrors voltage/current/etc.
      compatibleTypes.push('thermocouple', 'TC', 'analog_input', 'AI')
      break
    case 'rtd':
      compatibleTypes.push('rtd', 'RTD', 'analog_input', 'AI')
      break
    case 'current_input':
    case 'current':
      compatibleTypes.push('current_input', 'current', 'AI')
      break
    case 'digital_input':
      compatibleTypes.push('digital_input', 'DI')
      break
    case 'voltage_output':
    case 'analog_output':
      compatibleTypes.push('analog_output', 'voltage_output', 'AO')
      break
    case 'current_output':
      compatibleTypes.push('current_output', 'AO')
      break
    case 'digital_output':
      compatibleTypes.push('digital_output', 'DO')
      break
    case 'counter':
    case 'counter_input':
      // 'ci' is what cDAQ discovery reports for counter-input physical channels
      // (device.ci_physical_chans); without it every counter except the one
      // already assigned gets filtered out of the dropdown.
      compatibleTypes.push('counter', 'counter_input', 'CTR', 'ci')
      break
    case 'pulse_output':
    case 'counter_output':
      compatibleTypes.push('pulse_output', 'counter_output', 'CO', 'CTR', 'ci')
      break
    case 'frequency_input':
      compatibleTypes.push('frequency_input', 'counter', 'CTR', 'ci')
      break
    case 'strain':
    case 'strain_input':
    case 'bridge_input':
      compatibleTypes.push('strain', 'strain_input', 'bridge_input', 'analog_input', 'AI')
      break
    case 'iepe':
    case 'iepe_input':
      compatibleTypes.push('iepe', 'iepe_input', 'analog_input', 'AI')
      break
    case 'resistance':
    case 'resistance_input':
      compatibleTypes.push('resistance', 'resistance_input', 'analog_input', 'AI')
      break
    case 'modbus_register':
    case 'modbus_coil':
      // Modbus channels don't come from hardware discovery
      return []
    default:
      // Unknown type - show all channels
      return augmentPhysicalChannelOptions(allChannels, channelConfigOrType)
  }

  // Filter channels by compatible types
  const filtered = allChannels.filter(ch => {
    if (!ch.type) return false
    const chTypeLower = ch.type.toLowerCase()
    return compatibleTypes.some(type =>
      chTypeLower.includes(type.toLowerCase()) ||
      type.toLowerCase().includes(chTypeLower)
    )
  })

  return augmentPhysicalChannelOptions(filtered, channelConfigOrType)
}

// Physical-channel dropdown options for every (non-Modbus) channel, memoized so
// the option lists are rebuilt only when the channel set or discovery data
// changes — not on every table render. The template reads this map by tag
// instead of calling getAvailablePhysicalChannelsForType() per row per render.
const physicalChannelOptionsByName = computed(() => {
  // Reactive deps (store.channels, discoveryResult, crioDiscoveryChannels) are
  // tracked automatically through the getAvailablePhysicalChannelsForType calls
  // below, so the cache invalidates when any of them change.
  const map: Record<string, Array<{value: string, label: string, type: string, inUse: boolean}>> = {}
  for (const [name, config] of Object.entries(store.channels)) {
    const t = config.channel_type
    if (t === 'modbus_register' || t === 'modbus_coil') continue
    const opts = getAvailablePhysicalChannelsForType(config)
    // Drop the redundant self-reference: the channel assigned to THIS row is
    // labeled "... [USED BY: <thisTag>]", which is pointless in the row's own
    // select (and shows in the closed box). Other options keep "[USED BY:
    // <otherTag>]" so the dropdown still tells you which channels are taken.
    const selfSuffix = ` [USED BY: ${name}]`
    map[name] = opts.map(o =>
      o.label.endsWith(selfSuffix)
        ? { ...o, label: o.label.slice(0, -selfSuffix.length) }
        : o
    )
  }
  return map
})

// The text the channel <select> actually shows for its selected value — the
// matching option's label, which includes the discovery suffix like " (di)" /
// " (ai)". Used by the invisible .channel-sizer so the CHANNEL column's min-width
// accounts for that suffix (and grows with a longer chassis/device name), not
// just the bare physical_channel path.
function channelSelectLabel(name: string, config: any): string {
  const pc = config?.physical_channel
  if (!pc) return '— Select Channel —'
  const match = (physicalChannelOptionsByName.value[name] || []).find(o => o.value === pc)
  return match?.label || pc
}

// Check if we have discovery data for the current source type
function hasDiscoveryData(): boolean {
  const sourceType = newChannelForm.value.source_type
  const nodeId = newChannelForm.value.node_id
  if (sourceType === 'cdaq') {
    return !!(discoveryResult.value?.chassis?.length || discoveryResult.value?.standalone_devices?.length)
  } else if (sourceType === 'crio') {
    // Check cRIO-specific discovery first, then fall back to DAQ discovery
    if (nodeId && crioDiscoveryChannels.value[nodeId]?.length) {
      return true
    }
    return !!discoveryResult.value?.crio_nodes?.length
  } else if (sourceType === 'opto22') {
    return !!discoveryResult.value?.opto22_nodes?.length
  }
  return false
}

// System Settings State
const showSystemSettings = ref(false)
const systemSettingsForm = ref({
  project_name: '',
  scan_rate_hz: 4,
  publish_rate_hz: 4,
  project_mode: 'cdaq' as 'cdaq' | 'crio' | 'opto22' | 'cfp',
  watchdog_output: {
    enabled: false,
    channel: '',
    frequency_hz: 1.0
  },
  confirm_output_changes: false,
  alarm_flood: {
    threshold: 10,
    window_s: 60
  },
  // Logging settings (per-project, defaults from system.ini)
  log_level: 'INFO' as 'DEBUG' | 'INFO' | 'WARNING' | 'ERROR',
  log_max_file_size_mb: 50,
  log_backup_count: 3,
  // Service timing (per-project, defaults from system.ini)
  service_heartbeat_interval_sec: 2.0,
  service_health_timeout_sec: 10.0,
  service_shutdown_timeout_sec: 10.0,
  service_command_ack_timeout_sec: 5.0,
  // Data viewer retention (per-project, defaults from system.ini)
  dataviewer_retention_days: 30,
  notifications: getDefaultNotificationSettings()
})

function getDefaultNotificationSettings(): NotificationSettings {
  return {
    twilio: {
      enabled: false,
      account_sid: '',
      auth_token: '',
      from_number: '',
      to_numbers: [],
      rules: getDefaultTriggerRules()
    },
    email: {
      enabled: false,
      smtp_host: '',
      smtp_port: 587,
      use_tls: true,
      username: '',
      password: '',
      from_address: '',
      to_addresses: [],
      rules: getDefaultTriggerRules()
    },
    cooldown_seconds: 300,
    daily_limit: 100,
    quiet_hours_enabled: false,
    quiet_hours_start: '22:00',
    quiet_hours_end: '06:00'
  }
}

function getDefaultTriggerRules(): NotificationTriggerRules {
  return {
    severities: ['critical', 'high'],
    event_types: ['triggered', 'alarm_flood'],
    groups: [],
    alarm_select_mode: 'all' as const,
    alarm_ids: []
  }
}

// Notification UI helpers
const notifTwilioToNumbers = computed({
  get: () => systemSettingsForm.value.notifications.twilio.to_numbers.join(', '),
  set: (val: string) => {
    systemSettingsForm.value.notifications.twilio.to_numbers = val.split(',').map(s => s.trim()).filter(Boolean)
  }
})

const notifEmailToAddresses = computed({
  get: () => systemSettingsForm.value.notifications.email.to_addresses.join(', '),
  set: (val: string) => {
    systemSettingsForm.value.notifications.email.to_addresses = val.split(',').map(s => s.trim()).filter(Boolean)
  }
})

const notifSendingTest = ref(false)

// Computed list of configured alarms for notification alarm selection
const configuredAlarmList = computed(() => {
  const configs = safety.alarmConfigs.value
  const result: { id: string; name: string; channel: string; severity: string; group: string }[] = []
  for (const [channel, config] of Object.entries(configs)) {
    if (config && config.enabled) {
      result.push({
        id: config.id || `alarm-${channel}`,
        name: config.name || channel,
        channel,
        severity: (config.severity as string) || 'medium',
        group: config.group || ''
      })
    }
  }
  return result.sort((a, b) => {
    const gCmp = a.group.localeCompare(b.group)
    return gCmp !== 0 ? gCmp : a.name.localeCompare(b.name)
  })
})

// Unique alarm groups from configured alarms
const alarmGroupList = computed(() => {
  const groups = new Set<string>()
  for (const alarm of configuredAlarmList.value) {
    if (alarm.group) groups.add(alarm.group)
  }
  return Array.from(groups).sort()
})

function toggleSeverity(rules: NotificationTriggerRules, sev: AlarmSeverityLevel) {
  const idx = rules.severities.indexOf(sev)
  if (idx >= 0) rules.severities.splice(idx, 1)
  else rules.severities.push(sev)
}

function toggleEventType(rules: NotificationTriggerRules, evt: string) {
  const idx = rules.event_types.indexOf(evt as any)
  if (idx >= 0) rules.event_types.splice(idx, 1)
  else rules.event_types.push(evt as any)
}

function toggleGroup(rules: NotificationTriggerRules, group: string) {
  const idx = rules.groups.indexOf(group)
  if (idx >= 0) rules.groups.splice(idx, 1)
  else rules.groups.push(group)
}

function toggleAlarmId(rules: NotificationTriggerRules, alarmId: string) {
  const idx = rules.alarm_ids.indexOf(alarmId)
  if (idx >= 0) rules.alarm_ids.splice(idx, 1)
  else rules.alarm_ids.push(alarmId)
}

function sendTestNotification(channel: 'twilio' | 'email') {
  if (!mqtt.connected.value) {
    showFeedback('error', 'Not connected to MQTT broker')
    return
  }
  notifSendingTest.value = true
  mqtt.sendNodeCommand('notifications/test', {
    channel,
    config: systemSettingsForm.value.notifications
  })
  const label = channel === 'twilio' ? 'SMS' : 'Email'
  showFeedback('info', `Sending test ${label}... Check your ${channel === 'twilio' ? 'phone' : 'inbox'}.`)
  setTimeout(() => { notifSendingTest.value = false }, 5000)
}

// Auto-Gen Widgets Modal State
const showAutoGenModal = ref(false)
const autoGenForm = ref({
  channelTypes: ['thermocouple', 'rtd', 'voltage_input', 'current_input', 'digital_input', 'digital_output', 'voltage_output', 'current_output'] as string[],
  widgetSize: 'compact' as 'compact' | 'normal' | 'large',
  columns: 4,
  onlyEnabled: true
})

// Available channel types for auto-gen selection
const availableChannelTypes = [
  // Temperature
  { id: 'thermocouple', label: 'Thermocouple (TC)', icon: '🌡' },
  { id: 'rtd', label: 'RTD', icon: '🌡' },
  // Analog Inputs
  { id: 'voltage_input', label: 'Voltage Input', icon: '⚡' },
  { id: 'current_input', label: 'Current Input', icon: '〰' },
  { id: 'strain_input', label: 'Strain Input', icon: '⚖' },
  { id: 'bridge_input', label: 'Bridge Input', icon: '⚖' },
  { id: 'iepe_input', label: 'IEPE/Accelerometer', icon: '📳' },
  { id: 'resistance_input', label: 'Resistance Input', icon: '🔌' },
  // Analog Outputs
  { id: 'voltage_output', label: 'Voltage Output', icon: '↗' },
  { id: 'current_output', label: 'Current Output', icon: '↗' },
  // Digital
  { id: 'digital_input', label: 'Digital Input', icon: '◯' },
  { id: 'digital_output', label: 'Digital Output', icon: '●' },
  // Counter/Timer
  { id: 'counter_input', label: 'Counter Input', icon: '⏱' },
  { id: 'frequency_input', label: 'Frequency Input', icon: '📊' },
  // Legacy (for backwards compatibility)
  { id: 'counter', label: 'Counter (Legacy)', icon: '⏱' },
  { id: 'strain', label: 'Strain (Legacy)', icon: '⚖' },
  { id: 'iepe', label: 'IEPE (Legacy)', icon: '📳' },
  { id: 'resistance', label: 'Resistance (Legacy)', icon: '🔌' },
  // Modbus
  { id: 'modbus_register', label: 'Modbus Register', icon: '📊' },
  { id: 'modbus_coil', label: 'Modbus Coil', icon: '🔘' },
  // Other
  { id: 'string', label: 'String', icon: '📝' }
]

// Batch Selection State - for multi-select operations
const selectedTableChannels = ref<Set<string>>(new Set())

// Computed: Check if all visible channels are selected
const allVisibleSelected = computed(() => {
  const visibleNames = filteredChannels.value.map(([name]) => name)
  return visibleNames.length > 0 && visibleNames.every(name => selectedTableChannels.value.has(name))
})

// Computed: Check if some visible channels are selected
const someVisibleSelected = computed(() => {
  const visibleNames = filteredChannels.value.map(([name]) => name)
  return visibleNames.some(name => selectedTableChannels.value.has(name)) && !allVisibleSelected.value
})

// Toggle all visible channels selection
function toggleSelectAll() {
  const visibleNames = filteredChannels.value.map(([name]) => name)
  if (allVisibleSelected.value) {
    // Deselect all
    visibleNames.forEach(name => selectedTableChannels.value.delete(name))
  } else {
    // Select all
    visibleNames.forEach(name => selectedTableChannels.value.add(name))
  }
}

// Toggle individual channel selection
function toggleChannelSelection(name: string, event: Event) {
  event.stopPropagation()
  if (selectedTableChannels.value.has(name)) {
    selectedTableChannels.value.delete(name)
  } else {
    selectedTableChannels.value.add(name)
  }
}

// Batch delete selected channels
function deleteSelectedChannels() {
  const count = selectedTableChannels.value.size
  if (count === 0) return

  // Guard once, up front. deleteChannel() bails on these too, but checking
  // here means we don't clear the selection and then silently delete nothing
  // (which would still pop the misleading "Deleted N" toast below).
  if (!mqtt.connected.value) {
    showFeedback('error', 'Not connected to MQTT broker')
    return
  }
  if (store.isAcquiring) {
    showFeedback('error', 'Stop acquisition before deleting channels')
    return
  }

  const channelsToDelete = Array.from(selectedTableChannels.value)

  // Tally broken references across the WHOLE batch so the user gets one
  // summary in the single confirm below — instead of a separate popup for
  // every alarm/interlock/widget that loses its tag. We assume "yes" for all
  // of them and let cascadeChannelDelete() clean them up.
  let refCount = 0
  for (const name of channelsToDelete) {
    refCount += tagDeps.getTagReferences(name).length
  }

  let confirmMessage = `Delete ${count} selected channel(s)?\n\nThis cannot be undone.`
  if (refCount > 0) {
    confirmMessage += `\n\n${refCount} reference(s) (alarms, interlocks, widgets) will be removed automatically.`
  }
  if (!window.confirm(confirmMessage)) return

  // Capture and clear selection immediately to prevent re-entrancy
  selectedTableChannels.value.clear()

  // ONE bulk command. Per-row deletes hit the backend's config rate limiter
  // (burst 5): rows past the 5th were dropped server-side while the table hid
  // them optimistically, so they "came back" on refresh. No optimistic removal
  // here — each row disappears when the backend confirms it
  // (config/channel/deleted), so anything that failed stays visible. The
  // backend's summary reply (shown by handleConfigUpdateResponse) reports
  // what was deleted and why anything wasn't.
  const unsubscribe = mqtt.onConfigUpdate((result: any) => {
    if (result?.bulk_op !== 'delete') return
    unsubscribe()
    const deleted: string[] = result.succeeded || []
    for (const name of deleted) {
      // Cascade cleanup (widgets/scripts/alarms) only for channels that are
      // actually gone.
      cascadeChannelDelete(name)
      if (selectedChannel.value === name) closeConfigPanel()
      delete channelEnabled.value[name]
    }
    if (deleted.length) markDirty()
  })
  setTimeout(() => unsubscribe(), 30000)

  mqtt.bulkDeleteChannels(channelsToDelete, true)
  showFeedback('info', `Deleting ${count} channel(s)...`)
}

// Batch enable/disable selected channels
function toggleSelectedChannelsEnabled(enable: boolean) {
  const count = selectedTableChannels.value.size
  if (count === 0) return

  const names = Array.from(selectedTableChannels.value)
  names.forEach(name => {
    channelEnabled.value[name] = enable
    // Mirror into the store, matching the single-channel toggle — otherwise
    // batch changes never reach the store and are lost on project save.
    store.setChannelEnabled(name, enable)
  })

  const action = enable ? 'enabled' : 'disabled'
  if (!mqtt.connected.value) {
    showFeedback('success', `${count} channel(s) ${action}`)
    return
  }

  // ONE bulk command (per-row updates past the 5th were rate-limited away).
  // Roll back the local toggle for any channel the backend refused; the
  // summary reply itself is shown by handleConfigUpdateResponse.
  const unsubscribe = mqtt.onConfigUpdate((result: any) => {
    if (result?.bulk_op !== 'update') return
    unsubscribe()
    for (const f of (result.failed || []) as Array<{ name: string }>) {
      channelEnabled.value[f.name] = !enable
      store.setChannelEnabled(f.name, !enable)
    }
  })
  setTimeout(() => unsubscribe(), 30000)

  mqtt.bulkUpdateChannels(names.map(name => ({ channel: name, config: { enabled: enable } })))
  markDirty()
}

// Project Manager State
const showProjectManager = ref(false)

function openProjectManager() {
  // Request fresh project list from backend
  projectFiles.listProjects()
  showProjectManager.value = true
}

async function loadSelectedProject(filename: string) {
  const success = await projectFiles.loadProject(filename)
  if (success) {
    showFeedback('success', `Loaded project: ${filename}`)
    showProjectManager.value = false
    configDirty.value = false
  } else {
    showFeedback('error', `Failed to load project: ${filename}`)
  }
}

async function startNewProject() {
  if (configDirty.value) {
    if (!confirm('You have unsaved changes. Start a new project anyway?')) {
      return
    }
  }
  await projectFiles.newProject()
  showProjectManager.value = false
  showFeedback('success', 'Started fresh - all state cleared, ready to configure')
}

// Safety Actions Management State
const showSafetyActionsModal = ref(false)
const editingSafetyAction = ref<{
  id: string
  name: string
  description: string
  type: 'trip_system' | 'stop_session' | 'stop_recording' | 'set_output_safe' | 'run_sequence' | 'custom'
  enabled: boolean
  outputChannels: string[]
  safeValue: number
  analogSafeValue: number
  sequenceId: string
  mqttTopic: string
  mqttPayload: string
} | null>(null)
const isNewSafetyAction = ref(false)

function openSafetyActionsModal() {
  showSafetyActionsModal.value = true
}

function startNewSafetyAction() {
  editingSafetyAction.value = {
    id: `action-${Date.now()}`,
    name: '',
    description: '',
    type: 'trip_system',
    enabled: true,
    outputChannels: [],
    safeValue: 0,
    analogSafeValue: 0,
    sequenceId: '',
    mqttTopic: '',
    mqttPayload: '{}'
  }
  isNewSafetyAction.value = true
}

function editSafetyAction(actionId: string) {
  const action = safety.getSafetyAction(actionId)
  if (action) {
    editingSafetyAction.value = {
      id: actionId,
      name: action.name,
      description: action.description || '',
      type: action.type,
      enabled: action.enabled,
      outputChannels: action.outputChannels || [],
      safeValue: action.safeValue ?? 0,
      analogSafeValue: action.analogSafeValue ?? 0,
      sequenceId: action.sequenceId || '',
      mqttTopic: action.mqttTopic || '',
      mqttPayload: action.mqttPayload ? JSON.stringify(action.mqttPayload) : '{}'
    }
    isNewSafetyAction.value = false
  }
}

function saveSafetyAction() {
  if (!editingSafetyAction.value) return

  const action = editingSafetyAction.value
  let payload: any = {}
  try {
    payload = JSON.parse(action.mqttPayload || '{}')
  } catch { /* ignore */ }

  if (isNewSafetyAction.value) {
    safety.addSafetyAction({
      name: action.name,
      description: action.description,
      type: action.type,
      enabled: action.enabled,
      outputChannels: action.outputChannels,
      safeValue: action.safeValue,
      analogSafeValue: action.analogSafeValue,
      sequenceId: action.sequenceId,
      mqttTopic: action.mqttTopic,
      mqttPayload: payload
    })
  } else {
    safety.updateSafetyAction(action.id, {
      name: action.name,
      description: action.description,
      type: action.type,
      enabled: action.enabled,
      outputChannels: action.outputChannels,
      safeValue: action.safeValue,
      analogSafeValue: action.analogSafeValue,
      sequenceId: action.sequenceId,
      mqttTopic: action.mqttTopic,
      mqttPayload: payload
    })
  }

  editingSafetyAction.value = null
  showFeedback('success', `Safety action ${isNewSafetyAction.value ? 'created' : 'updated'}`)
}

function deleteSafetyAction(actionId: string) {
  if (confirm('Delete this safety action?')) {
    safety.removeSafetyAction(actionId)
    showFeedback('success', 'Safety action deleted')
  }
}

function cancelEditSafetyAction() {
  editingSafetyAction.value = null
}

// Get available output channels for safety action configuration
const outputChannels = computed(() => {
  return Object.entries(store.channels)
    .filter(([_, config]) => config.channel_type === 'digital_output' || config.channel_type === 'voltage_output' || config.channel_type === 'current_output' || config.channel_type === 'analog_output')
    .map(([name, config]) => ({
      name,
      displayName: name,  // TAG is the only identifier
      type: config.channel_type
    }))
})

// Channel enable states (tracked separately for reactivity)
const channelEnabled = ref<Record<string, boolean>>({})

// Initialize enable states from store
function initializeEnableStates() {
  Object.keys(store.channels).forEach(name => {
    if (channelEnabled.value[name] === undefined) {
      // Reflect the backend's persisted enabled flag so the checkbox survives a
      // reload/project load (undefined → enabled, preserving prior behavior).
      channelEnabled.value[name] = (store.channels[name] as { enabled?: boolean })?.enabled !== false
    }
  })
}

// Toggle channel enable state
function toggleChannelEnabled(channelName: string) {
  const enabled = !channelEnabled.value[channelName]
  channelEnabled.value[channelName] = enabled
  // Mirror into the store so a project save captures the disabled state — the
  // backend's update response doesn't echo config back, so the store would
  // otherwise keep the stale (enabled) value.
  store.setChannelEnabled(channelName, enabled)
  // Send update to backend
  if (mqtt.connected.value) {
    mqtt.updateChannelConfig(channelName, { enabled })
    markDirty()
  }
}

// Numeric channel fields that must be sent as numbers (not strings from HTML inputs)
const NUMERIC_CHANNEL_FIELDS = new Set([
  'counter_min_freq', 'counter_max_freq', 'pulses_per_unit', 'initial_count',
  'modbus_address', 'modbus_slave_id', 'scale_slope', 'scale_offset',
  'voltage_range', 'current_range_ma', 'pulse_frequency', 'pulse_duty_cycle',
  'eng_units_min', 'eng_units_max', 'pre_scaled_min', 'pre_scaled_max',
  'scaled_min', 'scaled_max', 'output_setpoint', 'voltage_threshold',
])

// ---------------------------------------------------------------------------
// Inline Edit Guard
// ---------------------------------------------------------------------------
// Tracks the currently-focused inline input so that live value re-renders
// (store.values updates at 2-4 Hz) do NOT overwrite what the user is typing.
// While a cell is focused we serve a local copy of the value; on blur we
// flush the edit to the backend and release the guard.
const inlineEditCell = ref<{ channel: string; field: string } | null>(null)
const inlineEditValue = ref<string>('')

function isEditingCell(channel: string, field: string): boolean {
  const c = inlineEditCell.value
  return c !== null && c.channel === channel && c.field === field
}

function onInlineFocus(channel: string, field: string, currentValue: any) {
  inlineEditCell.value = { channel, field }
  inlineEditValue.value = currentValue != null ? String(currentValue) : ''
}

function onInlineInput(event: Event) {
  inlineEditValue.value = (event.target as HTMLInputElement).value
}

function onInlineBlurText(channel: string, field: string) {
  updateChannelField(channel, field, inlineEditValue.value)
  inlineEditCell.value = null
  inlineEditValue.value = ''
}

function onInlineBlurNumeric(channel: string, field: string) {
  updateChannelField(channel, field, parseFloat(inlineEditValue.value))
  inlineEditCell.value = null
  inlineEditValue.value = ''
}

// Current-input SCALED MIN/MAX edit the 4-20mA engineering range
// (eng_units_min/max) — the SAME fields the side panel's "4-20mA Scaling"
// section and the backend's scale_four_twenty() use. The table previously
// edited scaled_min/scaled_max (map-scaling fields), which the side panel never
// touches, so the two never matched. Writing a bound also enables
// four_twenty_scaling so the value actually scales.
function onCurrentScaledBlur(channel: string, which: 'min' | 'max') {
  const raw = inlineEditValue.value
  inlineEditCell.value = null
  inlineEditValue.value = ''
  if (!canEdit.value) return
  if (raw.trim() === '') return
  const val = parseFloat(raw)
  if (isNaN(val)) {
    showFeedback('error', `Invalid number: "${raw}"`)
    return
  }
  const field = which === 'min' ? 'eng_units_min' : 'eng_units_max'
  mqtt.updateChannelConfig(channel, { [field]: val, four_twenty_scaling: true })
  markDirty()
}

// Current-input RAW range = the mA span (default 0-20, or 4-20 once 4-20mA
// scaling is on). The SCALED range shows the engineering bounds (eng_units), but
// falls back to the RAW range when no scaling is configured — so an unscaled
// channel reads as a passthrough (e.g. 0-20) instead of an arbitrary 0-100.
function currentRawMin(config: any): number {
  return config.pre_scaled_min ?? (config.four_twenty_scaling ? 4 : 0)
}
function currentRawMax(config: any): number {
  return config.pre_scaled_max ?? 20
}
function currentScaledMin(config: any): number {
  return config.eng_units_min ?? config.scaled_min ?? currentRawMin(config)
}
function currentScaledMax(config: any): number {
  return config.eng_units_max ?? config.scaled_max ?? currentRawMax(config)
}

// When the user turns on 4-20mA scaling, seed the alarm limits (low_limit /
// high_limit — the bounds that turn the value red) to the engineering scale
// range, so they default to something meaningful instead of the raw mA range.
// This is a one-time initialization on activation: if the eng_units aren't
// entered yet, defer until they are; once seeded we don't keep overwriting, so
// the user can still customize the limits afterward.
const pendingLimitInit = ref(false)

function seedLimitsFromScale() {
  const ec = editingConfig.value
  if (!ec) return
  const lo = ec.moduleConfig.eng_units_min
  const hi = ec.moduleConfig.eng_units_max
  if (lo == null || hi == null) return false
  ec.config.low_limit = lo
  ec.config.high_limit = hi
  markDirty()
  return true
}

function onFourTwentyToggle() {
  const ec = editingConfig.value
  if (!ec) return
  if (ec.moduleConfig.four_twenty_scaling) {
    // Seed now if the range is already known, otherwise wait for it.
    pendingLimitInit.value = !seedLimitsFromScale()
  } else {
    pendingLimitInit.value = false
  }
}

function onScaleRangeChange() {
  if (pendingLimitInit.value && seedLimitsFromScale()) {
    pendingLimitInit.value = false
  }
}

// Inline edit of a Modbus write channel's value. Editable only in Edit mode,
// but persists even while acquiring (output_setpoint is an operational field
// that bypasses the acquisition lockout). For continuous-write channels we
// also push the new value live so the poller writes it immediately; one-time
// channels only send via the trigger button.
function onModbusWriteValueBlur(channel: string) {
  const raw = inlineEditValue.value
  inlineEditCell.value = null
  inlineEditValue.value = ''
  // Operational field — persist regardless of Edit mode / acquisition state.
  if (raw.trim() === '') return
  const val = parseFloat(raw)
  if (isNaN(val)) {
    showFeedback('error', `Invalid write value: "${raw}"`)
    return
  }
  if (!mqtt.connected.value) {
    showFeedback('error', 'Not connected to MQTT broker')
    return
  }
  // Operational value (the number written to the register) — NOT marked dirty.
  // The next explicit Save still picks it up from store.channels via the
  // updateChannelConfig round-trip, but it doesn't flag the project as
  // modified just because the operator nudged a setpoint.
  mqtt.updateChannelConfig(channel, { output_setpoint: val })
  const cfg = store.channels[channel]
  if (cfg?.modbus_write_mode === 'continuous' && store.isAcquiring) {
    // Update what the continuous poller writes from now on.
    mqtt.setOutput(channel, val)
  }
}

// One-time Modbus write (FC6): send the channel's configured value to the
// register once. Reuses the output-set path, which routes Modbus writes to
// modbus_reader.write_channel. Visible only for onetime-write channels.
function triggerModbusWrite(channel: string) {
  const config = store.channels[channel]
  if (!config) return
  // One-time write is an operational action — allowed regardless of Edit mode
  // or acquisition state (the Modbus connection is open once the device is
  // configured; the write goes straight to the register via FC6).
  const value = Number(config.output_setpoint ?? 0)
  const result = mqtt.setOutput(channel, value)
  if (result.success) {
    showFeedback('success', `Wrote ${value} to ${channel}`)
  } else if (result.error) {
    showFeedback('error', result.error)
  }
}

// Toggle a digital output ON/OFF immediately. Operational — bypasses Edit mode
// so it's usable during acquisition. The visible state follows the live value
// broadcast back from the device, not an optimistic flip.
function toggleDigitalOutput(channel: string) {
  if (!mqtt.connected.value) {
    showFeedback('error', 'Not connected to MQTT broker')
    return
  }
  // Don't actuate hardware unless acquisition is running — the DAQ output task
  // only exists while acquiring. (The backend also rejects this, but gate here
  // so we never send the command and the button reflects it.)
  if (!store.isAcquiring) {
    showFeedback('warning', 'Start acquisition before controlling outputs')
    return
  }
  const current = !!store.values[channel]?.value
  const next = current ? 0 : 1
  const result = mqtt.setOutput(channel, next)
  if (!result.success && result.error) {
    showFeedback('error', result.error)
  }
}

// OUTPUT column for analog outputs (mA-OUT / V-OUT). Persists output_setpoint
// in the project config AND pushes the value live to hardware via setOutput
// when acquisition is running. Clamped to the card's hardware range so a typo
// can't drive the channel out of spec. Bypasses updateChannelField on purpose
// because that helper is gated by editMode/!isAcquiring; the OUTPUT column is
// operational and must work in both states.
function onInlineBlurOutputSetpoint(channel: string) {
  const raw = inlineEditValue.value
  inlineEditCell.value = null
  inlineEditValue.value = ''
  if (!canSetOutput.value) return
  if (raw.trim() === '') return  // empty = no change
  const val = parseFloat(raw)
  if (isNaN(val)) {
    showFeedback('error', `Invalid output value: "${raw}"`)
    return
  }
  if (!mqtt.connected.value) {
    showFeedback('error', 'Not connected to MQTT broker')
    return
  }
  const config = store.channels[channel]
  let min = 0
  let max = 20
  if (config?.channel_type === 'voltage_output' || config?.channel_type === 'analog_output') {
    const vr = Number(config.voltage_range ?? 10)
    const ao = (config.ao_range || '').toLowerCase()
    // Bipolar ranges (±5V, ±10V) start at -vr; unipolar (0-5V, 0-10V) at 0
    min = (ao.includes('pm') || ao.includes('+-') || ao.includes('±') || ao.includes('-')) ? -vr : 0
    max = vr
  } else if (config?.channel_type === 'current_output') {
    min = 0
    max = Number(config.current_range_ma ?? 20)
  }
  const clamped = Math.max(min, Math.min(max, val))
  // Operational setpoint — NOT marked dirty (same rationale as Modbus write
  // values). Explicit Save still persists the new setpoint to the project file.
  mqtt.updateChannelConfig(channel, { output_setpoint: clamped })
  if (store.isAcquiring) {
    const result = mqtt.setOutput(channel, clamped)
    if (!result.success && result.error) {
      showFeedback('error', result.error)
    }
  }
}

/** Return the display value for an inline input.
 *  If the cell is currently focused, return the local edit buffer so the
 *  user's keystrokes are not overwritten by incoming store updates. */
function inlineValue(channel: string, field: string, storeValue: any): any {
  return isEditingCell(channel, field) ? inlineEditValue.value : storeValue
}

// Value to show in an analog-output channel's inline setpoint cell. Prefers the
// live value so external writes (sequences, scripts, safety actions) are
// reflected — not just what the user last typed — and falls back to the
// configured setpoint. The inline-edit guard still serves the user's own typed
// value while the cell is focused, so live updates don't fight the keyboard.
function outputCellValue(name: string, config: { output_setpoint?: number }): number {
  const live = store.values[name]?.value
  if (typeof live === 'number' && !Number.isNaN(live)) return live
  return config.output_setpoint ?? 0
}

// Counter input channel types that share an NI 9361's module-wide threshold.
const COUNTER_INPUT_TYPES = new Set(['counter', 'counter_input', 'frequency_input'])

// Propagate a counter threshold change to every counter channel on the SAME
// physical module (the NI 9361 uses one comparator threshold for the whole
// module). Counters on OTHER cards are left untouched — scoping is by the device
// prefix of the physical channel (e.g. "cDAQ…Mod1" from "cDAQ…Mod1/ctr0").
function propagateCounterThreshold(sourceName: string, value: number) {
  const src = store.channels[sourceName] as any
  if (!src || !COUNTER_INPUT_TYPES.has(src.channel_type)) return
  const srcDevice = String(src.physical_channel || '').split('/')[0]
  if (!srcDevice) return
  const clamped = Math.max(1.0, Math.min(4.0, value))
  for (const [name, cfg] of Object.entries(store.channels)) {
    const c = cfg as any
    if (!COUNTER_INPUT_TYPES.has(c.channel_type)) continue
    if (String(c.physical_channel || '').split('/')[0] !== srcDevice) continue
    // Update the local store immediately (source + siblings) so the UI reflects
    // the module-wide value, and push siblings to the backend (the source is
    // already sent by the caller).
    c.voltage_threshold = clamped
    if (name !== sourceName) {
      mqtt.updateChannelConfig(name, { voltage_threshold: clamped })
    }
  }
}

// Update a single channel field inline (for editable table cells)
function updateChannelField(channelName: string, field: string, value: any) {
  if (!canEdit.value) return
  if (!mqtt.connected.value) {
    showFeedback('error', 'Not connected to MQTT broker')
    return
  }
  // Coerce numeric fields from string (HTML inputs) to number.
  // Reject (don't silently zero) invalid input — Mike should see the error
  // immediately if he typos a value, not realize it after the fact.
  let coerced = value
  if (NUMERIC_CHANNEL_FIELDS.has(field) && typeof value === 'string') {
    if (value.trim() === '') {
      // Empty string — treat as no change
      return
    }
    coerced = parseFloat(value)
    if (isNaN(coerced)) {
      showFeedback('error', `Invalid number for ${field}: "${value}"`)
      return  // Don't save garbage as 0
    }
  }

  // Auto-enable map scaling when user sets any scaling field via the inline table.
  // This makes scaling "just work" without needing a separate checkbox or dropdown.
  const SCALING_FIELDS = new Set(['pre_scaled_min', 'pre_scaled_max', 'scaled_min', 'scaled_max'])
  if (SCALING_FIELDS.has(field)) {
    const config = store.channels[channelName]
    if (config && (!config.scale_type || config.scale_type === 'none')) {
      mqtt.updateChannelConfig(channelName, { [field]: coerced, scale_type: 'map' })
      markDirty()
      return
    }
  }

  mqtt.updateChannelConfig(channelName, { [field]: coerced })
  // Threshold is module-wide on the NI 9361 — mirror the change to the other
  // counters on the SAME card (not other cards).
  if (field === 'voltage_threshold') {
    propagateCounterThreshold(channelName, coerced)
  }
  markDirty()
}

// Flip a bidirectional DIO line (NI 9401/9402/9403) between input and output.
// Used by both the row's type cell and the side panel. The <select> is snapped
// back to the stored value right away; the store (and so the select, and which
// DI/DO tab the channel appears under) updates when the backend confirms.
function setDioDirection(channelName: string, event: Event) {
  const sel = event.target as HTMLSelectElement
  const requested = sel.value
  const config = store.channels[channelName]
  if (!config) return
  sel.value = config.channel_type
  if (!config.bidirectional) return
  if (requested !== 'digital_input' && requested !== 'digital_output') return
  if (requested === config.channel_type) return
  updateChannelField(channelName, 'channel_type', requested)
}

// ---------------------------------------------------------------------------
// Terminal Config Compatibility
// ---------------------------------------------------------------------------
// Different channel types support different terminal configurations.
// Current/TC/RTD/strain/IEPE/resistance channels REQUIRE differential — using
// RSE/NRSE on these causes wrong readings (e.g., RSE on a current input
// reads shunt voltage instead of current).
// Channel types that REQUIRE differential (physically differential by sensor
// design). NOTE: current inputs are intentionally NOT here — the DAQmx API reads
// current modules' shunt single-ended (RSE); see _CURRENT_INPUT_RSE_MODULES.
// Mirrors services/daq_service/terminal_config.py:_DIFFERENTIAL_ONLY_TYPES.
const _DIFFERENTIAL_ONLY_TYPES = new Set([
  'current_output',  // legacy; the ao path ignores terminal_config anyway
  'thermocouple', 'rtd',
  'strain', 'strain_input', 'bridge_input',
  'resistance', 'resistance_input',
  'iepe', 'iepe_input',
])

// Modules where add_ai_current_chan REQUIRES RSE (DAQmx rejects DIFF with
// -200077). The current section is physically differential through a built-in
// shunt, but the API treats it as RSE. Mirrors terminal_config.py.
const _CURRENT_INPUT_RSE_MODULES = new Set([
  'NI-9203', 'NI-9207', 'NI-9208', 'NI-9227', 'NI-9246', 'NI-9247', 'NI-9253',
])
// Counter/frequency-input channels accept exactly RSE or DIFFERENTIAL.
const _COUNTER_TERM_TYPES = new Set(['counter', 'counter_input', 'frequency_input'])

// Modules that are DIFF-only by hardware design even though their channel
// type (e.g., voltage_input) would normally allow RSE/NRSE.
// MUST stay in sync with services/daq_service/terminal_config.py.
const _DIFFERENTIAL_ONLY_MODULES = new Set([
  // Simultaneous-sampling voltage modules
  'NI-9215', 'NI-9220', 'NI-9222', 'NI-9223', 'NI-9224', 'NI-9225',
  // Isolated voltage modules
  'NI-9229', 'NI-9239',
  // IEPE/Sound&Vibration
  'NI-9230', 'NI-9231', 'NI-9232', 'NI-9234', 'NI-9250', 'NI-9251',
  // Strain/bridge
  'NI-9219', 'NI-9237',
  // Thermocouple/RTD
  'NI-9211', 'NI-9213', 'NI-9214', 'NI-9216', 'NI-9217', 'NI-9226',
  // Current input
  'NI-9203', 'NI-9207', 'NI-9208', 'NI-9227', 'NI-9246', 'NI-9247', 'NI-9253',
])

// Extract the canonical "NI-####" model key from a DAQmx product type, ignoring
// connector-variant suffixes ("NI 9207 (DSUB)" / "NI 9207 (BNC)" → "NI-9207")
// and accepting a bare model number ("9215" → "NI-9215"). Returns '' if none.
function _moduleModelKey(moduleType: string | undefined | null): string {
  if (!moduleType) return ''
  const m = String(moduleType).match(/NI[\s_-]?(\d{3,4})/i)
  if (m) return `NI-${m[1]}`
  const n = moduleType.trim().toUpperCase().replace(/\s+/g, '-')
  return n.startsWith('NI-') ? n : `NI-${n}`
}

function isModuleDifferentialOnly(moduleType: string | undefined | null): boolean {
  if (!moduleType) return false
  return _DIFFERENTIAL_ONLY_MODULES.has(_moduleModelKey(moduleType))
}

// True if this module's CURRENT channels require RSE (e.g. the NI 9207's current
// section). Distinct from isModuleDifferentialOnly, which governs voltage channels
// on the same module. Mirrors terminal_config.py:is_module_current_rse.
function isModuleCurrentRse(moduleType: string | undefined | null): boolean {
  if (!moduleType) return false
  return _CURRENT_INPUT_RSE_MODULES.has(_moduleModelKey(moduleType))
}

/**
 * Look up the module type (e.g., 'NI-9215') from a physical channel string
 * by walking the discovery result. Falls back to null if not found.
 *
 * Example: physical_channel='cDAQ1Mod1/ai0' -> module='cDAQ1Mod1' -> 'NI-9215'
 */
function lookupModuleType(physicalChannel: string | undefined): string | null {
  if (!physicalChannel) return null
  // Module name is everything before the first '/'
  const slash = physicalChannel.indexOf('/')
  if (slash < 0) return null
  const moduleName = physicalChannel.substring(0, slash)
  // Search the discovery result
  const result = discoveryResult.value
  if (!result?.chassis) return null
  for (const chassis of result.chassis) {
    for (const mod of chassis.modules || []) {
      if (mod.name === moduleName || mod.device === moduleName) {
        return mod.product_type || mod.type || null
      }
    }
  }
  return null
}

function getAllowedTerminalConfigs(channelType: string | undefined, physicalChannel?: string, moduleType?: string | null) {
  // Prefer the module type stored on the channel (from backend config) so limiting
  // works without a live discovery scan; fall back to the discovery result.
  // Rule ORDER mirrors terminal_config.py:allowed_for — current is checked BEFORE
  // the diff-only-module rule because a combo module (NI 9207) needs DIFF for its
  // voltage section AND RSE for its current section.
  const mt = moduleType || lookupModuleType(physicalChannel)
  // TERMINAL_CONFIGS values are inconsistently cased ('differential' but 'RSE'),
  // so compare case-insensitively.
  const is = (t: { value: string }, v: string) => t.value.toLowerCase() === v

  // Counter / frequency inputs: RSE or DIFFERENTIAL only.
  if (channelType && _COUNTER_TERM_TYPES.has(channelType)) {
    return TERMINAL_CONFIGS.filter(t => is(t, 'rse') || is(t, 'differential'))
  }
  // Current inputs: RSE on known RSE-required modules; permissive otherwise.
  if (channelType === 'current_input' || channelType === 'current') {
    if (isModuleCurrentRse(mt)) {
      return TERMINAL_CONFIGS.filter(t => is(t, 'rse'))
    }
    return TERMINAL_CONFIGS
  }
  // DIFF-only modules (e.g. the NI 9207 voltage section, NI-9215, …).
  if (isModuleDifferentialOnly(mt)) {
    return TERMINAL_CONFIGS.filter(t => is(t, 'differential'))
  }
  // DIFF-only channel types (TC, RTD, strain, IEPE, resistance).
  if (channelType && _DIFFERENTIAL_ONLY_TYPES.has(channelType)) {
    return TERMINAL_CONFIGS.filter(t => is(t, 'differential'))
  }
  return TERMINAL_CONFIGS
}

// Resolve the terminal-config value to show in a <select>. If the stored value
// isn't an allowed option for this channel/module (e.g. a stale 'rse' on a
// DIFF-only NI 9207), fall back to the first allowed option so the dropdown shows
// a valid choice instead of going blank.
function terminalConfigForDisplay(channelType: string | undefined, physicalChannel: string | undefined, current: string | undefined, moduleType?: string | null): string {
  const allowed = getAllowedTerminalConfigs(channelType, physicalChannel, moduleType)
  if (!allowed.length) return current || 'differential'
  // Match the stored value case-insensitively (terminal configs are stored as
  // 'rse' but the option value is 'RSE') and return the option's EXACT value so
  // the <select> highlights it instead of going blank.
  const match = allowed.find(t => t.value.toLowerCase() === String(current || '').toLowerCase())
  return match ? match.value : (allowed[0]?.value ?? 'differential')
}

// Best-effort module type for a channel, in priority order: the backend-supplied
// module_type, the live discovery result, then the auto-generated description
// ("NI 9207 (DSUB) - …"). The description fallback means option-limiting works
// even before the backend sends module_type (older build / retained config).
function channelModuleType(config: any): string | null {
  const NI_MODEL = /\bNI[\s-]?\d{3,4}\b/i
  // Return the model substring ("NI 9207" out of "NI 9207 (DSUB)") so the
  // matchers don't choke on connector-variant suffixes. Sources in priority
  // order: backend module_type, discovery, then the auto-generated description.
  for (const cand of [config?.module_type, lookupModuleType(config?.physical_channel), config?.description]) {
    const m = cand ? String(cand).match(NI_MODEL) : null
    if (m) return m[0]
  }
  return config?.module_type || lookupModuleType(config?.physical_channel) || null
}

// CJC source options — only meaningful for thermocouple channels.
// For non-thermocouple channels, the field is ignored entirely.
const CJC_SOURCES = [
  { value: 'internal', label: 'INT', description: "Module's built-in CJC sensor (most common)" },
  { value: 'constant', label: 'CONST', description: 'Fixed temperature (e.g., 0°C ice bath)' },
  { value: 'channel', label: 'EXT', description: 'External RTD on another channel' },
]
function isCjcRelevant(channelType: string | undefined) {
  return channelType === 'thermocouple'
}

// ---------------------------------------------------------------------------
// Column Resize (drag dividers between column headers)
// Widths stored as PERCENTAGE of the table width so they scale with the
// browser window. Persisted per-tab in localStorage across page reloads.
// ---------------------------------------------------------------------------
const COL_WIDTH_STORAGE_KEY = 'iccsflux.config.columnWidths.v2'

// Map: tab -> { colKey -> percentage of table width (0-100) }
const columnWidths = ref<Record<string, Record<string, number>>>(loadColumnWidths())

function loadColumnWidths(): Record<string, Record<string, number>> {
  try {
    const raw = localStorage.getItem(COL_WIDTH_STORAGE_KEY)
    return raw ? JSON.parse(raw) : {}
  } catch {
    return {}
  }
}

function saveColumnWidths() {
  try {
    localStorage.setItem(COL_WIDTH_STORAGE_KEY, JSON.stringify(columnWidths.value))
  } catch (e) {
    console.warn('Could not save column widths', e)
  }
}

function colKey(th: HTMLElement): string | null {
  return th.dataset?.colKey || null
}

let _resizeCol: HTMLElement | null = null
let _resizeStartX = 0
let _resizeStartW = 0
let _resizeTableW = 0

function onColResizeStart(event: MouseEvent) {
  // Stop browser default drag/select behavior FIRST, before any other work
  event.preventDefault()
  event.stopPropagation()

  const handle = event.target as HTMLElement
  if (!handle || !handle.classList.contains('col-resize-handle')) return
  const th = handle.parentElement as HTMLElement
  if (!th) return
  // Find the table to compute percentage relative to its width
  const table = th.closest('table') as HTMLElement | null
  if (!table) return
  _resizeCol = th
  _resizeStartX = event.clientX
  _resizeStartW = th.offsetWidth
  _resizeTableW = table.offsetWidth
  handle.classList.add('dragging')
  // Mark the row so CSS can disable text selection on all headers
  const row = th.parentElement as HTMLElement | null
  if (row) row.classList.add('resizing')
  document.body.style.cursor = 'col-resize'
  document.addEventListener('mousemove', onColResizeMove)
  document.addEventListener('mouseup', onColResizeEnd)
}

function _findColElement(colKey: string, table: HTMLElement | null): HTMLElement | null {
  if (!table || !colKey) return null
  return table.querySelector(`colgroup col[data-col-key="${colKey}"]`)
}

function onColResizeMove(event: MouseEvent) {
  if (!_resizeCol) return
  const key = colKey(_resizeCol)
  if (!key) return
  const diff = event.clientX - _resizeStartX
  // VALUE must never shrink below its 140px no-truncate floor; other columns
  // bottom out at 40px.
  const minW = key === 'value' ? 140 : 40
  const newWidth = Math.max(minW, _resizeStartW + diff)
  // Apply as percentage so it scales with table width
  const pct = (newWidth / _resizeTableW) * 100
  // Update the reactive store — the <colgroup><col data-col-key="..."> elements
  // bind their width to colWidthStyle(), so this single update flows to both
  // the visual width AND the persisted state. No more JS-vs-Vue style fight.
  const tab = activeTypeTab.value || 'all'
  if (!columnWidths.value[tab]) columnWidths.value[tab] = {}
  columnWidths.value[tab][key] = Math.round(pct * 100) / 100
}

function onColResizeEnd() {
  if (_resizeCol) {
    const handle = _resizeCol.querySelector('.col-resize-handle')
    if (handle) handle.classList.remove('dragging')
    const row = _resizeCol.parentElement as HTMLElement | null
    if (row) row.classList.remove('resizing')
    // Reactive store was updated during onColResizeMove on every frame —
    // just persist it to localStorage now.
    saveColumnWidths()
  }
  _resizeCol = null
  document.body.style.cursor = ''
  document.removeEventListener('mousemove', onColResizeMove)
  document.removeEventListener('mouseup', onColResizeEnd)
}

// Returns just the width value (e.g., "12.5%" or "150px") — used by <colgroup>
function colWidthStyle(colKey: string, defaultWidth: string): string {
  const tab = activeTypeTab.value || 'all'
  const storedPct = columnWidths.value[tab]?.[colKey]
  if (storedPct) return `${storedPct}%`
  return defaultWidth
}

// Effective colgroup width per column. Centralizes two special cases so the
// per-tab column defs stay simple:
//  - 'description' is the single flexible column (absorbs leftover width so the
//    fixed columns don't grow proportionally / shift per tab).
//  - 'value' gets a 140px floor so "<number> [age] <unit>" doesn't truncate.
function colWidthFor(col: { key: string; width: string }): string {
  // DESCRIPTION is the flex column: width:100% makes it absorb all spare width in
  // table-layout:auto (every other column stays at its content size). A manual
  // resize still wins via the stored percentage.
  if (col.key === 'description') return colWidthStyle(col.key, '100%')
  // VALUE holds "<number> [age] <unit>" which clips below ~140px. Use a plain
  // 140px default (a CSS max()/calc() here is NOT honored by fixed-table column
  // sizing — the column silently falls back to auto and balloons). Still honors
  // a manual resize via the stored percentage.
  if (col.key === 'value') return colWidthStyle(col.key, '140px')
  // CHANNEL stays user-resizable (honors the stored width), but the invisible
  // .channel-sizer sets the column's min-content to the full physical-channel
  // path — so table-layout:auto refuses to shrink it below the text no matter
  // how far the user drags the handle in. Drag wider works; drag past the name
  // just stops at the name.
  return colWidthStyle(col.key, col.width)
}

// Minimum table width = the sum of every column's floor (with a real minimum for
// the otherwise-flexible DESCRIPTION column). With this, table-layout:fixed can
// never crush a column to nothing on a narrow window (which previously buried the
// description); the container just scrolls horizontally instead. On a wide window
// the table still fills 100% and DESCRIPTION absorbs the slack.
const DESCRIPTION_MIN_WIDTH = 200
const tableMinWidth = computed(() => {
  const px = (w: string) => { const n = parseFloat(w); return isNaN(n) ? 0 : n }
  let sum = 26 // select column
  for (const col of tableColumns.value) {
    if (col.key === 'description') sum += DESCRIPTION_MIN_WIDTH
    else if (col.key === 'value') sum += 140
    else sum += px(col.width)
  }
  sum += 120 // combined actions column (alarm + status + configure + delete)
  return sum
})

// Handle tag rename from inline edit (wrapper for renameChannel)
function handleTagRename(oldName: string, newName: string) {
  if (!canEdit.value) return
  newName = newName.trim()
  // If unchanged or empty, do nothing (will revert on next render)
  if (!newName || newName === oldName) return
  renameChannel(oldName, newName)
}

// Inline tag-name editing buffer. The grid re-renders constantly (the VALUE
// column ticks at the scan rate), and binding the input straight to `name`
// let each re-render reset the field mid-type. So while a tag cell is focused
// we hold the in-progress text here and bind the input to it; the value is only
// committed (renamed) on blur/enter.
const tagDraft = ref<{ name: string; value: string } | null>(null)

function tagInputValue(name: string): string {
  return tagDraft.value && tagDraft.value.name === name ? tagDraft.value.value : name
}
function onTagFocus(name: string) {
  tagDraft.value = { name, value: name }
}
function onTagInput(name: string, e: Event) {
  if (tagDraft.value && tagDraft.value.name === name) {
    tagDraft.value.value = (e.target as HTMLInputElement).value
  }
}
function commitTagEdit(name: string) {
  const draft = tagDraft.value
  tagDraft.value = null
  if (draft && draft.name === name) handleTagRename(name, draft.value)
}
function cancelTagEdit() {
  tagDraft.value = null
}

// Add new channel
function openAddChannelModal() {
  // Default source_type based on project_mode
  const projectMode = store.status?.project_mode || 'cdaq'

  // Determine channel_type based on active tab
  // If on a specific type tab, pre-select that type
  let defaultChannelType: ChannelType = 'thermocouple'
  if (activeTypeTab.value !== 'all') {
    // Map tab IDs to channel types (most are 1:1, but handle special cases)
    const tabToType: Record<string, ChannelType> = {
      'thermocouple': 'thermocouple',
      'rtd': 'rtd',
      'voltage_input': 'voltage_input',
      'current_input': 'current_input',
      'voltage_output': 'voltage_output',
      'current_output': 'current_output',
      'digital_input': 'digital_input',
      'digital_output': 'digital_output',
      'counter': 'counter_input',
      'pulse_output': 'pulse_output',
      'strain': 'strain_input',
      'iepe': 'iepe_input',
      'modbus': 'modbus_register',
      'rest_api': 'voltage_input'
    }
    defaultChannelType = tabToType[activeTypeTab.value] || 'thermocouple'
  }

  // Reset form
  manualPhysicalChannel.value = ''
  newChannelForm.value = {
    name: '',
    physical_channel: '',
    channel_type: defaultChannelType,
    // display_name removed - use name (TAG) everywhere
    unit: '',
    group: '',
    description: '',
    source_type: projectMode as 'cdaq' | 'crio' | 'opto22',
    node_id: '',
    // Modbus defaults — preselect first device + function matching the type
    modbus_device: modbusDevices.value[0]?.name || '',
    modbus_slave_id: 1,
    modbus_function: defaultChannelType === 'modbus_coil' ? 'coil' : 'holding',
    modbus_address: 0,
    modbus_data_type: 'float32',
    modbus_byte_format: 'big',
    modbus_write_mode: 'continuous',
    modbus_write_value: 0,
  }

  // Auto-select first available node for remote modes
  if (projectMode === 'crio' || projectMode === 'opto22') {
    const nodes = getAvailableNodes(projectMode)
    if (nodes.length > 0 && nodes[0]) {
      newChannelForm.value.node_id = nodes[0].id
    }
  }

  showAddChannelModal.value = true

  // Scan for hardware matching the project mode so the physical channel dropdown is populated
  if (!isScanning.value) {
    const mode = systemSettingsForm.value.project_mode || store.status?.project_mode || 'cdaq'
    mqtt.scanDevices(mode)
  }
}

function addNewChannel() {
  if (!newChannelForm.value.name) {
    showFeedback('error', 'Channel name is required')
    return
  }

  // Check for duplicate TAG - tags must be unique project-wide
  const tagName = newChannelForm.value.name.trim()
  if (store.channels[tagName]) {
    showFeedback('error', `Tag "${tagName}" already exists. Tags must be unique across all nodes.`)
    return
  }

  // Check for collision with other nodes (multi-node systems)
  const collision = mqtt.checkChannelCollision(tagName)
  if (collision.collides) {
    showFeedback('error', `Tag "${tagName}" is already owned by node "${collision.owner}". Tags must be unique across all nodes.`)
    return
  }

  if (!mqtt.connected.value) {
    showFeedback('error', 'Not connected to MQTT broker')
    return
  }

  // ===== Modbus channels: build config from the Modbus-specific fields =====
  if (isModbusChannel.value) {
    const f = newChannelForm.value
    if (!f.modbus_device) {
      showFeedback('error', 'Select a Modbus device')
      return
    }
    const fn = f.modbus_function
    const isWrite = fn === 'write_register'  // FC6 Write Single Register
    // Register type: FC6 writes a holding register. coil/discrete/holding/input map 1:1.
    const regType = isWrite ? 'holding' : fn
    // Coil/discrete are boolean → modbus_coil; holding/input/write → modbus_register
    const channelType: ChannelType = (fn === 'coil' || fn === 'discrete') ? 'modbus_coil' : 'modbus_register'
    const writeMode = isWrite ? f.modbus_write_mode : ''
    const physical = deriveModbusPath({
      device: f.modbus_device,
      slave: f.modbus_slave_id,
      registerType: regType,
      address: f.modbus_address,
      writeMode,
    })

    // Duplicate check on the derived path. Because the path includes the FC, a
    // read and a write to the same register are distinct and both allowed.
    for (const [existingTag, ec] of Object.entries(store.channels)) {
      if (modbusPathForChannel(ec) === physical) {
        showFeedback('error', `"${physical}" is already used by "${existingTag}"`)
        return
      }
    }

    // Byte format → byte_order + word_order (32-bit ordering conventions)
    const byteFmt: Record<string, { byte: string; word: string }> = {
      big:      { byte: 'big',    word: 'big'    },  // ABCD
      little:   { byte: 'little', word: 'little' },  // DCBA
      byteswap: { byte: 'little', word: 'big'    },  // BADC
      wordswap: { byte: 'big',    word: 'little' },  // CDAB
    }
    const order = byteFmt[f.modbus_byte_format] ?? byteFmt.big!

    const config: Record<string, any> = {
      name: tagName,
      physical_channel: physical,
      channel_type: channelType,
      unit: f.unit || '',
      group: f.group || 'Default',
      description: f.description,
      enabled: true,
      source_type: 'local',
      // Device binding: module references the chassis (Modbus device) directly
      module: f.modbus_device,
      modbus_slave_id: modbusSlaveId(f.modbus_slave_id),
      modbus_register_type: regType,
      modbus_address: Number(f.modbus_address) || 0,
      modbus_scale: 1.0,
      modbus_offset: 0.0,
    }
    if (isWrite) {
      // FC6 Write Single Register — 16-bit value, write mode, initial value
      config.modbus_data_type = f.modbus_data_type
      config.modbus_byte_order = 'big'
      config.modbus_word_order = 'big'
      config.modbus_write_mode = f.modbus_write_mode  // 'continuous' | 'onetime'
      config.output_setpoint = f.modbus_write_value    // value to write
    } else if (channelType === 'modbus_register') {
      // Read register — data type + byte order
      config.modbus_data_type = f.modbus_data_type
      config.modbus_byte_order = order.byte
      config.modbus_word_order = order.word
    } else {
      config.modbus_data_type = 'bool'
    }

    // New channels go through the create path (config/channel/update rejects
    // unknown channels).
    mqtt.createChannel(tagName, config)
    showFeedback('success', `Adding Modbus channel: ${tagName}`)
    channelEnabled.value[tagName] = true
    closeAddChannelModal()
    markDirty()
    return
  }

  // ===== Non-Modbus channels =====
  // Handle manual entry - use manualPhysicalChannel if "__manual__" was selected
  const physicalChannel = newChannelForm.value.physical_channel === '__manual__'
    ? manualPhysicalChannel.value
    : newChannelForm.value.physical_channel

  // Check for duplicate physical channel on the same source/node
  const resolvedPhysical = physicalChannel || tagName
  const newSourceType = newChannelForm.value.source_type || 'cdaq'
  const newNodeId = newChannelForm.value.node_id || ''
  for (const [existingTag, existingConfig] of Object.entries(store.channels)) {
    if (existingConfig.physical_channel === resolvedPhysical &&
        (existingConfig.source_type || 'cdaq') === newSourceType &&
        (existingConfig.node_id || '') === newNodeId) {
      showFeedback('error', `Physical channel "${resolvedPhysical}" is already used by tag "${existingTag}"`)
      return
    }
  }

  const config: Record<string, any> = {
    name: tagName,  // TAG is the only identifier
    physical_channel: resolvedPhysical,
    channel_type: newChannelForm.value.channel_type,
    // display_name removed - use name (TAG) everywhere
    unit: newChannelForm.value.unit || getDefaultUnit(newChannelForm.value.channel_type),
    group: newChannelForm.value.group || 'Default',
    description: newChannelForm.value.description,
    enabled: true,
    // Source tracking
    source_type: newChannelForm.value.source_type
  }

  // Add node_id for remote sources
  if (newChannelForm.value.source_type !== 'cdaq') {
    config.node_id = newChannelForm.value.node_id || ''
  }

  // Default the terminal configuration to the (first) allowed option for this
  // channel/module so the TERM column isn't blank on creation. Current input is
  // intentionally excluded: NI current modules are RSE-only in DAQmx and the
  // field isn't user-configurable, so we let the backend coerce it to RSE.
  const TERMINAL_RELEVANT_TYPES = new Set([
    'thermocouple', 'rtd', 'voltage_input', 'voltage',
    'strain', 'strain_input', 'bridge_input', 'iepe', 'iepe_input',
    'resistance', 'resistance_input', 'counter', 'counter_input', 'frequency_input',
  ])
  if (TERMINAL_RELEVANT_TYPES.has(newChannelForm.value.channel_type)) {
    const allowedTerms = getAllowedTerminalConfigs(newChannelForm.value.channel_type, resolvedPhysical)
    if (allowedTerms.length > 0) config.terminal_config = allowedTerms[0]!.value
  }

  // New channels go through the create path (config/channel/update rejects
  // unknown channels).
  mqtt.createChannel(tagName, config)
  showFeedback('success', `Adding channel: ${tagName}`)
  channelEnabled.value[tagName] = true
  closeAddChannelModal()
  markDirty()
}

function closeAddChannelModal() {
  showAddChannelModal.value = false
}

// Canonicalize any temperature-unit spelling ('degF', 'F', '°F', etc.) to the
// degree-symbol form, which is the canonical value stored/displayed everywhere
// (and the value used by the unit <select> options so they highlight correctly).
function canonicalTempUnit(unit?: string | null): string {
  const t = String(unit || '').toLowerCase().replace('°', '').replace('deg', '').trim()
  if (t === 'f') return '°F'
  if (t === 'k') return 'K'
  if (t === 'r') return '°R'
  return '°C'  // 'c', '', or anything unrecognized
}

// Render a unit for display: map temperature units to their degree symbol
// (degC -> °C, degF -> °F) while leaving all other units (V, mA, counts…) as-is.
function formatUnitSymbol(unit?: string | null): string {
  if (!unit) return ''
  const raw = String(unit).trim()
  const t = raw.toLowerCase().replace('°', '').replace('deg', '').trim()
  if (t === 'c') return '°C'
  if (t === 'f') return '°F'
  if (t === 'r') return '°R'
  if (t === 'k') return 'K'
  return raw  // non-temperature units pass through unchanged
}

function getDefaultUnit(channelType: ChannelType): string {
  const units: Record<ChannelType, string> = {
    thermocouple: '°C',
    rtd: '°C',
    voltage: 'V',
    current: 'mA',
    voltage_input: 'V',
    current_input: 'mA',
    analog_input: 'V',   // Generic analog input
    strain: 'µε',
    strain_input: 'µε',
    bridge_input: 'mV/V',
    iepe: 'g',
    iepe_input: 'g',
    resistance: 'Ω',
    resistance_input: 'Ω',
    counter: 'counts',
    counter_input: 'counts',
    counter_output: 'counts',
    frequency_input: 'Hz',
    pulse_output: 'Hz',
    digital_input: '',
    digital_output: '',
    voltage_output: 'V',
    current_output: 'mA',
    analog_output: 'V',  // Legacy
    modbus_register: '',
    modbus_coil: '',
    script: '',
    system: ''
  }
  return units[channelType] || ''
}

// Delete channel with dependency checking
function deleteChannel(channelName: string, event?: Event, opts?: { skipConfirm?: boolean }) {
  event?.stopPropagation()

  // skipConfirm is set by batch delete, which already confirmed the whole set
  // (including reference cleanup) in one dialog. Without it we'd pop a separate
  // "referenced in N places" warning for every channel — the spam Mike hit.
  if (!opts?.skipConfirm) {
    // Check for dependencies before deleting
    const refs = tagDeps.getTagReferences(channelName)
    let confirmMessage = `Delete channel "${channelName}"? This cannot be undone.`

    if (refs.length > 0) {
      const refSummary = refs.map(r => `  - ${r.type}: ${r.name} (${r.location})`).join('\n')
      confirmMessage = `"${channelName}" is referenced in ${refs.length} place(s):\n\n${refSummary}\n\nThese (alarm, recording, widgets, interlocks) will be cleaned up automatically. This cannot be undone.\n\nDelete channel?`
    }

    if (!confirm(confirmMessage)) {
      return
    }
  }

  if (!mqtt.connected.value) {
    showFeedback('error', 'Not connected to MQTT broker')
    return
  }

  // The backend blocks channel deletion during acquisition. Surface that
  // immediately instead of sending a command that gets silently rejected.
  if (store.isAcquiring) {
    showFeedback('error', 'Stop acquisition before deleting channels')
    return
  }

  // force: true — the user has already confirmed in the warning dialog above.
  // Without it, the backend's dependency tracker replies on .../delete/confirm
  // (which the frontend doesn't handle) and the channel never actually deletes.
  mqtt.sendNodeCommand('config/channel/delete', { channel: channelName, force: true })
  // Optimistically drop it from the local config now so the row disappears
  // immediately and a debounced autosave can't re-send it. The backend's
  // config/channel/deleted broadcast does the same thing idempotently.
  mqtt.removeChannelLocal(channelName)
  showFeedback('info', `Deleting channel: ${channelName}...`)

  // Cascade cleanup — these used to be the user's responsibility, leaving
  // orphaned widgets/scripts/alarms silently broken (audit Bug P5).
  cascadeChannelDelete(channelName)

  // Close config panel if this channel was selected
  if (selectedChannel.value === channelName) {
    closeConfigPanel()
  }

  // Remove from local enable state
  delete channelEnabled.value[channelName]
  markDirty()
}

// Remove all references to a deleted channel from widgets, recording config,
// alarms, etc. Called from deleteChannel() — the user has already confirmed
// in the warning dialog so we proceed to the actual cleanup.
function cascadeChannelDelete(channelName: string) {
  let removedWidgets = 0
  let removedFromRecording = false
  let removedAlarm = false

  // 1. Widgets — store has a helper that removes single-channel widgets
  // and prunes multi-channel widgets (charts) of the deleted channel.
  if (typeof (store as any).handleChannelDeleted === 'function') {
    try {
      removedWidgets = (store as any).handleChannelDeleted(channelName) || 0
    } catch (e) {
      console.warn('handleChannelDeleted failed:', e)
    }
  }

  // 2. Recording channel selection — if Mike had checked it for recording,
  // remove from the list so the next start_recording doesn't fail.
  const sel = store.selectedRecordingChannels
  if (Array.isArray(sel) && sel.includes(channelName)) {
    store.setSelectedRecordingChannels(sel.filter((n: string) => n !== channelName))
    removedFromRecording = true
  }

  // 3. Recording trigger channel — if it was the trigger channel, clear it.
  if (store.recordingConfig?.triggerChannel === channelName) {
    store.setRecordingConfig({ triggerChannel: '' })
  }

  // 4. Alarm config — drop the frontend alarm now (so the display updates
  // immediately and the debounced sync doesn't re-push it) AND tell the backend
  // to clean up its per-channel alarm.
  try {
    safety.deleteAlarmConfig(channelName)
    mqtt.sendNodeCommand('safety/alarm/delete', { channel: channelName })
    removedAlarm = true
  } catch (e) {
    // Non-fatal — alarm may not exist
  }

  // 5. Interlock conditions — any interlock with a condition referencing
  // this channel/variable becomes a dangling reference. Backend cascades
  // by removing those interlocks (critical+armed ones are protected).
  let removedInterlock = false
  try {
    mqtt.sendNodeCommand('safety/interlock/delete', { channel: channelName })
    removedInterlock = true
  } catch (e) {
    // Non-fatal
  }

  if (removedWidgets || removedFromRecording || removedAlarm || removedInterlock) {
    const parts: string[] = []
    if (removedWidgets) parts.push(`${removedWidgets} widget(s)`)
    if (removedFromRecording) parts.push('recording')
    if (removedAlarm) parts.push('alarm')
    if (removedInterlock) parts.push('interlock(s)')
    showFeedback('info', `Cleaned up references in ${parts.join(', ')}`)
  }
}

// Rename channel (change tag name)
function renameChannel(oldName: string, newName: string) {
  // Validate new name
  newName = newName.trim()
  if (!newName) {
    showFeedback('error', 'Tag name cannot be empty')
    return false
  }
  if (newName === oldName) {
    return false // No change
  }
  if (store.channels[newName]) {
    showFeedback('error', `Tag "${newName}" already exists`)
    return false
  }
  // Validate tag name format (alphanumeric + underscore/hyphen, starts with letter)
  if (!/^[a-zA-Z][a-zA-Z0-9_-]*$/.test(newName)) {
    showFeedback('error', 'Tag name must start with a letter and contain only letters, numbers, underscores, and hyphens')
    return false
  }

  if (!mqtt.connected.value) {
    showFeedback('error', 'Not connected to MQTT broker')
    return false
  }

  // Get the current config
  const config = store.channels[oldName]
  if (!config) {
    showFeedback('error', `Channel "${oldName}" not found`)
    return false
  }

  // Atomic backend rename via the update command's new_name field. Send ONLY
  // new_name (not the full config): the backend renames by moving the existing
  // channel object, preserving all its config, and a new_name-only payload
  // carries no "structural" fields — so it isn't rejected the way the old
  // create+delete was (that briefly double-bound the physical channel and the
  // grid cell snapped back to the original tag).
  mqtt.updateChannelConfig(oldName, { new_name: newName })

  // Optimistically move the entry locally so the grid reflects the new tag
  // immediately instead of waiting on (and appearing to "revert" before) the
  // backend's config broadcast, which then reconciles idempotently.
  store.channels[newName] = { ...config }
  delete store.channels[oldName]

  // Update local enabled state
  if (channelEnabled.value[oldName] !== undefined) {
    channelEnabled.value[newName] = channelEnabled.value[oldName]
    delete channelEnabled.value[oldName]
  }

  // Update all references (widgets, alarms, scripts, etc.)
  propagateChannelRename(oldName, newName)

  // Update selected channel if it was the renamed one
  if (selectedChannel.value === oldName) {
    selectedChannel.value = newName
  }

  showFeedback('success', `Renamed "${oldName}" to "${newName}"`)
  markDirty()
  return true
}

// Reset counter to zero
function resetCounter(channelName: string) {
  if (!mqtt.connected.value) {
    showFeedback('error', 'Not connected to MQTT broker')
    return
  }

  // Send reset command to backend
  mqtt.resetCounter(channelName)
  showFeedback('info', `Resetting counter: ${channelName}`)
}

// Validate entire configuration and generate report
function validateConfiguration() {
  isValidating.value = true
  const issues: ValidationIssue[] = []
  const channels = Object.entries(store.channels)

  try {
    // Track used physical channels to detect conflicts
    const physicalChannelMap = new Map<string, string[]>() // physical_channel -> tag_names[]

    for (const [tagName, config] of channels) {
      // Check 1: Required fields
      if (!tagName || tagName.trim() === '') {
        issues.push({
          channel: tagName || '(unnamed)',
          severity: 'error',
          category: 'Required Fields',
          message: 'Tag name is empty',
          fix: 'Click the tag name cell to rename the channel'
        })
      }

      if (!config.channel_type) {
        issues.push({
          channel: tagName,
          severity: 'error',
          category: 'Required Fields',
          message: 'Channel type is missing',
          fix: 'Open channel config and select a channel type (thermocouple, voltage, etc.)'
        })
      }

      if (!config.physical_channel || config.physical_channel.trim() === '') {
        issues.push({
          channel: tagName,
          severity: 'warning',
          category: 'Required Fields',
          message: 'Physical channel is not assigned',
          fix: 'Open channel config and assign a physical channel from discovered hardware'
        })
      } else {
        // Track physical channel usage
        const pc = config.physical_channel
        if (!physicalChannelMap.has(pc)) {
          physicalChannelMap.set(pc, [])
        }
        physicalChannelMap.get(pc)!.push(tagName)
      }

      // Check 2: Tag name format
      if (tagName && !/^[a-zA-Z][a-zA-Z0-9_-]*$/.test(tagName)) {
        issues.push({
          channel: tagName,
          severity: 'error',
          category: 'Naming',
          message: 'Tag name must start with a letter and contain only letters, numbers, underscores, and hyphens',
          fix: 'Click the tag name cell to rename it (e.g., "TT-101" or "temp_boiler_01")'
        })
      }

      // Check 3: Range validation (min <= max)
      if (config.min_value !== undefined && config.max_value !== undefined) {
        if (Number(config.min_value) > Number(config.max_value)) {
          issues.push({
            channel: tagName,
            severity: 'error',
            category: 'Range',
            message: `Min value (${config.min_value}) is greater than max value (${config.max_value})`,
            fix: 'Open channel config and swap the Min/Max values, or correct the range'
          })
        }
      }

      // Check 4: Engineering unit validation
      if (config.eu_min !== undefined && config.eu_max !== undefined) {
        if (Number(config.eu_min) > Number(config.eu_max)) {
          issues.push({
            channel: tagName,
            severity: 'error',
            category: 'Engineering Units',
            message: `EU min (${config.eu_min}) is greater than EU max (${config.eu_max})`,
            fix: 'Open channel config and correct the EU Min/Max range under scaling settings'
          })
        }
      }

      // Check 5: Thermocouple type required
      if (config.channel_type === 'thermocouple' && !config.thermocouple_type) {
        issues.push({
          channel: tagName,
          severity: 'error',
          category: 'Type Configuration',
          message: 'Thermocouple type is required for thermocouple channels',
          fix: 'Select a TC type (K, J, T, E, etc.) from the TC Type column or open channel config'
        })
      }

      // Check 6: RTD type required
      if (config.channel_type === 'rtd' && !config.rtd_type) {
        issues.push({
          channel: tagName,
          severity: 'error',
          category: 'Type Configuration',
          message: 'RTD type is required for RTD channels',
          fix: 'Select an RTD type (Pt100, Pt1000, etc.) from the RTD Type column or open channel config'
        })
      }

      // Check 7: Source type validation
      if (config.source_type === 'crio' && !config.node_id) {
        issues.push({
          channel: tagName,
          severity: 'warning',
          category: 'Source Configuration',
          message: 'cRIO source selected but no node_id specified',
          fix: 'Open channel config and assign a cRIO node ID, or change source type to match project mode'
        })
      }

      // Check 8: Disabled channels notice
      if (config.enabled === false) {
        issues.push({
          channel: tagName,
          severity: 'info',
          category: 'Status',
          message: 'Channel is disabled',
          fix: 'Toggle the enable checkbox to re-enable this channel'
        })
      }

      // Check 9: Alarm configuration validation
      if (config.hi_alarm !== undefined && config.hihi_alarm !== undefined) {
        const hi = Number(config.hi_alarm)
        const hihi = Number(config.hihi_alarm)
        if (!isNaN(hi) && !isNaN(hihi) && hi > hihi) {
          issues.push({
            channel: tagName,
            severity: 'warning',
            category: 'Alarms',
            message: `HI alarm (${hi}) is greater than HIHI alarm (${hihi})`,
            fix: 'Open channel config and set HIHI higher than HI (HIHI should be the more critical limit)'
          })
        }
      }

      if (config.lo_alarm !== undefined && config.lolo_alarm !== undefined) {
        const lo = Number(config.lo_alarm)
        const lolo = Number(config.lolo_alarm)
        if (!isNaN(lo) && !isNaN(lolo) && lo < lolo) {
          issues.push({
            channel: tagName,
            severity: 'warning',
            category: 'Alarms',
            message: `LO alarm (${lo}) is less than LOLO alarm (${lolo})`,
            fix: 'Open channel config and set LOLO lower than LO (LOLO should be the more critical limit)'
          })
        }
      }
    }

    // Check 10: Physical channel conflicts (multiple tags using same physical channel)
    for (const [physicalChannel, tagNames] of physicalChannelMap.entries()) {
      if (tagNames.length > 1) {
        for (const tagName of tagNames) {
          issues.push({
            channel: tagName,
            severity: 'error',
            category: 'Physical Channel Conflict',
            message: `Physical channel "${physicalChannel}" is used by multiple tags: ${tagNames.join(', ')}`,
            fix: 'Open channel config for one of the conflicting tags and reassign to a different physical channel, or delete the duplicate'
          })
        }
      }
    }

    // Sort issues by severity (error > warning > info) then by channel name
    const severityOrder = { error: 0, warning: 1, info: 2 }
    issues.sort((a, b) => {
      const severityDiff = severityOrder[a.severity] - severityOrder[b.severity]
      if (severityDiff !== 0) return severityDiff
      return a.channel.localeCompare(b.channel)
    })

    // Generate report
    const errorCount = issues.filter(i => i.severity === 'error').length
    validationReport.value = {
      timestamp: new Date().toISOString(),
      totalChannels: channels.length,
      validChannels: channels.length - new Set(issues.map(i => i.channel)).size,
      issues
    }

    showValidationModal.value = true

    if (errorCount === 0) {
      showFeedback('success', `Validation complete: ${issues.length} issue(s) found`)
    } else {
      showFeedback('warning', `Validation found ${errorCount} error(s)`)
    }
  } finally {
    isValidating.value = false
  }
}

function closeValidationModal() {
  showValidationModal.value = false
}

// Open system settings
function openSystemSettings() {
  const wd = store.status?.watchdog_output
  systemSettingsForm.value = {
    project_name: projectFiles.currentProjectData.value?.name || projectFiles.currentProject.value?.replace('.json', '') || '',
    scan_rate_hz: store.status?.scan_rate_hz || 4,
    publish_rate_hz: store.status?.publish_rate_hz || 4,
    project_mode: (store.status?.project_mode as 'cdaq' | 'crio' | 'opto22' | 'cfp') || 'cdaq',
    watchdog_output: {
      enabled: wd?.enabled || false,
      channel: wd?.channel || '',
      frequency_hz: wd?.frequency_hz || 1.0
    },
    confirm_output_changes: (projectFiles.currentProjectData.value?.system as any)?.confirm_output_changes ?? false,
    alarm_flood: (projectFiles.currentProjectData.value?.safety as any)?.alarmFlood ?? { threshold: 10, window_s: 60 },
    log_level: (store.status?.log_level as 'DEBUG' | 'INFO' | 'WARNING' | 'ERROR') || 'INFO',
    log_max_file_size_mb: store.status?.log_max_file_size_mb ?? 50,
    log_backup_count: store.status?.log_backup_count ?? 3,
    service_heartbeat_interval_sec: store.status?.service_heartbeat_interval_sec ?? 2.0,
    service_health_timeout_sec: store.status?.service_health_timeout_sec ?? 10.0,
    service_shutdown_timeout_sec: store.status?.service_shutdown_timeout_sec ?? 10.0,
    service_command_ack_timeout_sec: store.status?.service_command_ack_timeout_sec ?? 5.0,
    dataviewer_retention_days: store.status?.dataviewer_retention_days ?? 30,
    notifications: (projectFiles.currentProjectData.value?.system as any)?.notifications ?? getDefaultNotificationSettings()
  }
  showSystemSettings.value = true
}

function saveSystemSettings() {
  if (!mqtt.connected.value) {
    showFeedback('error', 'Not connected to MQTT broker')
    return
  }

  // Update project name if changed
  const newName = systemSettingsForm.value.project_name.trim()
  if (newName && projectFiles.currentProjectData.value && newName !== projectFiles.currentProjectData.value.name) {
    projectFiles.currentProjectData.value.name = newName
    projectFiles.markDirty()
  }

  // Persist project_mode into project data for saving
  const newMode = systemSettingsForm.value.project_mode
  if (projectFiles.currentProjectData.value) {
    if (!projectFiles.currentProjectData.value.system) {
      projectFiles.currentProjectData.value.system = {} as any
    }
    (projectFiles.currentProjectData.value.system as any).project_mode = newMode
    ;(projectFiles.currentProjectData.value.system as any).confirm_output_changes = systemSettingsForm.value.confirm_output_changes
    ;(projectFiles.currentProjectData.value.system as any).notifications = systemSettingsForm.value.notifications
    ;(projectFiles.currentProjectData.value.system as any).log_level = systemSettingsForm.value.log_level
    ;(projectFiles.currentProjectData.value.system as any).log_max_file_size_mb = systemSettingsForm.value.log_max_file_size_mb
    ;(projectFiles.currentProjectData.value.system as any).log_backup_count = systemSettingsForm.value.log_backup_count
    ;(projectFiles.currentProjectData.value.system as any).service_heartbeat_interval_sec = systemSettingsForm.value.service_heartbeat_interval_sec
    ;(projectFiles.currentProjectData.value.system as any).service_health_timeout_sec = systemSettingsForm.value.service_health_timeout_sec
    ;(projectFiles.currentProjectData.value.system as any).service_shutdown_timeout_sec = systemSettingsForm.value.service_shutdown_timeout_sec
    ;(projectFiles.currentProjectData.value.system as any).service_command_ack_timeout_sec = systemSettingsForm.value.service_command_ack_timeout_sec
    ;(projectFiles.currentProjectData.value.system as any).dataviewer_retention_days = systemSettingsForm.value.dataviewer_retention_days
    // Persist alarm flood settings in safety section
    if (!(projectFiles.currentProjectData.value as any).safety) {
      ;(projectFiles.currentProjectData.value as any).safety = {}
    }
    ;(projectFiles.currentProjectData.value as any).safety.alarmFlood = systemSettingsForm.value.alarm_flood
    projectFiles.markDirty()
  }

  // Send notification config to backend
  if (systemSettingsForm.value.notifications.twilio.enabled || systemSettingsForm.value.notifications.email.enabled) {
    mqtt.sendNodeCommand('notifications/config/update', systemSettingsForm.value.notifications)
  }

  // Warn if channels don't match the selected project mode
  const mismatchedChannels = Object.values(store.channels).filter(
    ch => ch.source_type && ch.source_type !== newMode
  )
  if (mismatchedChannels.length > 0) {
    showFeedback('warning', `${mismatchedChannels.length} channel(s) are configured for "${mismatchedChannels[0]!.source_type}" but project mode is "${newMode}". Update channels individually if needed.`)
  }

  mqtt.sendNodeCommand('config/system/update', {
    scan_rate_hz: systemSettingsForm.value.scan_rate_hz,
    publish_rate_hz: systemSettingsForm.value.publish_rate_hz,
    project_mode: systemSettingsForm.value.project_mode,
    watchdog_output: systemSettingsForm.value.watchdog_output,
    alarm_flood: systemSettingsForm.value.alarm_flood,
    log_level: systemSettingsForm.value.log_level,
    log_max_file_size_mb: systemSettingsForm.value.log_max_file_size_mb,
    log_backup_count: systemSettingsForm.value.log_backup_count,
    service_heartbeat_interval_sec: systemSettingsForm.value.service_heartbeat_interval_sec,
    service_health_timeout_sec: systemSettingsForm.value.service_health_timeout_sec,
    service_shutdown_timeout_sec: systemSettingsForm.value.service_shutdown_timeout_sec,
    service_command_ack_timeout_sec: systemSettingsForm.value.service_command_ack_timeout_sec,
    dataviewer_retention_days: systemSettingsForm.value.dataviewer_retention_days,
  })
  showFeedback('info', 'Updating system settings...')
  showSystemSettings.value = false
}

// Open Auto-Gen Widgets modal
function autoGenerateWidgets() {
  // Reset form with all types selected by default
  autoGenForm.value.channelTypes = availableChannelTypes.map(t => t.id)
  showAutoGenModal.value = true
}

// Get count of channels matching current auto-gen filter
function getAutoGenChannelCount(): number {
  return Object.keys(store.channels).filter(name => {
    const ch = store.channels[name]
    if (!ch) return false
    if (autoGenForm.value.onlyEnabled && channelEnabled.value[name] === false) return false
    return autoGenForm.value.channelTypes.includes(ch.channel_type)
  }).length
}

// Execute auto-generation with current settings
function executeAutoGenWidgets() {
  const channelCount = getAutoGenChannelCount()

  if (channelCount === 0) {
    showFeedback('info', 'No channels match the selected filters')
    return
  }

  // Filter channels based on settings - receives ChannelConfig from store
  const selectedTypes = autoGenForm.value.channelTypes
  const onlyEnabled = autoGenForm.value.onlyEnabled
  const channelFilter = (ch: any) => {
    if (!ch) return false
    // Check if enabled (if onlyEnabled filter is active)
    if (onlyEnabled && channelEnabled.value[ch.name || ''] === false) return false
    // Check channel type
    return selectedTypes.includes(ch.channel_type)
  }

  const count = store.autoGenerateWidgets({
    widgetSize: autoGenForm.value.widgetSize,
    columns: autoGenForm.value.columns,
    channelFilter
  })

  showAutoGenModal.value = false
  showFeedback('success', `Created ${count} widgets! Go to Overview page to see them.`)
}

// Toggle channel type selection in auto-gen form
function toggleAutoGenType(typeId: string) {
  const idx = autoGenForm.value.channelTypes.indexOf(typeId)
  if (idx >= 0) {
    autoGenForm.value.channelTypes.splice(idx, 1)
  } else {
    autoGenForm.value.channelTypes.push(typeId)
  }
}

// Select/deselect all channel types in auto-gen form
function setAllAutoGenTypes(select: boolean) {
  if (select) {
    autoGenForm.value.channelTypes = availableChannelTypes.map(t => t.id)
  } else {
    autoGenForm.value.channelTypes = []
  }
}

// Discovery state
const isScanning = computed(() => mqtt.isScanning.value)
const discoveryChannels = computed(() => mqtt.discoveryChannels.value)
const discoveryResult = computed(() => mqtt.discoveryResult.value)
const crioDiscoveryChannels = computed(() => mqtt.crioDiscoveryChannels.value)
const showDiscoveryPanel = ref(false)
const selectedDiscoveryChannels = ref<string[]>([])
const devicePrefix = ref('')  // Prefix to prepend to physical channels (e.g., "RIO0" for cRIO)

// Tree view expansion state
const expandedChassis = ref<Set<string>>(new Set())
const expandedModules = ref<Set<string>>(new Set())
const expandedCrioNodes = ref<Set<string>>(new Set())
const expandedOpto22Nodes = ref<Set<string>>(new Set())

// Toggle chassis expansion
function toggleChassis(chassisName: string) {
  if (expandedChassis.value.has(chassisName)) {
    expandedChassis.value.delete(chassisName)
  } else {
    expandedChassis.value.add(chassisName)
  }
  // Force reactivity
  expandedChassis.value = new Set(expandedChassis.value)
}

// Toggle module expansion
function toggleModule(moduleName: string) {
  if (expandedModules.value.has(moduleName)) {
    expandedModules.value.delete(moduleName)
  } else {
    expandedModules.value.add(moduleName)
  }
  // Force reactivity
  expandedModules.value = new Set(expandedModules.value)
}

// Toggle cRIO node expansion
function toggleCrioNode(nodeId: string) {
  if (expandedCrioNodes.value.has(nodeId)) {
    expandedCrioNodes.value.delete(nodeId)
  } else {
    expandedCrioNodes.value.add(nodeId)
  }
  // Force reactivity
  expandedCrioNodes.value = new Set(expandedCrioNodes.value)
}

// Toggle Opto22 node expansion
function toggleOpto22Node(nodeId: string) {
  if (expandedOpto22Nodes.value.has(nodeId)) {
    expandedOpto22Nodes.value.delete(nodeId)
  } else {
    expandedOpto22Nodes.value.add(nodeId)
  }
  // Force reactivity
  expandedOpto22Nodes.value = new Set(expandedOpto22Nodes.value)
}

// Expand all chassis, modules, cRIO nodes, and Opto22 nodes
function expandAllDiscovery() {
  if (discoveryResult.value?.chassis) {
    discoveryResult.value.chassis.forEach((chassis: any) => {
      expandedChassis.value.add(chassis.name)
      chassis.modules?.forEach((mod: any) => {
        expandedModules.value.add(mod.name)
      })
    })
    expandedChassis.value = new Set(expandedChassis.value)
    expandedModules.value = new Set(expandedModules.value)
  }
  // Also expand cRIO nodes
  if (discoveryResult.value?.crio_nodes) {
    discoveryResult.value.crio_nodes.forEach((node: any) => {
      expandedCrioNodes.value.add(node.node_id)
      node.modules?.forEach((mod: any) => {
        expandedModules.value.add(mod.name)
      })
    })
    expandedCrioNodes.value = new Set(expandedCrioNodes.value)
    expandedModules.value = new Set(expandedModules.value)
  }
  // Also expand Opto22 nodes
  if (discoveryResult.value?.opto22_nodes) {
    discoveryResult.value.opto22_nodes.forEach((node: any) => {
      expandedOpto22Nodes.value.add(node.node_id)
      node.modules?.forEach((mod: any) => {
        expandedModules.value.add(mod.name)
      })
    })
    expandedOpto22Nodes.value = new Set(expandedOpto22Nodes.value)
    expandedModules.value = new Set(expandedModules.value)
  }
}

// Collapse all
function collapseAllDiscovery() {
  expandedChassis.value = new Set()
  expandedModules.value = new Set()
  expandedCrioNodes.value = new Set()
  expandedOpto22Nodes.value = new Set()
}

// Select all channels in a module
function selectModuleChannels(module: any, select: boolean) {
  module.channels?.forEach((ch: any) => {
    if (usedPhysicalChannels.value[ch.name]) return
    const idx = selectedDiscoveryChannels.value.indexOf(ch.name)
    if (select && idx === -1) {
      selectedDiscoveryChannels.value.push(ch.name)
    } else if (!select && idx >= 0) {
      selectedDiscoveryChannels.value.splice(idx, 1)
    }
  })
}

// Check if all channels in a module are selected
function isModuleFullySelected(module: any): boolean {
  if (!module.channels?.length) return false
  return module.channels.every((ch: any) => selectedDiscoveryChannels.value.includes(ch.name))
}

// Check if some channels in a module are selected
function isModulePartiallySelected(module: any): boolean {
  if (!module.channels?.length) return false
  const selected = module.channels.filter((ch: any) => selectedDiscoveryChannels.value.includes(ch.name))
  return selected.length > 0 && selected.length < module.channels.length
}

// Feedback messages
const feedbackMessage = ref<{ type: 'success' | 'error' | 'info' | 'warning', text: string } | null>(null)
// Active = currently showing color+text. When it flips false the banner fades
// its color/text back to the page background (CSS transition) but stays in the
// DOM, so the always-present banner row never collapses or shifts layout.
const feedbackActive = ref(false)
let feedbackTimer: ReturnType<typeof setTimeout> | null = null

function showFeedback(type: 'success' | 'error' | 'info' | 'warning', text: string, duration = 3000) {
  if (feedbackTimer) { clearTimeout(feedbackTimer); feedbackTimer = null }
  feedbackMessage.value = { type, text }
  feedbackActive.value = true
  feedbackTimer = setTimeout(() => {
    // Begin fade-out. Keep the text in feedbackMessage so it fades via the CSS
    // color transition (rather than vanishing instantly); the next event
    // overwrites it.
    feedbackActive.value = false
    feedbackTimer = null
  }, duration)
}

// Device discovery - respects current project mode setting
function scanDevices() {
  if (!mqtt.connected.value) {
    showFeedback('error', 'Not connected to MQTT broker')
    return
  }

  // Close any conflicting panels before opening discovery
  if (showConfigPanel.value) closeConfigPanel()
  if (showAddChannelModal.value) showAddChannelModal.value = false

  // Clear all local discovery state before starting new scan
  // This ensures subsequent scans show fresh results without stale selections
  selectedDiscoveryChannels.value = []
  expandedChassis.value = new Set()
  expandedModules.value = new Set()
  expandedCrioNodes.value = new Set()

  // Scan based on project mode
  const mode = systemSettingsForm.value.project_mode || store.status?.project_mode || 'cdaq'
  const modeLabel = mode === 'cdaq' ? 'cDAQ' : mode === 'crio' ? 'cRIO' : mode === 'cfp' ? 'CFP' : 'Opto22'
  showFeedback('info', `Discovering ${modeLabel} devices...`)
  userClosedDiscovery.value = false
  mqtt.scanDevices(mode)
  showDiscoveryPanel.value = true
}

// Track whether the user explicitly closed the discovery panel
// so that a late-arriving backend result doesn't reopen it
const userClosedDiscovery = ref(false)

// Close discovery panel and cancel any pending scan
function closeDiscoveryPanel() {
  showDiscoveryPanel.value = false
  userClosedDiscovery.value = true
  mqtt.cancelScan()
}

// MQTT callback unsub functions (registered in onMounted, cleaned up in onBeforeUnmount)
let unsubDiscovery: (() => void) | null = null
let unsubCrioResponse: (() => void) | null = null
let unsubConfigUpdate: (() => void) | null = null
let unsubSystemUpdate: (() => void) | null = null

// Push current project config to a cRIO node
function pushConfigToCrio(node: any) {
  if (!mqtt.connected.value) {
    showFeedback('error', 'Not connected to MQTT broker')
    return
  }

  if (node.status !== 'online') {
    showFeedback('error', `cRIO ${node.node_id} is offline`)
    return
  }

  mqtt.pushCrioConfig(node.node_id, buildRemoteConfigPayload())
  trackPendingPushes([node.node_id])
}

// Push current project config to an Opto22 node
function pushConfigToOpto22(node: any) {
  if (!mqtt.connected.value) {
    showFeedback('error', 'Not connected to MQTT broker')
    return
  }

  if (node.status !== 'online') {
    showFeedback('error', `Opto22 ${node.node_id} is offline`)
    return
  }

  // Push config to Opto22 (uses same mechanism as cRIO)
  mqtt.pushCrioConfig(node.node_id, buildRemoteConfigPayload())
  trackPendingPushes([node.node_id])
}

// Auto-push config to all connected remote nodes (cRIO and Opto22)
// Called after successful save if there are remote channels in the project.
// No-op in cDAQ mode — there are no remote nodes to push to.
function autoPushToRemoteNodes(): number {
  if (!mqtt.connected.value) return 0
  if (isCdaqMode.value) return 0  // cDAQ: PC is the controller, nothing to push

  // Find all unique node IDs from channels with source_type === 'crio' or 'opto22'
  const crioNodeIds = new Set<string>()
  const opto22NodeIds = new Set<string>()
  for (const [_name, config] of Object.entries(store.channels)) {
    if (config.source_type === 'crio' && config.node_id) {
      crioNodeIds.add(config.node_id)
    } else if (config.source_type === 'opto22' && config.node_id) {
      opto22NodeIds.add(config.node_id)
    }
  }

  const totalNodes = crioNodeIds.size + opto22NodeIds.size
  if (totalNodes === 0) return 0  // No remote channels

  const configPayload = buildRemoteConfigPayload()
  const pushedNodeIds: string[] = []

  // Push to each cRIO node
  for (const nodeId of crioNodeIds) {
    const crioNode = discoveryResult.value?.crio_nodes?.find((n: any) => n.node_id === nodeId)
    if (crioNode && crioNode.status !== 'online') {
      console.log(`Skipping push to ${nodeId} - node is offline`)
      continue
    }
    mqtt.pushCrioConfig(nodeId, configPayload)
    console.log(`Auto-pushed config to cRIO: ${nodeId}`)
    pushedNodeIds.push(nodeId)
  }

  // Push to each Opto22 node
  for (const nodeId of opto22NodeIds) {
    const opto22Node = discoveryResult.value?.opto22_nodes?.find((n: any) => n.node_id === nodeId)
    if (opto22Node && opto22Node.status !== 'online') {
      console.log(`Skipping push to ${nodeId} - node is offline`)
      continue
    }
    mqtt.pushCrioConfig(nodeId, configPayload)  // Same push mechanism
    console.log(`Auto-pushed config to Opto22: ${nodeId}`)
    pushedNodeIds.push(nodeId)
  }

  // Success is reported only when the node confirms (onCrioResponse) —
  // previously this said "Config pushed" before anything had arrived.
  trackPendingPushes(pushedNodeIds)
  return pushedNodeIds.length
}

// --- Pending remote pushes: report the node's ACK, not the send ---------
// Backend retries 3 x 15 s, then publishes a failure on crio/response. This
// fallback covers the backend never answering at all (down, not subscribed).
const PUSH_CONFIRM_TIMEOUT_MS = 50_000
const pendingPushTimers = new Map<string, ReturnType<typeof setTimeout>>()

function trackPendingPushes(nodeIds: string[]) {
  if (nodeIds.length === 0) return
  for (const nodeId of nodeIds) {
    const prev = pendingPushTimers.get(nodeId)
    if (prev) clearTimeout(prev)
    pendingPushTimers.set(nodeId, setTimeout(() => {
      pendingPushTimers.delete(nodeId)
      showFeedback('error', `No confirmation from ${nodeId} — config may NOT be applied. Check the node and Push again.`, 10000)
    }, PUSH_CONFIRM_TIMEOUT_MS))
  }
  showFeedback('info', `Pushing config to ${nodeIds.join(', ')} — waiting for confirmation…`, PUSH_CONFIRM_TIMEOUT_MS)
}

function resolvePendingPush(nodeId: string | undefined): boolean {
  if (!nodeId) return false
  const timer = pendingPushTimers.get(nodeId)
  if (!timer) return false
  clearTimeout(timer)
  pendingPushTimers.delete(nodeId)
  return true
}

function clearPendingPushes() {
  for (const timer of pendingPushTimers.values()) clearTimeout(timer)
  pendingPushTimers.clear()
}

// Generate smart channel name from physical channel
function generateSmartChannelName(physicalChannel: string, channelType: string, index: number): string {
  // Extract module number and channel index from physical channel
  // e.g., "cDAQ1Mod1/ai0" -> "TC_01" for thermocouple
  const match = physicalChannel.match(/Mod(\d+)\/([a-z]+)(\d+)/i)
  if (!match) return physicalChannel.replace(/[^a-zA-Z0-9_]/g, '_')

  const moduleNum = match[1]!
  const chanType = match[2]!.toLowerCase()
  const chanNum = parseInt(match[3]!)

  // Generate prefix based on measurement type
  const prefixes: Record<string, string> = {
    thermocouple: 'TC',
    rtd: 'RTD',
    voltage: 'AI',
    current: 'mA',
    current_input: 'mA',
    strain: 'STR',
    iepe: 'IEPE',
    counter: 'CTR',
    digital_input: 'DI',
    digital_output: 'DO',
    voltage_output: 'VO',
    current_output: 'CO',
    analog_output: 'AO',  // Legacy
  }

  const prefix = prefixes[channelType] || chanType.toUpperCase()
  return `${prefix}_${String(chanNum + 1).padStart(2, '0')}`
}

// Get default limits based on channel type
function getDefaultLimits(channelType: string): { low?: number, high?: number, lowWarn?: number, highWarn?: number } {
  const limits: Record<string, { low?: number, high?: number, lowWarn?: number, highWarn?: number }> = {
    thermocouple: { low: 0, high: 500, lowWarn: 32, highWarn: 450 },
    rtd: { low: -50, high: 300, lowWarn: 0, highWarn: 250 },
    voltage: { low: -10, high: 10 },
    current: { low: 0, high: 20, lowWarn: 4, highWarn: 20 },
    strain: { low: -5000, high: 5000 },
    iepe: { low: -50, high: 50 },
    // Counters have no meaningful high bound — a monotonic count's only ceiling is
    // the 32-bit rollover, which is alarm noise. Leave high unset so it isn't persisted.
    counter: { low: 0 },
    digital_input: { low: 0, high: 1 },
    digital_output: { low: 0, high: 1 },
    voltage_output: { low: -10, high: 10 },
    current_output: { low: 0, high: 20 },
    analog_output: { low: -10, high: 10 },  // Legacy
  }
  return limits[channelType] || { low: 0, high: 100 }
}

// Get default group name based on module/type
function getDefaultGroupName(channelType: string, moduleName: string): string {
  const groupNames: Record<string, string> = {
    thermocouple: 'Temperature',
    rtd: 'Temperature',
    voltage: 'Analog Inputs',
    current: 'Current Inputs',
    strain: 'Strain Gauges',
    iepe: 'Vibration',
    counter: 'Counters',
    digital_input: 'Digital Inputs',
    digital_output: 'Digital Outputs',
    voltage_output: 'Voltage Outputs',
    current_output: 'Current Outputs',
    analog_output: 'Analog Outputs',  // Legacy
  }
  return groupNames[channelType] || moduleName || 'Ungrouped'
}

// Get the next available tag number (finds gaps or uses max+1)
function getNextTagNumber(): number {
  const existingTags = Object.keys(store.channels)
    .filter(name => /^tag_\d+$/.test(name))
    .map(name => parseInt(name.replace('tag_', ''), 10))
    .sort((a, b) => a - b)

  // Find first gap or use max+1
  let next = 0
  for (const num of existingTags) {
    if (num > next) break
    next = num + 1
  }
  return next
}

// Add discovered channels to config with simple tag_N naming
function addSelectedChannels() {
  // Collect all selected channels from hierarchical data, skipping already-used physical channels
  const used = usedPhysicalChannels.value
  const selectedChannels: any[] = []

  if (discoveryResult.value?.chassis) {
    for (const chassis of discoveryResult.value.chassis) {
      for (const module of chassis.modules || []) {
        for (const channel of module.channels || []) {
          if (used[channel.name]) continue
          if (selectedDiscoveryChannels.value.includes(channel.name)) {
            selectedChannels.push({
              ...channel,
              module_name: module.product_type,
              module_device: module.name,
              chassis_name: chassis.name
            })
          }
        }
      }
    }
  }

  // Also check standalone devices
  if (discoveryResult.value?.standalone_devices) {
    for (const device of discoveryResult.value.standalone_devices) {
      for (const channel of device.channels || []) {
        if (used[channel.name]) continue
        if (selectedDiscoveryChannels.value.includes(channel.name)) {
          selectedChannels.push({
            ...channel,
            module_name: device.product_type,
            module_device: device.name,
            chassis_name: ''
          })
        }
      }
    }
  }

  // Include cRIO node channels
  if (discoveryResult.value?.crio_nodes) {
    for (const node of discoveryResult.value.crio_nodes) {
      for (const module of node.modules || []) {
        for (const channel of module.channels || []) {
          if (used[channel.name]) continue
          if (selectedDiscoveryChannels.value.includes(channel.name)) {
            selectedChannels.push({
              ...channel,
              module_name: module.product_type,
              module_device: module.name,
              chassis_name: node.node_id,
              node_id: node.node_id,  // Track source cRIO node
              is_crio: true,
              is_opto22: false
            })
          }
        }
      }
    }
  }

  // Include Opto22 node channels
  if (discoveryResult.value?.opto22_nodes) {
    for (const node of discoveryResult.value.opto22_nodes) {
      for (const module of node.modules || []) {
        for (const channel of module.channels || []) {
          if (used[channel.name]) continue
          if (selectedDiscoveryChannels.value.includes(channel.name)) {
            selectedChannels.push({
              ...channel,
              module_name: module.product_type,
              module_device: module.name,
              chassis_name: node.node_id,
              node_id: node.node_id,  // Track source Opto22 node
              is_crio: false,
              is_opto22: true
            })
          }
        }
      }
    }
  }

  if (selectedChannels.length === 0) {
    showFeedback('error', 'No channels selected')
    return
  }

  // Get starting tag number
  // Allocate tag_N names that skip every existing tag. getNextTagNumber()
  // returns the FIRST gap; counting up from it blindly walked into existing
  // tags (e.g. free tag_8-9, taken tag_10-17), and the backend rejected those
  // with "Already exists" — only part of the selection got created.
  const takenTags = new Set(Object.keys(store.channels))
  let tagNum = getNextTagNumber()
  const nextFreeTagName = (): string => {
    while (takenTags.has(`tag_${tagNum}`)) tagNum++
    const name = `tag_${tagNum}`
    takenTags.add(name)
    tagNum++
    return name
  }

  // Build channel configs for bulk create
  const channelsToCreate: any[] = []

  // DAQmx enumerates every line of a bidirectional DIO module twice (once in
  // di_lines, once in do_lines) under the SAME physical name. Import each such
  // line once — the user picks its direction afterwards.
  const seenBidirectional = new Set<string>()

  selectedChannels.forEach((ch) => {
    const bidirectional = isBidirectionalModule(ch.module_name || '')
    if (bidirectional) {
      const key = `${ch.node_id || ''}|${ch.name}`
      if (seenBidirectional.has(key)) return
      seenBidirectional.add(key)
    }

    const tagName = nextFreeTagName()

    // STRICT module-based type lookup (authoritative source)
    // Use NI_MODULE_TYPES mapping to determine channel type from module product type
    // This is more reliable than trusting backend-reported channel_type
    let hwType: string  // Hardware type: analog_input, analog_output, digital_input, digital_output
    let category: string  // Measurement category: thermocouple, voltage, current_output, etc.
    const moduleTypeInfo = getModuleChannelType(ch.module_name || '', ch.name, ch.category || ch.channel_type)

    if (moduleTypeInfo) {
      // Module recognized - use strict type mapping
      hwType = moduleTypeInfo.channel_type  // 'analog_input', 'analog_output', 'digital_input', 'digital_output'
      category = moduleTypeInfo.category  // 'thermocouple', 'voltage', 'current_output', 'digital', etc.
    } else {
      // Module not in mapping - fall back to backend-reported values
      // This handles unknown modules or non-NI hardware
      console.warn(`Unknown module type: ${ch.module_name} - using backend-reported type`)
      hwType = ch.channel_type || 'analog_input'
      category = ch.category || 'voltage'
    }

    // For display purposes (limits, groups, units), use category for analog, hw_type for digital
    const displayType = category === 'digital' ? hwType : category
    const limits = getDefaultLimits(displayType)
    const group = getDefaultGroupName(displayType, ch.module_name)
    const units = getDefaultUnit(displayType as ChannelType)

    channelsToCreate.push({
      name: tagName,  // TAG is the only identifier (tag_0, tag_1, etc.)
      physical_channel: ch.name,  // Physical channel like "cDAQ1Mod1/ai0"
      channel_type: hwType,  // Hardware type for backend (analog_output, digital_input, etc.)
      category: category,  // Measurement category (current_output, thermocouple, voltage, digital)
      description: `${ch.module_name} - ${ch.description || ch.name}`,
      module: ch.module_device,
      group: group,
      units: units,
      low_limit: limits.low,
      high_limit: limits.high,
      low_warning: limits.lowWarn,
      high_warning: limits.highWarn,
      log: true,
      log_interval_ms: 1000,
      enabled: true,
      // Thermocouple defaults - Type K is most common
      thermocouple_type: category === 'thermocouple' ? 'K' : null,
      cjc_source: category === 'thermocouple' ? 'internal' : null,
      // Bidirectional DIO line: direction is user-selectable after import
      bidirectional,
      // Source tracking (for multi-node systems)
      // For cRIO/Opto22: use node_id (e.g., "crio-001", "opto22-001")
      // For cDAQ: use chassis_name (e.g., "cDAQ-9189") for identification
      node_id: ch.is_crio || ch.is_opto22 ? ch.node_id : (ch.chassis_name || 'local'),
      source_type: ch.is_crio ? 'crio' : (ch.is_opto22 ? 'opto22' : 'cdaq'),
      // Chassis info for display
      chassis_name: ch.chassis_name || ''
    })

    channelEnabled.value[tagName] = true
  })

  // Show populating indicator
  isPopulating.value = true
  const channelCount = channelsToCreate.length

  // Use bulk create for efficiency (sends all at once)
  mqtt.bulkCreateChannels(channelsToCreate)

  showFeedback('info', `Populating ${channelCount} channels...`)
  selectedDiscoveryChannels.value = []
  closeDiscoveryPanel()

  // Listen for the bulk create response. Report BOTH what was created and what
  // the backend rejected (name clash, physical line already used by another
  // tag, ...) — rejections used to be silent, so a partial import looked like
  // a full one and the rejected lines' OLD channels were mistaken for new ones.
  const unsubscribe = mqtt.onConfigUpdate((result: any) => {
    if (!result || (!Array.isArray(result.created) && !Array.isArray(result.failed))) return
    isPopulating.value = false
    unsubscribe()
    const created: string[] = result.created || []
    const failed: Array<{ name: string, error: string }> = result.failed || []
    if (created.length) markDirty()
    if (failed.length) {
      console.warn('[Discovery import] rejected by backend:', failed)
      const sample = failed.slice(0, 3).map(f => `${f.name}: ${f.error}`).join('; ')
      showFeedback('error', `${created.length} channel(s) created, ${failed.length} rejected — ${sample}${failed.length > 3 ? '; …' : ''}`)
    } else {
      showFeedback('success', `${created.length} channel(s) populated and ready`)
    }
  })

  // Safety timeout in case response never arrives
  setTimeout(() => {
    if (isPopulating.value) {
      isPopulating.value = false
      showFeedback('warning', 'Populate timed out — check channel list')
      unsubscribe()
    }
  }, 15000)
}

// Map physical channels to existing tag names (for discovery panel "in use" indicators)
const usedPhysicalChannels = computed(() => {
  const map: Record<string, string> = {}
  for (const [tagName, config] of Object.entries(store.channels)) {
    if (config.physical_channel) {
      map[config.physical_channel] = tagName
    }
  }
  // Include channels claimed by other stations (cross-instance awareness)
  const myNode = mqtt.activeNodeId.value || 'node-001'
  const registry = mqtt.stationRegistry?.value || {}
  for (const [stationId, station] of Object.entries(registry)) {
    if (stationId === myNode) continue
    for (const ch of station.channels || []) {
      if (!map[ch]) {
        map[ch] = `[${station.nodeName || stationId}]`
      }
    }
  }
  return map
})

function toggleDiscoveryChannel(physicalChannel: string) {
  if (usedPhysicalChannels.value[physicalChannel]) return
  const idx = selectedDiscoveryChannels.value.indexOf(physicalChannel)
  if (idx >= 0) {
    selectedDiscoveryChannels.value.splice(idx, 1)
  } else {
    selectedDiscoveryChannels.value.push(physicalChannel)
  }
}

function selectAllDiscoveryChannels() {
  // Select all channels from hierarchical data
  const allChannels: string[] = []

  if (discoveryResult.value?.chassis) {
    for (const chassis of discoveryResult.value.chassis) {
      for (const module of chassis.modules || []) {
        for (const channel of module.channels || []) {
          allChannels.push(channel.name)
        }
      }
    }
  }

  if (discoveryResult.value?.standalone_devices) {
    for (const device of discoveryResult.value.standalone_devices) {
      for (const channel of device.channels || []) {
        allChannels.push(channel.name)
      }
    }
  }

  // Include cRIO node channels
  if (discoveryResult.value?.crio_nodes) {
    for (const node of discoveryResult.value.crio_nodes) {
      for (const module of node.modules || []) {
        for (const channel of module.channels || []) {
          allChannels.push(channel.name)
        }
      }
    }
  }

  // Include Opto22 node channels
  if (discoveryResult.value?.opto22_nodes) {
    for (const node of discoveryResult.value.opto22_nodes) {
      for (const module of node.modules || []) {
        for (const channel of module.channels || []) {
          allChannels.push(channel.name)
        }
      }
    }
  }

  selectedDiscoveryChannels.value = allChannels.filter(ch => !usedPhysicalChannels.value[ch])
}

function deselectAllDiscoveryChannels() {
  selectedDiscoveryChannels.value = []
}

// Get total channel count from hierarchical data
function getTotalDiscoveryChannels(): number {
  let count = 0
  if (discoveryResult.value?.chassis) {
    for (const chassis of discoveryResult.value.chassis) {
      for (const module of chassis.modules || []) {
        count += module.channels?.length || 0
      }
    }
  }
  if (discoveryResult.value?.standalone_devices) {
    for (const device of discoveryResult.value.standalone_devices) {
      count += device.channels?.length || 0
    }
  }
  // Include cRIO node channels
  if (discoveryResult.value?.crio_nodes) {
    for (const node of discoveryResult.value.crio_nodes) {
      for (const module of node.modules || []) {
        count += module.channels?.length || 0
      }
    }
  }
  // Include Opto22 node channels
  if (discoveryResult.value?.opto22_nodes) {
    for (const node of discoveryResult.value.opto22_nodes) {
      for (const module of node.modules || []) {
        count += module.channels?.length || 0
      }
    }
  }
  return count
}

// Count channels that are available (not yet used by existing tags)
function getAvailableDiscoveryChannels(): number {
  const used = usedPhysicalChannels.value
  let count = 0
  const countIfAvailable = (channels: any[]) => {
    for (const ch of channels) {
      if (!used[ch.name]) count++
    }
  }
  if (discoveryResult.value?.chassis) {
    for (const chassis of discoveryResult.value.chassis) {
      for (const module of chassis.modules || []) {
        countIfAvailable(module.channels || [])
      }
    }
  }
  if (discoveryResult.value?.standalone_devices) {
    for (const device of discoveryResult.value.standalone_devices) {
      countIfAvailable(device.channels || [])
    }
  }
  if (discoveryResult.value?.crio_nodes) {
    for (const node of discoveryResult.value.crio_nodes) {
      for (const module of node.modules || []) {
        countIfAvailable(module.channels || [])
      }
    }
  }
  if (discoveryResult.value?.opto22_nodes) {
    for (const node of discoveryResult.value.opto22_nodes) {
      for (const module of node.modules || []) {
        countIfAvailable(module.channels || [])
      }
    }
  }
  return count
}

// Quick populate ALL discovered channels with tag_N naming (one-click setup)
function quickPopulateAllChannels() {
  const availableChannels = getAvailableDiscoveryChannels()
  if (availableChannels === 0) {
    showFeedback('warning', 'All discovered channels are already in use')
    return
  }

  // Expand all, select all, and add them
  expandAllDiscovery()
  selectAllDiscoveryChannels()
  addSelectedChannels()
}

// Apply configuration changes and reinitialize DAQ tasks (without starting acquisition)
// This does NOT save to a project file - it just tells the backend to use the current channel config
function applyConfigChanges() {
  if (!mqtt.connected.value) {
    showFeedback('error', 'Not connected to MQTT broker')
    return
  }
  if (store.isAcquiring) {
    showFeedback('error', 'Cannot apply config changes while acquisition is running')
    return
  }

  // Send config/apply to backend - reinitialize hardware tasks with current channel config
  // This makes the backend start publishing with the current channel names/settings
  mqtt.sendNodeCommand('config/apply', {
    restart_acquisition: false  // Just reinitialize, don't start acquisition
  })

  // Push to remote nodes only in cRIO/Opto22 mode (no-op guard inside too)
  if (!isCdaqMode.value && autoPushToRemoteNodes() === 0) {
    showFeedback('warning', 'No online remote nodes to push to — config not sent to hardware', 6000)
  }

  // Save current widget layout to localStorage so it persists across page reloads
  store.saveLayoutToStorage()

  // Remote modes: autoPushToRemoteNodes shows "waiting for confirmation".
  if (isCdaqMode.value) {
    showFeedback('info', 'Applying configuration to local hardware...')
  }
  configDirty.value = false
}

// Channel type tabs - each type needs unique columns, so keep them separate
// Using shorter labels to reduce horizontal space
interface ChannelTypeTab {
  id: string
  label: string
  icon: string
  fullName: string
  adminOnly?: boolean
  hidden?: boolean
  cfpOnly?: boolean
}

const channelTypeTabs: ChannelTypeTab[] = [
  { id: 'all', label: 'ALL', icon: '⊞', fullName: 'All Channels' },
  // '︎' (text variation selector) forces monochrome presentation on the
  // emoji glyphs so they respect the per-type CSS `color`; the arrow/# icons are
  // already text symbols and take color directly.
  { id: 'thermocouple', label: 'TC', icon: '🌡︎', fullName: 'Thermocouple Analog Input' },
  { id: 'rtd', label: 'RTD', icon: '🌡︎', fullName: 'RTD Temperature Input' },
  { id: 'voltage_input', label: 'V-IN', icon: '⚡', fullName: 'Voltage Input' },
  { id: 'current_input', label: 'mA-IN', icon: '〰︎', fullName: 'Current Input (4-20mA)' },
  { id: 'voltage_output', label: 'V-OUT', icon: '↗', fullName: 'Voltage Output' },
  { id: 'current_output', label: 'mA-OUT', icon: '↗', fullName: 'Current Output (4-20mA)' },
  { id: 'digital_input', label: 'DI', icon: '▢', fullName: 'Digital Input' },
  { id: 'digital_output', label: 'DO', icon: '▣', fullName: 'Digital Output' },
  { id: 'counter', label: 'CTR', icon: '#', fullName: 'Counter/Timer Input' },
  { id: 'pulse_output', label: 'PLS', icon: '⏱', fullName: 'Pulse/Counter Output' },
  { id: 'strain', label: 'STR', icon: '⚖', fullName: 'Strain Gauge / Bridge Input' },
  { id: 'iepe', label: 'IEPE', icon: '〰', fullName: 'IEPE Accelerometer Input' },
  { id: 'modbus', label: 'MODBUS', icon: '🔌︎', fullName: 'Modbus TCP/RTU Device' },
  { id: 'rest_api', label: 'REST', icon: '🌐', fullName: 'REST API Device' },
  { id: 'opc_ua', label: 'OPC-UA', icon: '🔗', fullName: 'OPC-UA Server' },
  { id: 'ethernet_ip', label: 'AB PLC', icon: '🏭', fullName: 'Allen Bradley EtherNet/IP', hidden: true },
  { id: 'cfp', label: 'CFP', icon: '📦', fullName: 'Compact FieldPoint', cfpOnly: true },
  { id: 'gc', label: 'GC', icon: '\u2697', fullName: 'GC Analyzer' },
]

// Filter tabs - hide admin-only tabs from non-admins, show CFP tab only in CFP mode
const visibleTypeTabs = computed(() => {
  const mode = store.status?.project_mode || 'cdaq'
  return channelTypeTabs.filter(tab => {
    if (tab.hidden) return false
    if (tab.adminOnly && !isAdmin.value) return false
    if (tab.cfpOnly && mode !== 'cfp') return false
    return true
  })
})

// Get full name for current signal type
const activeTypeFullName = computed(() => {
  const tab = channelTypeTabs.find(t => t.id === activeTypeTab.value)
  return tab?.fullName || 'All Channels'
})

const activeTypeTab = ref('all')
const searchQuery = ref('')
// Grid sort order. 'chassis' keeps the hardware-grouped default (by module # then
// signal type/index — see moduleSort); the others sort alphabetically
// (natural/numeric so tag_2 precedes tag_10). sortDir flips A–Z / Z–A.
const sortMode = ref<'chassis' | 'tag' | 'channel' | 'description'>('chassis')
const sortDir = ref<'asc' | 'desc'>('asc')
const selectedChannel = ref<string | null>(null)
const showConfigPanel = ref(false)

// Sort channels by module first, then by channel index
// This ensures channels are grouped by physical hardware module
function moduleSort(a: [string, any], b: [string, any]): number {
  const aPhys = a[1].physical_channel || ''
  const bPhys = b[1].physical_channel || ''

  // Extract module number (e.g., "Mod1/ai0" -> 1, "cDAQ1Mod2/ai3" -> 2)
  const aModMatch = aPhys.match(/Mod(\d+)/i)
  const bModMatch = bPhys.match(/Mod(\d+)/i)
  const aMod = aModMatch ? parseInt(aModMatch[1], 10) : 999
  const bMod = bModMatch ? parseInt(bModMatch[1], 10) : 999

  // Sort by module first
  if (aMod !== bMod) return aMod - bMod

  // Then by channel index (ai0, ai1, ... ai10, etc.)
  const aChMatch = aPhys.match(/[/]([a-z]+)(\d+)$/i)
  const bChMatch = bPhys.match(/[/]([a-z]+)(\d+)$/i)
  if (aChMatch && bChMatch) {
    // Same channel type prefix (ai, di, ao, do)
    if (aChMatch[1] === bChMatch[1]) {
      return parseInt(aChMatch[2], 10) - parseInt(bChMatch[2], 10)
    }
    // Different type, sort alphabetically (ai before ao before di before do)
    return aChMatch[1].localeCompare(bChMatch[1])
  }

  // Fallback to natural sort on name
  return a[0].localeCompare(b[0])
}

// Predicate matching a channel to a type tab. Shared by the channel filter and
// the per-tab usage counts so the two can never drift apart. Mirrors the legacy
// type aliases each tab accepts.
function channelMatchesType(ch: any, typeId: string): boolean {
  switch (typeId) {
    case 'cfp':
      // CFP tab shows all channels with source_type 'cfp'
      return ch.source_type === 'cfp'
    case 'modbus':
      // Modbus tab shows both modbus_register and modbus_coil types (excludes CFP channels)
      return (ch.channel_type === 'modbus_register' || ch.channel_type === 'modbus_coil') && ch.source_type !== 'cfp'
    case 'voltage_output':
      // V-OUT: voltage_output channels (or legacy analog_output with voltage range)
      return ch.channel_type === 'voltage_output' ||
        (ch.channel_type === 'analog_output' && (ch.ao_range?.includes('V') || !ch.ao_range?.includes('mA')))
    case 'current_output':
      // mA-OUT: current_output channels (or legacy analog_output with current range)
      return ch.channel_type === 'current_output' ||
        (ch.channel_type === 'analog_output' && ch.ao_range?.includes('mA'))
    case 'voltage_input':
      // V-IN: voltage_input channels (or legacy 'voltage')
      return ch.channel_type === 'voltage_input' || ch.channel_type === 'voltage'
    case 'current_input':
      // mA-IN: current_input channels (or legacy 'current')
      return ch.channel_type === 'current_input' || ch.channel_type === 'current'
    case 'counter':
      // CTR: counter and counter_input are aliases
      return ch.channel_type === 'counter' || ch.channel_type === 'counter_input'
    case 'strain':
      // STR: strain, strain_input, and bridge_input
      return ch.channel_type === 'strain' || ch.channel_type === 'strain_input' || ch.channel_type === 'bridge_input'
    case 'iepe':
      // IEPE: iepe and iepe_input are aliases
      return ch.channel_type === 'iepe' || ch.channel_type === 'iepe_input'
    case 'pulse_output':
      // PLS: pulse_output and frequency_input
      return ch.channel_type === 'pulse_output' || ch.channel_type === 'frequency_input'
    default:
      return ch.channel_type === typeId
  }
}

// Count of configured channels per type tab (keyed by tab id). Drives the
// grayed-vs-colored icon treatment: 0 → muted, ≥1 → in use.
const typeChannelCounts = computed<Record<string, number>>(() => {
  const counts: Record<string, number> = {}
  for (const ch of Object.values(store.channels)) {
    for (const tab of channelTypeTabs) {
      if (tab.id === 'all') continue
      if (channelMatchesType(ch, tab.id)) {
        counts[tab.id] = (counts[tab.id] || 0) + 1
      }
    }
  }
  return counts
})

// Filtered channels based on active tab and search
const filteredChannels = computed(() => {
  let channels = Object.entries(store.channels)

  // Filter by type
  if (activeTypeTab.value !== 'all') {
    channels = channels.filter(([_, ch]) => channelMatchesType(ch, activeTypeTab.value))
  }

  // Filter by search
  if (searchQuery.value) {
    const query = searchQuery.value.toLowerCase()
    channels = channels.filter(([name, ch]) =>
      name.toLowerCase().includes(query) ||
      ch.description?.toLowerCase().includes(query)  // Search name + description only
    )
  }

  // Sort: alphabetical (natural) by tag / channel / description, else the
  // default hardware-module grouping.
  const dir = sortDir.value === 'desc' ? -1 : 1
  const natural = (x?: string, y?: string) =>
    dir * (x || '').localeCompare(y || '', undefined, { numeric: true, sensitivity: 'base' })
  if (sortMode.value === 'tag') {
    return channels.sort(([a], [b]) => natural(a, b))
  }
  if (sortMode.value === 'channel') {
    return channels.sort(([, a], [, b]) => natural(a.physical_channel, b.physical_channel))
  }
  if (sortMode.value === 'description') {
    return channels.sort(([, a], [, b]) => natural(a.description, b.description))
  }
  // Default hardware-module grouping — direction still applies so Z–A reverses it.
  return channels.sort((a, b) => dir * moduleSort(a, b))
})

// Get current value for a channel (shows error strings for problematic channels)
function getCurrentValue(channelName: string): string {
  const value = store.values[channelName]
  if (!value) return '--'

  // Output channels keep their cached "last commanded" value across acquisition
  // stops (safe-state publishes 0 on stop) — show "--" when not acquiring so
  // the row matches inputs and the [Xs] age counter doesn't tick up forever.
  // The persisted setpoint is still visible in the OUTPUT column.
  if (!store.isAcquiring) {
    const ct = store.channels[channelName]?.channel_type
    if (ct === 'voltage_output' || ct === 'current_output' || ct === 'analog_output' || ct === 'digital_output') {
      return '--'
    }
  }

  // Check for specific error conditions (from backend validation)
  if (value.status === 'open_thermocouple' || value.openThermocouple) {
    return value.valueString || 'OPEN'
  }
  if (value.status === 'overflow' || value.overflow) {
    return value.valueString || 'Inf'
  }
  if (value.disconnected || value.quality === 'bad') {
    return value.valueString || 'NaN'
  }

  // Check for NaN/invalid numeric value
  if (typeof value.value !== 'number' || Number.isNaN(value.value)) {
    return value.valueString || 'NaN'
  }

  // Show value + age for debugging update rate
  const age = value.timestamp ? Math.round((Date.now() - value.timestamp) / 1000) : '?'

  // Counters in count mode read whole edges: when pulses/unit is 1 the count is a
  // plain integer, so drop the decimals. Any other pulses/unit means the count is
  // scaled into fractional engineering units, so keep 4 decimals. Frequency/period
  // modes are inherently fractional and always keep decimals.
  const config = store.channels[channelName]
  if (config && (config.channel_type === 'counter' || config.channel_type === 'counter_input')) {
    const mode = config.counter_mode || 'count'
    const pulsesPerUnit = Number(config.pulses_per_unit ?? 1)
    const digits = (mode === 'count' && pulsesPerUnit === 1) ? 0 : 4
    return `${value.value.toFixed(digits)} [${age}s]`
  }

  return `${value.value.toFixed(4)} [${age}s]`
}

// Get raw value (before scaling) for voltage/current inputs
function getRawValue(channelName: string): string {
  const value = store.values[channelName]
  if (!value) return '--'
  // Backend may provide raw_value; otherwise use main value
  const raw = value.raw_value ?? value.value
  return raw.toFixed(5)
}

// Get scaled value (after engineering unit conversion)
function getScaledValue(channelName: string): string {
  const value = store.values[channelName]
  const config = store.channels[channelName]
  if (!value) return '--'

  // Apply scaling based on config
  if (config?.scale_type === 'linear' && config.scale_slope !== undefined) {
    const scaled = value.value * config.scale_slope + (config.scale_offset || 0)
    return `${scaled.toFixed(4)} ${config.unit || ''}`
  } else if (config?.scale_type === 'map' && config.pre_scaled_min !== undefined) {
    const rawRange = (config.pre_scaled_max ?? 10) - (config.pre_scaled_min ?? 0)
    const scaledRange = (config.scaled_max ?? 100) - (config.scaled_min ?? 0)
    const normalized = (value.value - (config.pre_scaled_min ?? 0)) / rawRange
    const scaled = normalized * scaledRange + (config.scaled_min ?? 0)
    return `${scaled.toFixed(4)} ${config.unit || ''}`
  } else if (config?.four_twenty_scaling && config.eng_units_min !== undefined) {
    const normalized = (value.value - 4) / 16
    const scaled = normalized * ((config.eng_units_max ?? 100) - (config.eng_units_min ?? 0)) + (config.eng_units_min ?? 0)
    return `${scaled.toFixed(4)} ${config.unit || ''}`
  }

  // No scaling - show raw with unit
  return `${value.value.toFixed(4)} ${config?.unit || ''}`
}

// Get raw min value from channel config (for scaling display)
function getRawMin(channelName: string): string {
  const config = store.channels[channelName]
  if (!config) return '--'

  // For 4-20mA, raw min is always 4
  if (config.four_twenty_scaling) return '4 mA'

  // For map scaling, use pre_scaled_min
  if (config.scale_type === 'map' && config.pre_scaled_min !== undefined) {
    return `${config.pre_scaled_min}`
  }

  // For voltage/current, use the range
  if (config.channel_type === 'voltage') {
    const range = config.voltage_range ?? '±10V'
    if (typeof range === 'string' && range.includes('±')) return `-${range.replace('±', '').replace('V', '')} V`
    return '0 V'
  }
  if (config.channel_type === 'current') {
    return config.four_twenty_scaling ? '4 mA' : '0 mA'
  }

  return config.pre_scaled_min?.toString() || '0'
}

// Get raw max value from channel config
function getRawMax(channelName: string): string {
  const config = store.channels[channelName]
  if (!config) return '--'

  // For 4-20mA, raw max is always 20
  if (config.four_twenty_scaling) return '20 mA'

  // For map scaling, use pre_scaled_max
  if (config.scale_type === 'map' && config.pre_scaled_max !== undefined) {
    return `${config.pre_scaled_max}`
  }

  // For voltage, use the range
  if (config.channel_type === 'voltage') {
    const range = config.voltage_range ?? '±10V'
    if (typeof range === 'string') return range.replace('±', '').replace('V', '') + ' V'
    return `${range} V`
  }
  if (config.channel_type === 'current') {
    return '20 mA'
  }

  return config.pre_scaled_max?.toString() || '10'
}

// Get scaled min value from channel config (engineering units)
function getScaledMin(channelName: string): string {
  const config = store.channels[channelName]
  if (!config) return '--'

  // For 4-20mA scaling
  if (config.four_twenty_scaling && config.eng_units_min !== undefined) {
    return `${config.eng_units_min}`
  }

  // For map scaling
  if (config.scale_type === 'map' && config.scaled_min !== undefined) {
    return `${config.scaled_min}`
  }

  // For linear scaling (y = mx + b), scaled_min = m * raw_min + b
  if (config.scale_type === 'linear' && config.scale_slope !== undefined) {
    const rawMin = parseFloat(getRawMin(channelName)) || 0
    return `${(rawMin * config.scale_slope + (config.scale_offset || 0)).toFixed(2)}`
  }

  return config.scaled_min?.toString() || config.eng_units_min?.toString() || '0'
}

// Get scaled max value from channel config (engineering units)
function getScaledMax(channelName: string): string {
  const config = store.channels[channelName]
  if (!config) return '--'

  // For 4-20mA scaling
  if (config.four_twenty_scaling && config.eng_units_max !== undefined) {
    return `${config.eng_units_max}`
  }

  // For map scaling
  if (config.scale_type === 'map' && config.scaled_max !== undefined) {
    return `${config.scaled_max}`
  }

  // For linear scaling (y = mx + b), scaled_max = m * raw_max + b
  if (config.scale_type === 'linear' && config.scale_slope !== undefined) {
    const rawMax = parseFloat(getRawMax(channelName)) || 10
    return `${(rawMax * config.scale_slope + (config.scale_offset || 0)).toFixed(2)}`
  }

  return config.scaled_max?.toString() || config.eng_units_max?.toString() || '100'
}

// Get channel status including errors and alarms
// Returns status class for styling the value cell
function getAlarmStatus(channelName: string): 'normal' | 'warning' | 'alarm' | 'stale' | 'disconnected' | 'open-tc' | 'overflow' {
  const value = store.values[channelName]

  // No data - stale/not connected
  if (!value) return 'stale'

  // Check for specific error conditions FIRST (these take precedence over alarms)
  if (value.status === 'open_thermocouple' || value.openThermocouple) {
    return 'open-tc'
  }
  if (value.status === 'overflow' || value.overflow) {
    return 'overflow'
  }
  if (value.disconnected || value.quality === 'bad') {
    return 'disconnected'
  }
  if (typeof value.value !== 'number' || Number.isNaN(value.value)) {
    return 'disconnected'
  }

  // Check alarm/warning only if limit colors enabled
  if (!showLimitColors.value) return 'normal'

  // Check if this channel has alarms enabled (ISA-18.2)
  const config = store.channels[channelName]
  if (config) {
    // If alarm_enabled is explicitly false, don't show alarm colors
    if (config.alarm_enabled === false) return 'normal'

    // Check if any alarm limits are actually configured
    // Without limits, there's nothing to alarm on
    // Use != null to check both undefined AND null
    const hasAlarmLimits = (
      config.hihi_limit != null ||
      config.lolo_limit != null ||
      config.high_limit != null ||
      config.low_limit != null
    )
    if (!hasAlarmLimits) return 'normal'
  } else {
    // No config at all means no alarm limits configured
    return 'normal'
  }

  if (value.alarm) return 'alarm'
  if (value.warning) return 'warning'
  return 'normal'
}

// Per-channel validation: returns error messages for inline indicator
function getChannelErrors(tagName: string, config: ChannelConfig): string[] {
  const errors: string[] = []

  // Missing channel type
  if (!config.channel_type) {
    errors.push('Channel type is missing')
  }

  // Invalid tag name format
  if (tagName && !/^[a-zA-Z][a-zA-Z0-9_-]*$/.test(tagName)) {
    errors.push('Tag name must start with a letter and contain only letters, numbers, underscores, and hyphens')
  }

  // Range inversion (min > max)
  if (config.min_value !== undefined && config.max_value !== undefined) {
    if (Number(config.min_value) > Number(config.max_value)) {
      errors.push(`Min value (${config.min_value}) is greater than max value (${config.max_value})`)
    }
  }

  // EU range inversion
  if (config.eu_min !== undefined && config.eu_max !== undefined) {
    if (Number(config.eu_min) > Number(config.eu_max)) {
      errors.push(`EU min (${config.eu_min}) is greater than EU max (${config.eu_max})`)
    }
  }

  // Missing thermocouple type
  if (config.channel_type === 'thermocouple' && !config.thermocouple_type) {
    errors.push('Thermocouple type is required')
  }

  // Missing RTD type
  if (config.channel_type === 'rtd' && !config.rtd_type) {
    errors.push('RTD type is required')
  }

  // Physical channel conflict (same physical channel used by another tag on the same node)
  if (config.physical_channel) {
    for (const [otherTag, otherConfig] of Object.entries(store.channels)) {
      if (otherTag !== tagName &&
          otherConfig.physical_channel === config.physical_channel &&
          (otherConfig.source_type || 'cdaq') === (config.source_type || 'cdaq') &&
          (otherConfig.node_id || '') === (config.node_id || '')) {
        errors.push(`Physical channel "${config.physical_channel}" also used by "${otherTag}"`)
        break
      }
    }
  }

  return errors
}

// Per-channel validation: returns warning messages for inline indicator
function getChannelWarnings(tagName: string, config: ChannelConfig): string[] {
  const warnings: string[] = []

  // Missing physical channel
  if (!config.physical_channel || config.physical_channel.trim() === '') {
    warnings.push('Physical channel is not assigned')
  }

  // Missing node_id for cRIO source
  if (config.source_type === 'crio' && !config.node_id) {
    warnings.push('cRIO source selected but no node_id specified')
  }

  // Disabled channel
  if (config.enabled === false) {
    warnings.push('Channel is disabled')
  }

  // Alarm ordering issues
  if (config.hi_alarm !== undefined && config.hihi_alarm !== undefined) {
    const hi = Number(config.hi_alarm)
    const hihi = Number(config.hihi_alarm)
    if (!isNaN(hi) && !isNaN(hihi) && hi > hihi) {
      warnings.push(`HI alarm (${hi}) is greater than HIHI alarm (${hihi})`)
    }
  }
  if (config.lo_alarm !== undefined && config.lolo_alarm !== undefined) {
    const lo = Number(config.lo_alarm)
    const lolo = Number(config.lolo_alarm)
    if (!isNaN(lo) && !isNaN(lolo) && lo < lolo) {
      warnings.push(`LO alarm (${lo}) is less than LOLO alarm (${lolo})`)
    }
  }

  return warnings
}

// Get alarm button class for the ALARM column
function getAlarmButtonClass(channelName: string, config: ChannelConfig): string {
  const classes = []

  if (config.alarm_enabled) {
    classes.push('enabled')
    // Show current alarm state
    const status = getAlarmStatus(channelName)
    if (status === 'alarm') classes.push('active-alarm')
    else if (status === 'warning') classes.push('active-warning')
  } else {
    classes.push('disabled')
  }

  return classes.join(' ')
}

// Get tooltip for alarm button
function getAlarmTooltip(channelName: string, config: ChannelConfig): string {
  if (!config.alarm_enabled) {
    return 'Click to configure alarms (currently disabled)'
  }

  const limits = []
  if (config.hihi_limit !== undefined) limits.push(`HiHi: ${config.hihi_limit}`)
  if (config.hi_limit !== undefined) limits.push(`Hi: ${config.hi_limit}`)
  if (config.lo_limit !== undefined) limits.push(`Lo: ${config.lo_limit}`)
  if (config.lolo_limit !== undefined) limits.push(`LoLo: ${config.lolo_limit}`)

  if (limits.length > 0) {
    return `Alarm enabled: ${limits.join(', ')}`
  }
  return 'Alarm enabled (no limits set)'
}

// Open channel config and scroll to alarm section
function openAlarmConfig(channelName: string) {
  openChannelConfig(channelName)
  // Scroll to alarm section after panel opens
  setTimeout(() => {
    const alarmSection = document.querySelector('.config-section h4')
    if (alarmSection) {
      // Find the "Alarm Configuration" heading
      const sections = document.querySelectorAll('.config-section h4')
      sections.forEach(section => {
        if (section.textContent === 'Alarm Configuration') {
          section.scrollIntoView({ behavior: 'smooth', block: 'start' })
        }
      })
    }
  }, 100)
}

// Format channel type for display
function formatChannelType(type: ChannelType): string {
  const typeMap: Record<ChannelType, string> = {
    thermocouple: 'TC',
    rtd: 'RTD',
    voltage: 'VI',          // Voltage input
    current: 'CI',          // Current input (4-20mA, etc.)
    voltage_input: 'VI',    // Voltage input alias
    current_input: 'CI',    // Current input alias
    analog_input: 'AI',     // Generic analog input (when type unknown)
    strain: 'STR',
    strain_input: 'STR',
    bridge_input: 'BRG',
    iepe: 'IEPE',
    iepe_input: 'IEPE',
    resistance: 'RES',
    resistance_input: 'RES',
    counter: 'CTR',
    counter_input: 'CTR',
    counter_output: 'CTO',
    frequency_input: 'FREQ',
    pulse_output: 'PLS',
    digital_input: 'DI',
    digital_output: 'DO',
    voltage_output: 'VO',   // Voltage output
    current_output: 'CO',   // Current output
    analog_output: 'AO',    // Legacy
    modbus_register: 'MB',
    modbus_coil: 'MBC',
    script: 'SCR',
    system: 'SYS',
  }
  // Unmapped (e.g. discovery's raw 'di'/'do'/'dio') — show as an uppercase abbreviation
  return typeMap[type] || String(type).toUpperCase()
}

// Channel configuration editing
const editingConfig = ref<{
  name: string
  newName: string
  config: ChannelConfig
  moduleConfig: any
} | null>(null)

function openChannelConfig(channelName: string) {
  const config = store.channels[channelName]
  if (!config) return

  // Close conflicting modals
  if (showAddChannelModal.value) showAddChannelModal.value = false

  selectedChannel.value = channelName
  showConfigPanel.value = true

  // Initialize module-specific config based on channel type with defaults + existing values
  let moduleConfig: any = {}
  switch (config.channel_type) {
    case 'thermocouple':
      moduleConfig = {
        ...DEFAULT_THERMOCOUPLE_CONFIG,
        // Load existing thermocouple config from backend. These must be read
        // back explicitly — spreading DEFAULT_THERMOCOUPLE_CONFIG alone would
        // make a saved open_detect/auto_zero=false silently revert to true.
        tc_type: config.thermocouple_type ?? '',
        cjc_source: config.cjc_source ?? '',
        cjc_value: config.cjc_value ?? 25.0,
        units: canonicalTempUnit(config.unit),
        open_detect: config.open_detect ?? DEFAULT_THERMOCOUPLE_CONFIG.open_detect,
        auto_zero: config.auto_zero ?? DEFAULT_THERMOCOUPLE_CONFIG.auto_zero,
      }
      break
    case 'rtd':
      moduleConfig = {
        ...DEFAULT_RTD_CONFIG,
        // Load existing RTD config from backend
        rtd_type: config.rtd_type || DEFAULT_RTD_CONFIG.rtd_type,
        wiring: config.rtd_wiring || DEFAULT_RTD_CONFIG.wiring,
        excitation_current: config.rtd_current ? config.rtd_current * 1e6 : DEFAULT_RTD_CONFIG.excitation_current,
        units: canonicalTempUnit(config.unit),
      }
      break
    case 'voltage_input':
    case 'voltage':  // Legacy
      moduleConfig = {
        ...DEFAULT_VOLTAGE_INPUT_CONFIG,
        // Load existing voltage config from backend
        range: config.voltage_range ? `${config.voltage_range}V` : '10V',
        scale_type: config.scale_type || 'none',
        scale_slope: config.scale_slope ?? 1.0,
        scale_offset: config.scale_offset ?? 0.0,
        pre_scaled_min: config.pre_scaled_min,
        pre_scaled_max: config.pre_scaled_max,
        scaled_min: config.scaled_min,
        scaled_max: config.scaled_max,
        scaled_units: config.unit,
      }
      break
    case 'current_input':
    case 'current':  // Legacy
      moduleConfig = {
        ...DEFAULT_CURRENT_INPUT_CONFIG,
        // Load existing 4-20mA config from backend
        range: config.current_range_ma ? `${config.current_range_ma}mA` : '20mA',
        four_twenty_scaling: config.four_twenty_scaling ?? false,
        eng_units_min: config.eng_units_min,
        eng_units_max: config.eng_units_max,
        scaled_units: config.unit,
      }
      break
    case 'strain':
    case 'strain_input':
      moduleConfig = {
        bridge_config: config.strain_config || config.bridge_config || 'full-bridge',
        nominal_resistance: config.strain_resistance ?? config.nominal_resistance ?? 350,
        gage_factor: config.strain_gage_factor ?? config.gage_factor ?? 2.0,
        excitation_voltage: config.strain_excitation_voltage ?? config.excitation_voltage ?? 2.5,
        poisson_ratio: config.poisson_ratio,
        units: config.unit || 'strain',
      }
      break
    case 'iepe':
    case 'iepe_input':
      moduleConfig = {
        coupling: config.iepe_coupling || config.coupling || 'AC',
        excitation_current: config.iepe_current ? config.iepe_current * 1000 : (config.excitation_current ?? 4),
        sensitivity: config.iepe_sensitivity ?? config.sensitivity ?? 100,
        units: config.unit || 'g',
      }
      break
    case 'counter':
    case 'counter_input':
      moduleConfig = {
        mode: config.counter_mode || 'count',
        edge: config.counter_edge || 'rising',
        initial_count: config.initial_count ?? 0,
        count_direction: config.direction || 'up',
        min_freq: config.counter_min_freq ?? 0.1,
        max_freq: config.counter_max_freq ?? 1000,
        pulses_per_unit: config.pulses_per_unit ?? 1.0,
        reset_on_read: config.counter_reset_on_read ?? false,
        // NI 9361 input conditioning
        terminal_config: config.terminal_config || 'rse',
        pullup_enabled: config.pullup_enabled ?? false,
        voltage_threshold: config.voltage_threshold ?? 1.5,
      }
      break
    case 'resistance':
    case 'resistance_input':
      moduleConfig = {
        wiring: config.wiring || config.rtd_wiring || '2-wire',
        excitation_current_ma: config.excitation_current_ma ?? 1.0,
        resistance_range: config.resistance_range ?? 1000,
      }
      break
    case 'voltage_output':
    case 'analog_output':
      moduleConfig = {
        voltage_range_min: config.voltage_range_min ?? config.raw_min ?? -10,
        voltage_range_max: config.voltage_range_max ?? config.raw_max ?? 10,
        scaling_type: config.scaling_type || 'none',
        scale_slope: config.scale_slope ?? 1,
        scale_offset: config.scale_offset ?? 0,
        scaled_min: config.scaled_min ?? config.pre_scaled_min ?? -10,
        scaled_max: config.scaled_max ?? config.pre_scaled_max ?? 10,
      }
      break
    case 'current_output':
      moduleConfig = {
        current_range_ma_min: config.current_range_ma_min ?? 4,
        current_range_ma_max: config.current_range_ma_max ?? 20,
        four_twenty_scaling: config.four_twenty_scaling ?? false,
        // Use eng_units fields — these are what scale_four_twenty() reads
        eng_units_min: config.eng_units_min ?? config.scaled_min ?? 0,
        eng_units_max: config.eng_units_max ?? config.scaled_max ?? 100,
      }
      break
    case 'bridge_input':
      moduleConfig = {
        bridge_config: config.bridge_config || 'full',
        excitation_voltage: config.excitation_voltage ?? 2.5,
        nominal_resistance: config.nominal_resistance ?? 350,
        scaling_type: config.scaling_type || 'none',
        scale_slope: config.scale_slope ?? 1,
        scale_offset: config.scale_offset ?? 0,
      }
      break
    case 'frequency_input':
      moduleConfig = {
        min_frequency: config.min_frequency ?? 1,
        max_frequency: config.max_frequency ?? 100000,
        edge: config.edge || 'rising',
        filter_enable: config.filter_enable ?? false,
      }
      break
    case 'counter_output':
      moduleConfig = {
        initial_count: config.initial_count ?? 0,
        direction: config.direction || 'up',
      }
      break
    case 'pulse_output':
      moduleConfig = {
        frequency: config.pulse_frequency ?? 1000,
        duty_cycle: config.pulse_duty_cycle ?? 50,
        idle_state: config.idle_state || 'low',
      }
      break
    case 'digital_input':
      moduleConfig = {
        ...DEFAULT_DIGITAL_INPUT_CONFIG,
        // Load existing digital input config from backend
        invert: config.invert ?? false,
        di_alarm_expected_state: config.digital_expected_state === 'HIGH',
        di_alarm_debounce_ms: config.digital_debounce_ms ?? 100,
        di_alarm_invert: config.digital_invert ?? false,
      }
      break
    case 'digital_output':
      moduleConfig = {
        ...DEFAULT_DIGITAL_OUTPUT_CONFIG,
        // Load existing digital output config from backend
        invert: config.invert ?? false,
        initial_state: config.default_state ?? false,
      }
      break
  }

  // Add common settings to moduleConfig
  moduleConfig.log = config.log ?? true
  moduleConfig.log_interval_ms = config.log_interval_ms ?? 1000
  moduleConfig.safety_action = config.safety_action || ''
  moduleConfig.safety_interlock = config.safety_interlock || ''

  // ISA-18.2 Alarm Configuration
  moduleConfig.alarm_enabled = config.alarm_enabled ?? false
  moduleConfig.hi_limit = config.hi_limit ?? config.high_limit  // Support legacy field name
  moduleConfig.lo_limit = config.lo_limit ?? config.low_limit   // Support legacy field name
  moduleConfig.hihi_limit = config.hihi_limit
  moduleConfig.lolo_limit = config.lolo_limit
  moduleConfig.alarm_priority = config.alarm_priority ?? 'medium'
  moduleConfig.alarm_deadband = config.alarm_deadband ?? 1.0
  moduleConfig.alarm_delay_sec = config.alarm_delay_sec ?? 0

  // Ensure color has a valid default (required for type="color" input)
  const configWithDefaults = {
    ...config,
    color: config.color || '#60a5fa',  // Default blue if not set
    // Canonicalize temp units (legacy '°C'/'C' -> 'degC') so the side-panel
    // Temperature Units select matches one of its options.
    ...(config.channel_type === 'thermocouple' || config.channel_type === 'rtd'
      ? { unit: canonicalTempUnit(config.unit) }
      : {})
  }

  editingConfig.value = {
    name: channelName,
    newName: channelName,
    config: configWithDefaults,
    moduleConfig
  }
}

function closeConfigPanel() {
  showConfigPanel.value = false
  selectedChannel.value = null
  editingConfig.value = null
}

// Close config panel when switching tabs if selected channel isn't in the new tab's filter
watch(() => activeTypeTab.value, () => {
  if (showConfigPanel.value && selectedChannel.value) {
    const stillVisible = filteredChannels.value.some(([name]) => name === selectedChannel.value)
    if (!stillVisible) {
      closeConfigPanel()
    }
  }
  // Clear table selections when switching tabs
  selectedTableChannels.value.clear()
})

// A bidirectional DIO line's direction changed (row or side panel) while its
// panel is open: if it left the current tab, close the panel; otherwise rebuild
// it so the DI-/DO-specific sections match the new type.
watch(() => selectedChannel.value ? store.channels[selectedChannel.value]?.channel_type : undefined,
  (newType, oldType) => {
    const name = selectedChannel.value
    if (!name || !showConfigPanel.value || !newType || !oldType || newType === oldType) return
    if (!store.channels[name]?.bidirectional) return
    if (filteredChannels.value.some(([n]) => n === name)) openChannelConfig(name)
    else closeConfigPanel()
  })

// Coerce a form value (string from a number input, number, '', null) to a
// number or null — limits must be sent as numbers, not "" or NaN.
function numOrNull(v: any): number | null {
  if (v === '' || v == null) return null
  const n = Number(v)
  return Number.isFinite(n) ? n : null
}

function saveChannelConfig() {
  if (!editingConfig.value) return

  // Apply is gated by Edit mode (same gate as inline editing). Defense-in-depth
  // in case the button is triggered while disabled (keyboard, etc.).
  if (!canEdit.value) {
    showFeedback('error', 'Enable Edit mode to apply changes')
    return
  }

  if (!mqtt.connected.value) {
    showFeedback('error', 'Not connected to MQTT broker')
    return
  }

  const mc = editingConfig.value.moduleConfig
  const channelType = editingConfig.value.config.channel_type

  // Build the config payload combining general and module-specific settings
  const config: any = {
    // General settings
    description: editingConfig.value.config.description,
    units: mc.scaled_units || editingConfig.value.config.unit,

    // Logging settings
    log: mc.log,
    log_interval_ms: mc.log_interval_ms,

    // Safety settings
    safety_action: mc.safety_action || null,
    safety_interlock: mc.safety_interlock || null,

    alarm_priority: mc.alarm_priority ?? 'medium',
    alarm_deadband: mc.alarm_deadband ?? 1.0,
    alarm_delay_sec: mc.alarm_delay_sec ?? 0,
  }

  // Limits. The side panel binds the inputs directly to editingConfig.config,
  // so persist THOSE fields (previously the save sent a stale moduleConfig
  // snapshot of hi/lo_limit, so edits — and the auto-seeded values — reverted).
  //   Signal Failures (red)  -> low_limit/high_limit  (also drive LOLO/HIHI)
  //   Soft Warnings (yellow) -> low_warning/high_warning (also drive LO/HI)
  {
    const cfg = editingConfig.value.config
    // Counters carry no meaningful signal-failure/soft-warning band (the section
    // is hidden in the panel), so strip any stale limits — including the legacy
    // 32-bit high_limit ceiling — so they don't persist or drive false alarms.
    const isCounter = ['counter', 'counter_input'].includes(channelType)
    const lowLim = isCounter ? null : numOrNull(cfg.low_limit)
    const highLim = isCounter ? null : numOrNull(cfg.high_limit)
    const lowWarn = isCounter ? null : numOrNull(cfg.low_warning)
    const highWarn = isCounter ? null : numOrNull(cfg.high_warning)
    config.low_limit = lowLim
    config.high_limit = highLim
    config.low_warning = lowWarn
    config.high_warning = highWarn
    // Mirror to the ISA-18.2 tiers so the backend's 4-tier evaluation matches.
    config.hihi_limit = highLim
    config.lolo_limit = lowLim
    config.hi_limit = highWarn
    config.lo_limit = lowWarn
    // The "Enable Alarm Checking" checkbox is authoritative — do NOT auto-derive
    // from limits. Signal-failure limits (low_limit/high_limit) drive the red
    // out-of-range display independently of ISA alarm checking, so a channel can
    // have limits with alarm checking off. (Previously any limit forced this true,
    // which made disabling alarm checking impossible on channels with limits.)
    config.alarm_enabled = mc.alarm_enabled ?? false
  }

  // Add thermocouple-specific settings
  if (channelType === 'thermocouple') {
    config.thermocouple_type = mc.tc_type
    config.cjc_source = mc.cjc_source
    if (mc.cjc_source === 'constant') {
      config.cjc_value = mc.cjc_value ?? 25.0
    }
    config.open_detect = mc.open_detect ?? true  // Open TC detection (default: enabled)
    config.auto_zero = mc.auto_zero ?? false
  }

  // Add RTD-specific settings
  if (channelType === 'rtd') {
    config.rtd_type = mc.rtd_type
    config.rtd_wiring = mc.wiring
    config.rtd_current = (parseFloat(mc.excitation_current) || 1000) / 1e6  // µA to A
  }

  // Add voltage input settings
  if (channelType === 'voltage' || channelType === 'voltage_input') {
    // Parse voltage range from string like "10V" to number
    const rangeMatch = mc.range?.match(/^([\d.]+)/)
    config.voltage_range = rangeMatch ? parseFloat(rangeMatch[1]) : 10
    config.terminal_config = mc.terminal_config ?? 'differential'
    config.scale_type = mc.scale_type
    config.scale_slope = mc.scale_slope
    config.scale_offset = mc.scale_offset
    config.pre_scaled_min = mc.pre_scaled_min
    config.pre_scaled_max = mc.pre_scaled_max
    config.scaled_min = mc.scaled_min
    config.scaled_max = mc.scaled_max
  }

  // Add current input settings
  if (channelType === 'current' || channelType === 'current_input') {
    // Parse current range from string like "20mA" to number
    const rangeMatch = mc.range?.match(/^([\d.]+)/)
    config.current_range_ma = rangeMatch ? parseFloat(rangeMatch[1]) : 20
    // NI current modules (9208 etc.) are RSE-only in the DAQmx API and the
    // reader doesn't pass terminal_config for them — store RSE so the metadata
    // matches reality (it's not user-configurable; see the read-only sidebar note).
    config.terminal_config = 'rse'
    config.shunt_resistor_loc = mc.shunt_location ?? 'internal'  // internal or external
    config.four_twenty_scaling = mc.four_twenty_scaling
    config.eng_units_min = mc.eng_units_min
    config.eng_units_max = mc.eng_units_max
  }

  // Add digital I/O settings
  if (channelType === 'digital_input' || channelType === 'digital_output') {
    config.invert = mc.invert
  }
  if (channelType === 'digital_output') {
    config.default_state = mc.initial_state
  }
  // Digital input alarm settings
  if (channelType === 'digital_input') {
    config.digital_alarm_enabled = mc.alarm_enabled ?? false
    config.digital_expected_state = mc.di_alarm_expected_state ? 'HIGH' : 'LOW'
    config.digital_debounce_ms = mc.di_alarm_debounce_ms ?? 100
    config.digital_invert = mc.di_alarm_invert ?? false
  }

  // Strain types — field names must match config_parser.py ChannelConfig
  if (['strain', 'strain_input'].includes(channelType)) {
    config.strain_config = mc.bridge_config  // UI: bridge_config → backend: strain_config
    config.strain_gage_factor = mc.gage_factor
    config.strain_excitation_voltage = mc.excitation_voltage
    config.strain_resistance = mc.nominal_resistance ?? 350.0
    if (mc.poisson_ratio != null) {
      config.poisson_ratio = mc.poisson_ratio
    }
  }

  // IEPE types — field names must match config_parser.py ChannelConfig
  if (['iepe', 'iepe_input'].includes(channelType)) {
    config.terminal_config = mc.terminal_config ?? 'differential'
    config.iepe_coupling = mc.coupling  // UI: coupling → backend: iepe_coupling
    config.iepe_sensitivity = parseFloat(mc.sensitivity) || 100  // UI: sensitivity → backend: iepe_sensitivity
    config.iepe_current = (parseFloat(mc.excitation_current) || 4) / 1000  // UI: mA → backend: Amps
  }

  // Counter types
  if (['counter', 'counter_input'].includes(channelType)) {
    config.counter_mode = mc.mode
    config.counter_edge = mc.edge
    config.initial_count = mc.initial_count
    config.direction = mc.count_direction
    config.counter_min_freq = mc.min_freq ?? 0.1
    config.counter_max_freq = mc.max_freq ?? 1000
    config.pulses_per_unit = mc.pulses_per_unit ?? 1.0
    config.counter_reset_on_read = mc.reset_on_read ?? false
    // NI 9361 input conditioning
    config.terminal_config = mc.terminal_config ?? 'rse'
    config.pullup_enabled = mc.pullup_enabled ?? false
    config.voltage_threshold = Math.max(1.0, Math.min(4.0, mc.voltage_threshold ?? 1.5))
  }

  // Resistance types
  if (['resistance', 'resistance_input'].includes(channelType)) {
    config.wiring = mc.wiring
    config.excitation_current_ma = mc.excitation_current_ma
    config.resistance_range = mc.resistance_range
  }

  // Bridge input
  if (channelType === 'bridge_input') {
    config.bridge_config = mc.bridge_config
    config.excitation_voltage = mc.excitation_voltage
    config.nominal_resistance = mc.nominal_resistance
    config.scaling_type = mc.scaling_type
    config.scale_slope = mc.scale_slope
    config.scale_offset = mc.scale_offset
  }

  // Frequency input
  if (channelType === 'frequency_input') {
    config.min_frequency = mc.min_frequency
    config.max_frequency = mc.max_frequency
    config.edge = mc.edge
    config.filter_enable = mc.filter_enable
  }

  // Voltage output
  if (['voltage_output', 'analog_output'].includes(channelType)) {
    config.voltage_range_min = mc.voltage_range_min
    config.voltage_range_max = mc.voltage_range_max
    config.scaling_type = mc.scaling_type
    config.scale_slope = mc.scale_slope
    config.scale_offset = mc.scale_offset
    config.scaled_min = mc.scaled_min
    config.scaled_max = mc.scaled_max
  }

  // Current output
  if (channelType === 'current_output') {
    config.current_range_ma_min = mc.current_range_ma_min
    config.current_range_ma_max = mc.current_range_ma_max
    config.four_twenty_scaling = mc.four_twenty_scaling
    // When four_twenty_scaling is enabled, backend reads eng_units_min/max
    config.eng_units_min = mc.eng_units_min
    config.eng_units_max = mc.eng_units_max
    config.scaled_min = mc.eng_units_min  // Keep in sync for display fallbacks
    config.scaled_max = mc.eng_units_max
  }

  // Counter output
  if (channelType === 'counter_output') {
    config.initial_count = mc.initial_count
    config.direction = mc.direction
  }

  // Pulse output
  if (channelType === 'pulse_output') {
    config.pulse_frequency = mc.frequency
    config.pulse_duty_cycle = mc.duty_cycle
    config.idle_state = mc.idle_state
  }

  // Modbus register
  if (channelType === 'modbus_register') {
    const ec = editingConfig.value.config
    config.module = ec.module || ''  // device (chassis) binding
    config.modbus_register_type = ec.modbus_register_type || 'holding'
    config.modbus_slave_id = modbusSlaveId(ec.modbus_slave_id)
    config.modbus_address = Number(ec.modbus_address) || 0
    config.modbus_data_type = ec.modbus_data_type || 'float32'
    config.modbus_byte_order = ec.modbus_byte_order || 'big'
    config.modbus_word_order = ec.modbus_word_order || 'big'
    config.modbus_scale = ec.modbus_scale ?? 1.0
    config.modbus_offset = ec.modbus_offset ?? 0.0
    config.modbus_register_count = ec.modbus_register_count || undefined
    config.modbus_register_index = ec.modbus_register_index ?? 0
    config.modbus_write_mode = ec.modbus_write_mode || ''  // preserve FC6 write mode
    // Derived path: [device]:[slave]:[FC]:[reg]. Structured fields above stay
    // authoritative for the backend; this is the human-readable channel name.
    config.physical_channel = deriveModbusPath({
      device: config.module,
      slave: config.modbus_slave_id,
      registerType: config.modbus_register_type,
      address: config.modbus_address,
      writeMode: config.modbus_write_mode,
    })
  }

  // Modbus coil
  if (channelType === 'modbus_coil') {
    const ec = editingConfig.value.config
    config.module = ec.module || ''  // device (chassis) binding
    config.modbus_register_type = ec.modbus_register_type || 'coil'
    config.modbus_slave_id = modbusSlaveId(ec.modbus_slave_id)
    config.modbus_address = Number(ec.modbus_address) || 0
    config.invert = ec.invert ?? false
    config.modbus_write_mode = ec.modbus_write_mode || ''
    config.physical_channel = deriveModbusPath({
      device: config.module,
      slave: config.modbus_slave_id,
      registerType: config.modbus_register_type,
      address: config.modbus_address,
      writeMode: config.modbus_write_mode,
    })
  }

  // Include new_name if renaming the channel
  const isRenaming = editingConfig.value.newName !== editingConfig.value.name
  if (isRenaming) {
    // Validate the new name (format / collision). Invalid names still block.
    const validation = tagDeps.validateTagRename(editingConfig.value.name, editingConfig.value.newName)

    if (!validation.valid) {
      showFeedback('error', validation.warnings.join(', '))
      return
    }

    config.new_name = editingConfig.value.newName
    // Auto-update every reference (widgets, alarms, recording, scripts, …) —
    // no confirmation prompt; a detected reference is fixed, not just flagged.
    propagateChannelRename(editingConfig.value.name, editingConfig.value.newName)
  }

  // Mirror EVERY saved field into the local store NOW. The backend's
  // config/channel/update response only returns {success}, and its async
  // config/channels broadcast can arrive AFTER the panel is reopened — so without
  // this, reopening shows stale values (terminal config, ranges, scaling, alarm
  // limits, TC options…). A comprehensive merge keeps ANY sidebar change sticky.
  const savedCh = store.channels[editingConfig.value.name] as any
  if (savedCh) {
    for (const [k, v] of Object.entries(config)) {
      if (k === 'new_name') continue                 // rename handled separately below
      if (k === 'units') { savedCh.unit = v; continue }  // store uses singular `unit`
      savedCh[k] = v
    }
  }

  // Send to backend via MQTT (use original name as the key)
  mqtt.updateChannelConfig(editingConfig.value.name, config)
  // NI 9361 threshold is module-wide — mirror it to the other counters on the
  // SAME card (other cards untouched).
  if (COUNTER_INPUT_TYPES.has(channelType) && config.voltage_threshold != null) {
    propagateCounterThreshold(editingConfig.value.name, config.voltage_threshold)
  }
  showFeedback('success', isRenaming
    ? `Renamed channel to ${editingConfig.value.newName}`
    : `Configuration saved for ${editingConfig.value.name}`)

  markDirty()
  closeConfigPanel()
}

// Propagate channel rename to all localStorage references
function propagateChannelRename(oldName: string, newName: string) {
  // Dashboard widget references are updated in-memory across all pages and
  // persisted to the project-scoped cache by store.renameChannelInWidgets()
  // (called at the end of this function). No direct localStorage layout edit needed.

  // Update recording config
  const recConfigKey = 'nisystem-recording-config'
  const recConfig = localStorage.getItem(recConfigKey)
  if (recConfig) {
    try {
      const config = JSON.parse(recConfig)
      if (config.triggerChannel === oldName) {
        config.triggerChannel = newName
        localStorage.setItem(recConfigKey, JSON.stringify(config))
        console.log(`Updated recording trigger channel: ${oldName} -> ${newName}`)
      }
    } catch (e) {
      console.error('Failed to update recording config for channel rename:', e)
    }
  }

  // Update selected recording channels
  const recChannelsKey = 'nisystem-recording-channels'
  const recChannels = localStorage.getItem(recChannelsKey)
  if (recChannels) {
    try {
      const channels: string[] = JSON.parse(recChannels)
      const idx = channels.indexOf(oldName)
      if (idx !== -1) {
        channels[idx] = newName
        localStorage.setItem(recChannelsKey, JSON.stringify(channels))
        console.log(`Updated recording channels: ${oldName} -> ${newName}`)
      }
    } catch (e) {
      console.error('Failed to update recording channels for channel rename:', e)
    }
  }

  // Update scripts (channel references in formulas)
  updateStorageArrayReferences('nisystem-scripts', oldName, newName)
  updateStorageArrayReferences('nisystem-sequences', oldName, newName)
  updateStorageArrayReferences('nisystem-alarms', oldName, newName)
  updateStorageArrayReferences('nisystem-transformations', oldName, newName)
  updateStorageArrayReferences('nisystem-triggers', oldName, newName)

  // Move the live alarm config to the new tag (the reactive/backend-synced one,
  // not just the localStorage array above) so a renamed channel keeps its alarm
  // instead of leaving a dangling reference. No prompt — just fix it.
  if (safety.renameAlarmChannel(oldName, newName)) {
    // Drop the stale backend alarm keyed to the old channel; the debounced
    // alarm-config sync will (re)create it under the new channel.
    try { mqtt.sendNodeCommand('safety/alarm/delete', { channel: oldName }) } catch { /* non-fatal */ }
  }

  // Update the dashboard store's widgets
  store.renameChannelInWidgets(oldName, newName)
}

// Helper to update channel references in stored arrays
function updateStorageArrayReferences(key: string, oldName: string, newName: string) {
  const data = localStorage.getItem(key)
  if (!data) return

  try {
    let items = JSON.parse(data)
    let updated = false

    // Replace channel references in string fields
    const replaceInString = (str: string): string => {
      if (typeof str !== 'string') return str
      // Replace channel name patterns like "channels.oldName" or "values['oldName']"
      return str
        .replace(new RegExp(`channels\\.${oldName}\\b`, 'g'), `channels.${newName}`)
        .replace(new RegExp(`values\\['${oldName}'\\]`, 'g'), `values['${newName}']`)
        .replace(new RegExp(`values\\["${oldName}"\\]`, 'g'), `values["${newName}"]`)
        .replace(new RegExp(`getChannel\\(['"]${oldName}['"]\\)`, 'g'), `getChannel('${newName}')`)
    }

    const processItem = (item: any): boolean => {
      let changed = false
      for (const prop of Object.keys(item)) {
        if (typeof item[prop] === 'string') {
          const newVal = replaceInString(item[prop])
          if (newVal !== item[prop]) {
            item[prop] = newVal
            changed = true
          }
        }
        if (item[prop] === oldName) {
          item[prop] = newName
          changed = true
        }
      }
      return changed
    }

    if (Array.isArray(items)) {
      for (const item of items) {
        if (processItem(item)) updated = true
      }
    }

    if (updated) {
      localStorage.setItem(key, JSON.stringify(items))
      console.log(`Updated ${key} for channel rename: ${oldName} -> ${newName}`)
    }
  } catch (e) {
    console.error(`Failed to update ${key} for channel rename:`, e)
  }
}

// Save configuration - to project if one is loaded, otherwise prompt to create one
async function saveToFile() {
  if (isSaving.value) return  // Guard against double-click
  if (!mqtt.connected.value) {
    showFeedback('error', 'Not connected to MQTT broker')
    return
  }

  // If a project is loaded, save to the project
  const currentProject = projectFiles.currentProject.value
  if (currentProject) {
    isSaving.value = true
    try {
      const success = await projectFiles.saveProject(currentProject)
      if (success) {
        showFeedback('success', `Saved to project: ${currentProject}`)
        configDirty.value = false
        // Auto-push to any cRIO nodes if present
        autoPushToRemoteNodes()
      } else {
        showFeedback('error', 'Failed to save project')
      }
    } catch (e: any) {
      showFeedback('error', `Save failed: ${e.message || 'Unknown error'}`)
    } finally {
      isSaving.value = false
    }
    return
  }

  // No project loaded - prompt user to create one
  showCreateProjectDialog.value = true
}

// Create Project Dialog state
const showCreateProjectDialog = ref(false)
const newProjectName = ref('')

async function createAndSaveProject() {
  if (!newProjectName.value.trim()) {
    showFeedback('error', 'Please enter a project name')
    return
  }

  const filename = newProjectName.value.trim().replace(/\s+/g, '_') + '.json'
  isSaving.value = true

  try {
    const success = await projectFiles.saveProject(filename, newProjectName.value.trim())
    if (success) {
      showFeedback('success', `Created and saved project: ${filename}`)
      configDirty.value = false
      showCreateProjectDialog.value = false
      newProjectName.value = ''
      // Auto-push to any cRIO nodes if present
      autoPushToRemoteNodes()
    } else {
      showFeedback('error', 'Failed to create project')
    }
  } catch (e: any) {
    showFeedback('error', `Create project failed: ${e.message || 'Unknown error'}`)
  } finally {
    isSaving.value = false
  }
}

// Reload config from disk (re-reads the INI file)
function reloadConfig() {
  if (isReloading.value) return  // Guard against double-click
  if (!mqtt.connected.value) {
    showFeedback('error', 'Not connected to MQTT broker')
    return
  }

  // Warn if there are unsaved changes
  let confirmMessage = 'Reload configuration from disk?\n\nThis will discard any changes made in the backend that haven\'t been saved to disk.'

  if (configDirty.value) {
    confirmMessage = 'WARNING: You have unsaved changes!\n\nReloading will discard all unsaved changes in both the UI and backend.\n\nReload anyway?'
  }

  if (!confirm(confirmMessage)) {
    return
  }

  isReloading.value = true
  mqtt.sendNodeCommand('config/reload', {})
  showFeedback('info', 'Reloading configuration from disk...')

  // Reset dirty flag and reload delay
  setTimeout(() => {
    isReloading.value = false
    configDirty.value = false
    showFeedback('success', 'Configuration reloaded from disk')
  }, 1500)
}

// Open Save As dialog - commented out, button removed from UI
// function openSaveAsDialog() {
//   if (!mqtt.connected.value) {
//     showFeedback('error', 'Not connected to MQTT broker')
//     return
//   }
//   const baseName = currentConfigName.value.replace('.ini', '')
//   saveAsFilename.value = baseName
//   showSaveAsDialog.value = true
// }

// Save with new filename (legacy - now uses project system)
function saveAsFile() {
  if (!saveAsFilename.value.trim()) {
    showFeedback('error', 'Please enter a filename')
    return
  }
  // Use the project system for saving
  saveToFile()
  showSaveAsDialog.value = false
  saveAsFilename.value = ''
}

// Load config from file
const showLoadDialog = ref(false)
const availableConfigs = ref<string[]>([])
const selectedConfigFile = ref('')

function openLoadDialog() {
  if (!mqtt.connected.value) {
    showFeedback('error', 'Not connected to MQTT broker')
    return
  }
  // Request list of available configs
  mqtt.sendNodeCommand('config/list')
  showLoadDialog.value = true
}

function loadFromFile() {
  if (!selectedConfigFile.value) {
    showFeedback('error', 'No configuration selected')
    return
  }
  const doLoad = () => {
    mqtt.loadConfig(selectedConfigFile.value)
    showFeedback('info', `Loading configuration: ${selectedConfigFile.value}...`)
    currentConfigName.value = selectedConfigFile.value
    configDirty.value = false
    showLoadDialog.value = false
    selectedConfigFile.value = ''
  }
  checkUnsavedChanges(doLoad)
}

// Config update handler (registered in onMounted via unsubConfigUpdate)
function handleConfigUpdateResponse(response: any) {
  console.log('[ConfigTab] Config update response:', response)
  // Only show feedback for actual success/failure responses, not data responses
  // Data responses like { configs: [...] } don't have success field
  if (response.success === true) {
    showFeedback('success', response.message || 'Configuration updated')
  } else if (response.success === false || response.error) {
    // Log full response for debugging - this will appear in browser console
    console.error('[ConfigTab] Configuration update FAILED:', {
      success: response.success,
      message: response.message,
      error: response.error,
      fullResponse: response
    })
    // If there's a failed array with details, log each failure reason
    if (response.failed && Array.isArray(response.failed) && response.failed.length > 0) {
      console.error('[ConfigTab] Failed channels:')
      response.failed.forEach((f: { name?: string; error?: string }) => {
        console.error(`  - ${f.name || 'unknown'}: ${f.error || 'no reason'}`)
      })
    }
    // Backend sends 'message' field, not 'error' - use either
    const errorMsg = response.message || response.error || 'Configuration update failed (no details)'
    showFeedback('error', errorMsg)
  }
  // If neither success nor error, it's a data response - no feedback needed

  // Handle config list response
  if (response.configs) {
    availableConfigs.value = response.configs as unknown as string[]
  }
}

// Get column headers based on active tab
const tableColumns = computed(() => {
  const baseColumns: Array<{ key: string; label: string; width: string; align?: string }> = [
    // align center so the 'EN' header sits over the centered per-row checkbox
    // (the header th's inline text-align beats the .col-enable stylesheet rule).
    { key: 'enable', label: 'EN', width: '40px', align: 'center' },
    { key: 'type', label: 'TYPE', width: '50px' },
    { key: 'tag', label: 'TAG', width: '100px' },
    // CHANNEL/DESCRIPTION sized so wide tabs (CTR, mA-OUT, V-OUT) fit beside
    // the 380px sidebar without clipping. Truncated text still tooltips on
    // hover, and the per-column drag handle lets users widen as needed.
    { key: 'channel', label: 'CHANNEL', width: '200px' },
    // 'auto' makes DESCRIPTION the single flexible column: in table-layout:fixed
    // it soaks up all the leftover container width, so every other column (the
    // select checkbox, EN, TYPE, ...) renders at its exact fixed width on every
    // tab instead of growing by a per-tab proportional share. Description already
    // truncates with a hover tooltip, so absorbing slack here is harmless.
    { key: 'description', label: 'DESCRIPTION', width: 'auto' },
  ]

  switch (activeTypeTab.value) {
    case 'thermocouple':
      return [
        ...baseColumns,
        { key: 'tc_type', label: 'TC TYPE', width: '70px' },
        { key: 'cjc', label: 'CJC', width: '60px' },
        { key: 'units', label: 'UNITS', width: '60px' },
        { key: 'value', label: 'TEMP', width: '100px' },
      ]
    case 'rtd':
      return [
        ...baseColumns,
        { key: 'rtd_type', label: 'RTD TYPE', width: '100px' },
        { key: 'wiring', label: 'WIRING', width: '70px' },
        { key: 'units', label: 'UNITS', width: '60px' },
        { key: 'value', label: 'TEMP', width: '100px' },
      ]
    case 'voltage_input':
      return [
        ...baseColumns,
        { key: 'terminal_config', label: 'TERM', width: '70px' },
        { key: 'raw_min', label: 'RAW MIN', width: '70px' },
        { key: 'raw_max', label: 'RAW MAX', width: '70px' },
        { key: 'scaled_min', label: 'SCALED MIN', width: '80px' },
        { key: 'scaled_max', label: 'SCALED MAX', width: '80px' },
        { key: 'unit', label: 'UNIT', width: '60px' },
        { key: 'value', label: 'VALUE', width: '100px' },
      ]
    case 'current_input':
      // No TERM column: NI current modules (9208 etc.) are RSE-only in the
      // DAQmx API and the reader doesn't pass terminal_config for them, so the
      // field isn't user-configurable.
      return [
        ...baseColumns,
        { key: 'raw_min', label: 'RAW MIN', width: '70px' },
        { key: 'raw_max', label: 'RAW MAX', width: '70px' },
        { key: 'scaled_min', label: 'SCALED MIN', width: '80px' },
        { key: 'scaled_max', label: 'SCALED MAX', width: '80px' },
        { key: 'unit', label: 'UNIT', width: '60px' },
        { key: 'value', label: 'VALUE', width: '100px' },
      ]
    case 'strain':
    case 'strain_input':
      return [
        ...baseColumns,
        { key: 'bridge', label: 'BRIDGE', width: '80px' },
        { key: 'gage', label: 'GAGE FACTOR', width: '90px' },
        { key: 'excitation', label: 'EXCIT', width: '60px' },
        { key: 'value', label: 'VALUE', width: '100px' },
      ]
    case 'iepe':
    case 'iepe_input':
      return [
        ...baseColumns,
        { key: 'terminal_config', label: 'TERM', width: '70px' },
        { key: 'coupling', label: 'COUPLING', width: '70px' },
        { key: 'sensitivity', label: 'SENS (mV/g)', width: '90px' },
        { key: 'units', label: 'UNITS', width: '60px' },
        { key: 'value', label: 'VALUE', width: '100px' },
      ]
    case 'counter':
    case 'counter_input':
      return [
        ...baseColumns,
        { key: 'terminal_config', label: 'TERM', width: '70px' },
        { key: 'mode', label: 'MODE', width: '100px' },
        { key: 'edge', label: 'EDGE', width: '70px' },
        { key: 'pulses_per_unit', label: 'PULSES/UNIT', width: '90px' },
        { key: 'min_freq', label: 'MIN FREQ', width: '80px' },
        { key: 'max_freq', label: 'MAX FREQ', width: '80px' },
        { key: 'pullup_enabled', label: 'PULLUP', width: '60px', align: 'center' },
        { key: 'voltage_threshold', label: 'THRESH (V)', width: '80px' },
        { key: 'value', label: 'COUNT', width: '100px' },
        { key: 'reset', label: 'RESET', width: '60px' },
      ]
    case 'pulse_output':
      return [
        ...baseColumns,
        { key: 'frequency', label: 'FREQ (Hz)', width: '100px' },
        { key: 'duty_cycle', label: 'DUTY %', width: '80px' },
        { key: 'idle_state', label: 'IDLE', width: '60px' },
        { key: 'value', label: 'VALUE', width: '100px' },
      ]
    case 'resistance':
    case 'resistance_input':
      return [
        ...baseColumns,
        { key: 'wiring', label: 'WIRING', width: '70px' },
        { key: 'range', label: 'RANGE (Ω)', width: '80px', align: 'center' },
        { key: 'value', label: 'VALUE', width: '100px', align: 'right' },
      ]
    case 'digital_input':
    case 'digital_output':
      return [
        ...baseColumns,
        { key: 'logic', label: 'LOGIC', width: '60px' },
        { key: 'invert', label: 'INV', width: '50px' },
        { key: 'state', label: 'STATE', width: '80px' },
      ]
    case 'voltage_output':
      return [
        ...baseColumns,
        { key: 'raw_min', label: 'RAW MIN', width: '70px' },
        { key: 'raw_max', label: 'RAW MAX', width: '70px' },
        { key: 'scaled_min', label: 'SCALED MIN', width: '80px' },
        { key: 'scaled_max', label: 'SCALED MAX', width: '80px' },
        { key: 'unit', label: 'UNIT', width: '60px' },
        { key: 'output_setpoint', label: 'OUTPUT', width: '70px' },
        { key: 'value', label: 'VALUE', width: '100px' },
      ]
    case 'current_output':
      return [
        ...baseColumns,
        { key: 'raw_min', label: 'RAW MIN', width: '70px' },
        { key: 'raw_max', label: 'RAW MAX', width: '70px' },
        { key: 'scaled_min', label: 'SCALED MIN', width: '80px' },
        { key: 'scaled_max', label: 'SCALED MAX', width: '80px' },
        { key: 'unit', label: 'UNIT', width: '60px' },
        { key: 'output_setpoint', label: 'OUTPUT', width: '70px' },
        { key: 'value', label: 'VALUE', width: '100px' },
      ]
    case 'analog_output':
      // Fallback for generic analog output (shouldn't be used with new tabs)
      return [
        ...baseColumns,
        { key: 'raw_min', label: 'RAW MIN', width: '70px' },
        { key: 'raw_max', label: 'RAW MAX', width: '70px' },
        { key: 'scaled_min', label: 'SCALED MIN', width: '80px' },
        { key: 'scaled_max', label: 'SCALED MAX', width: '80px' },
        { key: 'unit', label: 'UNIT', width: '60px' },
        { key: 'value', label: 'VALUE', width: '100px' },
      ]
    case 'bridge_input':
      return [
        ...baseColumns,
        { key: 'bridge_config', label: 'BRIDGE', width: '70px', align: 'center' },
        { key: 'excitation_voltage', label: 'EXCIT (V)', width: '80px', align: 'center' },
        { key: 'value', label: 'VALUE', width: '100px', align: 'right' },
      ]
    case 'frequency_input':
      return [
        ...baseColumns,
        { key: 'edge', label: 'EDGE', width: '70px', align: 'center' },
        { key: 'min_frequency', label: 'MIN (Hz)', width: '80px', align: 'center' },
        { key: 'max_frequency', label: 'MAX (Hz)', width: '80px', align: 'center' },
        { key: 'value', label: 'VALUE', width: '100px', align: 'right' },
      ]
    case 'counter_output':
      return [
        ...baseColumns,
        { key: 'initial_count', label: 'INIT COUNT', width: '80px', align: 'center' },
        { key: 'direction', label: 'DIR', width: '60px', align: 'center' },
        { key: 'value', label: 'VALUE', width: '100px', align: 'right' },
      ]
    case 'modbus':
      // MIN/MAX are meaningless for Modbus register/coil values (read or write).
      return [
        ...baseColumns,
        { key: 'units', label: 'UNITS', width: '60px', align: 'center' },
        { key: 'value', label: 'VALUE', width: '140px', align: 'center' },
      ]
    default:
      return [
        ...baseColumns,
        { key: 'unit', label: 'UNITS', width: '60px', align: 'center' },
        { key: 'min', label: 'MIN', width: '60px', align: 'center' },
        { key: 'max', label: 'MAX', width: '60px', align: 'center' },
        { key: 'value', label: 'VALUE', width: '100px', align: 'center' },
      ]
  }
})

// Initialize enable states on mount and when channels change
onMounted(() => {
  initializeEnableStates()

  // Register MQTT callbacks (capture unsub functions for cleanup)
  unsubDiscovery = mqtt.onDiscovery((result) => {
    console.log('[ConfigTab] onDiscovery callback fired:', result?.success, result?.total_channels)
    if (userClosedDiscovery.value) {
      console.debug('[ConfigTab] Ignoring discovery result - user closed panel')
      return
    }
    if (result.success) {
      const totalChannels = result.total_channels || 0
      const chassisCount = result.chassis?.length || 0
      const crioCount = result.crio_nodes?.length || 0
      const opto22Count = result.opto22_nodes?.length || 0
      const parts = []
      if (chassisCount > 0) parts.push(`${chassisCount} cDAQ`)
      if (crioCount > 0) parts.push(`${crioCount} cRIO`)
      if (opto22Count > 0) parts.push(`${opto22Count} Opto22`)
      const deviceText = parts.length > 0 ? parts.join(', ') : 'No devices'
      showFeedback('success', `Found ${deviceText}, ${totalChannels} channels`)
      expandAllDiscovery()
    } else {
      showFeedback('error', result.error || result.message || 'Discovery failed')
    }
  })

  unsubCrioResponse = mqtt.onCrioResponse((result) => {
    resolvePendingPush(result.node_id)
    // Keep "waiting for confirmation" up while other pushed nodes are pending.
    const stillWaiting = pendingPushTimers.size > 0
    if (result.success) {
      if (!stillWaiting) showFeedback('success', result.message || 'Config confirmed by node')
    } else {
      showFeedback('error', result.message || result.error || 'Node rejected the config push', 10000)
    }
  })

  unsubConfigUpdate = mqtt.onConfigUpdate(handleConfigUpdateResponse)

  unsubSystemUpdate = mqtt.onSystemUpdate((result: any) => {
    if (result.success) {
      showFeedback('success', `System settings updated: Scan ${result.scan_rate_hz} Hz, Publish ${result.publish_rate_hz} Hz`)
    } else {
      showFeedback('error', `Failed to update system settings: ${result.error || 'Unknown error'}`)
    }
  })
})

// Cleanup on unmount: cancel scan + unregister all MQTT callbacks
onBeforeUnmount(() => {
  if (mqtt.isScanning.value) {
    mqtt.cancelScan()
  }
  showDiscoveryPanel.value = false
  if (unsubDiscovery) { unsubDiscovery(); unsubDiscovery = null }
  if (unsubCrioResponse) { unsubCrioResponse(); unsubCrioResponse = null }
  clearPendingPushes()
  if (unsubConfigUpdate) { unsubConfigUpdate(); unsubConfigUpdate = null }
  if (unsubSystemUpdate) { unsubSystemUpdate(); unsubSystemUpdate = null }
})

watch(() => Object.keys(store.channels), () => {
  initializeEnableStates()
})

// Watch for cRIO node selection changes to trigger channel discovery
watch(
  () => [newChannelForm.value.source_type, newChannelForm.value.node_id],
  ([sourceType, nodeId]) => {
    // When cRIO node is selected and we don't have discovery data for it, request discovery
    if (sourceType === 'crio' && nodeId && !crioDiscoveryChannels.value[nodeId]) {
      console.log('[ConfigurationTab] Requesting cRIO channel discovery for:', nodeId)
      mqtt.requestCrioChannelDiscovery(nodeId)
    }
  }
)

// Generate a suggested channel name from a physical channel path
// e.g. "cDAQ1Mod1/ai0" → "AI_Mod1_ch00", "Mod5/ai3" → "AI_Mod5_ch03"
function suggestChannelName(physicalChannel: string, channelType: string): string {
  // Type prefix map
  const prefixMap: Record<string, string> = {
    'thermocouple': 'TC', 'rtd': 'RTD',
    'voltage': 'AI', 'voltage_input': 'AI', 'analog_input': 'AI',
    'current': 'CI', 'current_input': 'CI',
    'digital_input': 'DI', 'digital_output': 'DO',
    'voltage_output': 'AO', 'current_output': 'CO',
    'counter': 'CTR', 'counter_input': 'CTR',
    'pulse_output': 'PO', 'counter_output': 'PO',
    'strain': 'SG', 'strain_input': 'SG', 'bridge_input': 'SG',
    'iepe': 'IEPE', 'iepe_input': 'IEPE',
    'resistance': 'RES', 'resistance_input': 'RES',
    'frequency_input': 'FREQ',
  }
  const prefix = prefixMap[channelType] || 'CH'

  // Extract module and channel index from physical path
  // Patterns: "cDAQ1Mod1/ai0", "Mod5/ai3", "cDAQ1Mod2/port0/line0"
  const modMatch = physicalChannel.match(/Mod(\d+)/i)
  const chMatch = physicalChannel.match(/(?:ai|ao|port\d+\/line|ctr|ci|co|fi)(\d+)$/i)
  const mod = modMatch ? `Mod${modMatch[1]}` : ''
  const ch = chMatch?.[1] ? `ch${chMatch[1].padStart(2, '0')}` : ''

  const name = [prefix, mod, ch].filter(Boolean).join('_')

  // Ensure uniqueness by appending a number if needed
  if (!store.channels[name]) return name
  for (let i = 2; i < 1000; i++) {
    const candidate = `${name}_${i}`
    if (!store.channels[candidate]) return candidate
  }
  return name
}

// Watch for physical channel selection to auto-suggest a name. Deliberately
// does NOT change channel_type: the physical-channel dropdown is already
// filtered to types compatible with the chosen Channel Type, so selecting a
// channel must not clobber the user's (or the tab's) selection. (It also used
// to write the raw discovery type — e.g. "ai" — which isn't a dropdown option
// and blanked the Channel Type field.)
watch(
  () => newChannelForm.value.physical_channel,
  (physicalChannel) => {
    if (!physicalChannel || physicalChannel === '__manual__') return

    const availableChannels = getAvailablePhysicalChannels()
    const selectedChannel = availableChannels.find(ch => ch.value === physicalChannel)

    // Auto-suggest a name if the name field is empty or still has a previous auto-suggestion
    const currentName = newChannelForm.value.name
    const looksAutoGenerated = !currentName || /^(TC|RTD|AI|CI|DI|DO|AO|CO|CTR|PO|SG|IEPE|RES|FREQ|CH)_Mod\d/.test(currentName)
    if (looksAutoGenerated) {
      const resolvedType = selectedChannel?.type
        ? (({ 'analog_input': 'voltage', 'voltage_input': 'voltage', 'current_input': 'current',
              'analog_output': 'voltage_output', 'voltage_output': 'voltage_output' } as Record<string, string>)[selectedChannel.type] || selectedChannel.type)
        : newChannelForm.value.channel_type
      newChannelForm.value.name = suggestChannelName(physicalChannel, resolvedType)
    }
  }
)
</script>

<template>
  <div class="config-tab">
    <!-- Search and Actions Bar -->
    <div class="actions-bar">
      <div class="left-actions">
        <button
          class="action-btn edit-btn"
          :class="{ active: editMode, 'no-permission': !hasEditPermission }"
          @click="toggleEditMode"
          :disabled="store.isAcquiring"
          :title="!hasEditPermission ? 'Login required to edit (Operator+)' : (store.isAcquiring ? 'Stop acquisition to edit' : (editMode ? 'Exit edit mode' : 'Enter edit mode'))"
        >
          <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M11 4H4a2 2 0 0 0-2 2v14a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2v-7"/>
            <path d="M18.5 2.5a2.121 2.121 0 0 1 3 3L12 15l-4 1 1-4 9.5-9.5z"/>
          </svg>
          {{ editMode ? 'EDITING' : 'Edit' }}
          <span v-if="!hasEditPermission" class="lock-badge">🔒</span>
        </button>
        <!-- Group 1: File Operations (save / reload / export / import / validate) -->
        <button
          class="action-btn"
          :class="{ dirty: configDirty, 'no-permission': !hasEditPermission }"
          @click="saveToFile()"
          :disabled="isSaving || !hasEditPermission"
          :title="!hasEditPermission ? 'Requires Operator or higher' : (projectFiles.currentProject.value
            ? `Save to project: ${projectFiles.currentProject.value}`
            : 'Create new project and save')"
        >
          <svg v-if="!isSaving" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M19 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h11l5 5v11a2 2 0 0 1-2 2z"/>
            <polyline points="17 21 17 13 7 13 7 21"/>
            <polyline points="7 3 7 8 15 8"/>
          </svg>
          <span v-else class="spinner"></span>
          {{ isSaving ? 'Saving...' : 'Save' }}
          <span v-if="configDirty && !isSaving" class="dirty-indicator">*</span>
        </button>
        <button class="action-btn icon-btn" @click="reloadConfig" :disabled="isReloading || !mqtt.connected.value || !hasEditPermission" :title="!hasEditPermission ? 'Requires Operator or higher' : 'Reload configuration from disk (discard unsaved changes)'">
          <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <polyline points="23 4 23 10 17 10"/>
            <polyline points="1 20 1 14 7 14"/>
            <path d="M3.51 9a9 9 0 0 1 14.85-3.36L23 10M1 14l4.64 4.36A9 9 0 0 0 20.49 15"/>
          </svg>
        </button>
        <button class="action-btn icon-btn" @click="exportProject" :disabled="isExporting || !hasEditPermission" :title="!hasEditPermission ? 'Requires Operator or higher' : 'Export: save a timestamped copy to config/projects/'">
          <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M8 17H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2v10a2 2 0 0 1-2 2h-3"/>
            <polyline points="12 15 12 22"/>
            <polyline points="9 19 12 22 15 19"/>
          </svg>
        </button>
        <button class="action-btn icon-btn" @click="triggerImport" :disabled="!hasEditPermission" :title="!hasEditPermission ? 'Requires Operator or higher' : 'Import a project file'">
          <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/>
            <polyline points="7 10 12 15 17 10"/>
            <line x1="12" y1="15" x2="12" y2="3"/>
          </svg>
        </button>
        <input
          ref="importFileInput"
          type="file"
          accept=".json"
          style="display: none"
          @change="handleImportFile"
        />
        <button class="action-btn icon-btn" @click="validateConfiguration" :disabled="isValidating" title="Validate all channel configurations">
          <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M9 11l3 3L22 4"/>
            <path d="M21 12v7a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h11"/>
          </svg>
        </button>

        <div class="toolbar-divider"></div>

        <!-- Auto Discovery button -->
        <button class="action-btn primary" @click="scanDevices" :disabled="isScanning || !hasEditPermission" :title="!hasEditPermission ? 'Requires Operator or higher' : 'Auto-discover hardware devices'" :class="{ 'no-permission': !hasEditPermission }">
          <svg v-if="!isScanning" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <circle cx="11" cy="11" r="8"/><path d="M21 21l-4.35-4.35"/>
            <path d="M8 11h6M11 8v6"/>
          </svg>
          <span v-else class="spinner"></span>
          {{ isScanning ? 'Discovering...' : 'Auto Discovery' }}
        </button>

        <!-- Search -->
        <div class="search-box">
          <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <circle cx="11" cy="11" r="8"/><path d="M21 21l-4.35-4.35"/>
          </svg>
          <input
            v-model="searchQuery"
            type="text"
            placeholder="Search channels..."
            class="search-input"
          />
        </div>

        <!-- Sort -->
        <div class="sort-box" title="Sort the channel list">
          <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M3 6h13M3 12h9M3 18h5M17 8V4m0 0l-3 3m3-3l3 3M17 16v4m0 0l-3-3m3 3l3-3"/>
          </svg>
          <select v-model="sortMode" class="sort-select">
            <option value="chassis">Sort: Chassis</option>
            <option value="tag">Sort: Tag name</option>
            <option value="channel">Sort: Channel</option>
            <option value="description">Sort: Description</option>
          </select>
          <button
            class="sort-dir-btn"
            @click="sortDir = sortDir === 'asc' ? 'desc' : 'asc'"
            :title="sortDir === 'asc' ? 'Ascending (A→Z) — click for Z→A' : 'Descending (Z→A) — click for A→Z'"
          >
            {{ sortDir === 'asc' ? 'A→Z' : 'Z→A' }}
          </button>
        </div>

        <div class="toolbar-divider"></div>

        <!-- Group 2: View/Mode Toggles -->
        <button v-if="isAdmin" class="action-btn" @click="openSystemSettings" title="System settings (scan rate, publish rate)">
          <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <circle cx="12" cy="12" r="3"/>
            <path d="M12 1v4M12 19v4M4.22 4.22l2.83 2.83M16.95 16.95l2.83 2.83M1 12h4M19 12h4M4.22 19.78l2.83-2.83M16.95 7.05l2.83-2.83"/>
          </svg>
          Settings
        </button>
        <button class="action-btn" @click="autoGenerateWidgets" :disabled="!hasEditPermission" :title="!hasEditPermission ? 'Requires Operator or higher' : 'Auto-generate widgets for all channels based on channel type'" :class="{ 'no-permission': !hasEditPermission }">
          <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <rect x="3" y="3" width="7" height="7"/>
            <rect x="14" y="3" width="7" height="7"/>
            <rect x="14" y="14" width="7" height="7"/>
            <rect x="3" y="14" width="7" height="7"/>
          </svg>
          Auto-Gen Widgets
        </button>
        <button
          class="action-btn limits-btn"
          :class="{ active: showLimitColors }"
          @click="showLimitColors = !showLimitColors"
          title="Toggle alarm/warning colors based on channel limits"
        >
          <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <circle cx="12" cy="12" r="10"/>
            <path d="M12 8v4"/>
            <path d="M12 16h.01"/>
          </svg>
          {{ showLimitColors ? 'Limits ON' : 'Limits OFF' }}
        </button>

        <div class="toolbar-divider"></div>

        <!-- Group 5: Apply/Push (sends to hardware) -->
        <!-- cDAQ mode: "Apply" (reinit local tasks only) -->
        <!-- cRIO/Opto22 mode: "Push" (reinit + push to remote nodes) -->
        <button
          class="action-btn"
          :class="{ 'out-of-sync': !isCdaqMode && hasCrioOutOfSync, 'no-permission': !hasEditPermission }"
          @click="applyConfigChanges"
          :disabled="!mqtt.connected.value || !hasEditPermission"
          :title="!hasEditPermission ? 'Requires Operator or higher' : (isCdaqMode ? 'Apply channel config to local hardware. Note: this is only needed for cRIO hardware.' : (hasCrioOutOfSync ? 'Push config to hardware (out of sync!) — only needed for cRIO hardware' : 'Push channel config to remote nodes — only needed for cRIO hardware'))"
        >
          <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M22 11.08V12a10 10 0 1 1-5.93-9.14"/>
            <polyline points="22 4 12 14.01 9 11.01"/>
          </svg>
          {{ isCdaqMode ? 'Apply' : 'Push' }}
          <span v-if="!isCdaqMode && hasCrioOutOfSync" class="sync-badge">!</span>
        </button>
      </div>
      <div class="right-info">
        <div v-if="store.status?.simulation_mode" class="sim-mode-indicator" title="Running in simulation mode - no real hardware">
          <svg width="12" height="12" viewBox="0 0 24 24" fill="currentColor">
            <path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm-2 15l-5-5 1.41-1.41L10 14.17l7.59-7.59L19 8l-9 9z"/>
          </svg>
          SIM MODE
        </div>
        <div v-if="crioStatus.state !== 'none'" class="crio-status-indicator" :class="crioStatus.state" :title="crioStatus.details">
          <svg v-if="crioStatus.state === 'offline'" width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <circle cx="12" cy="12" r="10"/>
            <line x1="4.93" y1="4.93" x2="19.07" y2="19.07"/>
          </svg>
          <svg v-else-if="crioStatus.state === 'out-of-sync'" width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <circle cx="12" cy="12" r="10"/>
            <line x1="12" y1="8" x2="12" y2="12"/>
            <line x1="12" y1="16" x2="12.01" y2="16"/>
          </svg>
          <svg v-else width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M22 11.08V12a10 10 0 1 1-5.93-9.14"/>
            <polyline points="22 4 12 14.01 9 11.01"/>
          </svg>
          {{ crioStatus.message }}
        </div>
      </div>
    </div>

    <!-- Channel Type Tabs + Status Bar -->
    <div class="type-tabs-row">
      <div class="type-tabs">
        <button
          v-for="tab in visibleTypeTabs"
          :key="tab.id"
          class="type-tab"
          :data-type="tab.id"
          :class="{
            active: activeTypeTab === tab.id,
            'in-use': tab.id === 'all'
              ? Object.keys(store.channels).length > 0
              : (typeChannelCounts[tab.id] || 0) > 0
          }"
          @click="activeTypeTab = tab.id"
        >
          <span class="tab-icon">{{ tab.icon }}</span>
          {{ tab.label }}
        </button>
      </div>
      <div class="status-compact">
        <span class="status-item channels">{{ Object.keys(store.channels).length }} ch</span>
        <span class="status-item mqtt" :class="{ connected: mqtt.connected.value }">
          {{ mqtt.connected.value ? 'MQTT' : 'Disconnected' }}
        </span>
      </div>
    </div>

    <!-- Feedback Banner — always present (reserves its row so events don't shift
         layout); fades to a blank background when idle. -->
    <div
      class="feedback-message"
      :class="feedbackActive && feedbackMessage ? feedbackMessage.type : ''"
      aria-live="polite"
    >
      {{ feedbackMessage?.text || '' }}
    </div>

    <!-- Populating Channels Indicator -->
    <Transition name="fade">
      <div v-if="isPopulating" class="populating-banner">
        <span class="spinner"></span>
        Populating channels — configuring hardware...
      </div>
    </Transition>

    <div class="main-content">
      <!-- Modbus Device Configuration (shown when MODBUS tab is active) -->
      <ModbusDeviceConfig
        v-if="activeTypeTab === 'modbus'"
        :edit-mode="editMode"
        @dirty="markDirty"
      />

      <!-- REST API Device Configuration (shown when REST tab is active) -->
      <RestApiDeviceConfig
        v-if="activeTypeTab === 'rest_api'"
        :edit-mode="editMode"
        @dirty="markDirty"
      />

      <!-- OPC-UA Device Configuration (shown when OPC-UA tab is active) -->
      <OpcUaDeviceConfig
        v-if="activeTypeTab === 'opc_ua'"
        :edit-mode="editMode"
        @dirty="markDirty"
      />

      <!-- EtherNet/IP Device Configuration (shown when AB PLC tab is active) -->
      <EtherNetIPDeviceConfig
        v-if="activeTypeTab === 'ethernet_ip'"
        :edit-mode="editMode"
        @dirty="markDirty"
      />

      <!-- Compact FieldPoint Configuration (admin only) -->
      <CompactFieldpointDeviceConfig
        v-if="activeTypeTab === 'cfp'"
        :edit-mode="editMode"
        @dirty="markDirty"
      />

      <!-- GC Analyzer Node Configuration -->
      <GcNodeDeviceConfig
        v-if="activeTypeTab === 'gc'"
        :edit-mode="editMode"
        @dirty="markDirty"
      />

      <!-- Channel Table -->
      <!-- Batch Action Bar - appears when channels are selected -->
      <div v-if="selectedTableChannels.size > 0" class="batch-action-bar">
        <span class="batch-count">{{ selectedTableChannels.size }} selected</span>
        <button class="btn btn-sm" @click="toggleSelectedChannelsEnabled(true)" :disabled="!canEdit" title="Enable selected channels">
          Enable
        </button>
        <button class="btn btn-sm" @click="toggleSelectedChannelsEnabled(false)" :disabled="!canEdit" title="Disable selected channels">
          Disable
        </button>
        <button class="btn btn-sm btn-danger" @click="deleteSelectedChannels" :disabled="!canEdit" title="Delete selected channels">
          Delete
        </button>
        <button class="btn btn-sm" @click="selectedTableChannels.clear()">
          Clear Selection
        </button>
      </div>

      <div class="table-container" :class="{ 'with-panel': showConfigPanel }">
        <!-- Wrapper carries the min-width (a plain block honors it correctly and
             still fills the container at width:100%). Putting min-width on the
             <table> itself made Chrome render the table AT that min-width instead
             of stretching to 100%, leaving the big gap on the right. -->
        <div class="table-min-wrap" :style="{ minWidth: tableMinWidth + 'px' }">
        <table class="channel-table">
          <!-- colgroup controls column widths. Resize updates the col[data-col-key]
               element directly, decoupling width from Vue's reactive :style on <th>
               (which previously fought JS-set widths on every re-render). -->
          <colgroup>
            <col data-col-key="select" :style="{ width: '26px' }" />
            <col
              v-for="col in tableColumns"
              :key="col.key"
              :data-col-key="col.key"
              :style="{ width: colWidthFor(col) }"
            />
            <!-- Single actions column: alarm bell, error/warning icons, configure, delete -->
            <col data-col-key="actions" :style="{ width: colWidthStyle('actions', '120px') }" />
          </colgroup>
          <thead>
            <!-- Signal Type Header Row -->
            <tr v-if="!['modbus', 'rest_api', 'opc_ua', 'ethernet_ip'].includes(activeTypeTab)" class="signal-type-row">
              <th :colspan="tableColumns.length + 4" class="signal-type-header">
                {{ activeTypeFullName }}
              </th>
            </tr>
            <tr class="column-headers-row" :class="{ 'has-signal-row': !['modbus', 'rest_api', 'opc_ua', 'ethernet_ip'].includes(activeTypeTab) }">
              <th class="col-select">
                <input
                  type="checkbox"
                  :checked="allVisibleSelected"
                  :indeterminate="someVisibleSelected"
                  @change="toggleSelectAll"
                  title="Select all visible channels"
                />
              </th>
              <th
                v-for="col in tableColumns"
                :key="col.key"
                :data-col-key="col.key"
                :style="`text-align: ${col.key === 'value' ? 'right' : (col.align || 'left')}`"
              >
                {{ col.label }}
                <span class="col-resize-handle" @mousedown="onColResizeStart($event)"></span>
              </th>
              <th class="col-actions" data-col-key="actions" title="Alarm, configuration errors, configure, delete">ACTIONS</th>
            </tr>
          </thead>
          <tbody>
            <tr
              v-for="([name, config], idx) in filteredChannels"
              :key="name"
              :class="['channel-row', getAlarmStatus(name), { selected: selectedChannel === name, disabled: channelEnabled[name] === false, 'batch-selected': selectedTableChannels.has(name), 'even-row': idx % 2 === 1 }]"
              @click="openChannelConfig(name)"
            >
              <td class="col-select" @click.stop>
                <input
                  type="checkbox"
                  :checked="selectedTableChannels.has(name)"
                  @change="toggleChannelSelection(name, $event)"
                />
              </td>
              <td class="col-enable">
                <input
                  type="checkbox"
                  :checked="channelEnabled[name] !== false"
                  :disabled="!isInstantToggleChannel(config) && !canEdit"
                  :title="!isInstantToggleChannel(config) && !canEdit ? 'Enter Edit mode (and stop acquisition) to enable/disable this channel' : 'Enable/disable channel'"
                  @click.stop
                  @change="toggleChannelEnabled(name)"
                />
              </td>
              <td class="col-type">
                <!-- Bidirectional DIO line: DIO marker + DI/DO selector. Changing it
                     moves the channel to the matching DI/DO tab. -->
                <span
                  v-if="config.bidirectional"
                  class="dio-type"
                  :title="canEdit ? 'Bidirectional DIO line — choose input (DI) or output (DO)' : 'Bidirectional DIO line — enter Edit mode to change direction'"
                >
                  <span class="dio-tag">DIO</span>
                  <select
                    class="type-badge dio-select"
                    :class="config.channel_type"
                    :value="config.channel_type"
                    :disabled="!canEdit"
                    @click.stop
                    @change="setDioDirection(name, $event)"
                  >
                    <option value="digital_input">DI</option>
                    <option value="digital_output">DO</option>
                  </select>
                </span>
                <span v-else class="type-badge" :class="config.channel_type">
                  {{ formatChannelType(config.channel_type) }}
                </span>
              </td>
              <!-- TAG - channel identifier (editable) -->
              <td class="col-tag editable-cell" @click.stop>
                <input
                  type="text"
                  :value="tagInputValue(name)"
                  @focus="onTagFocus(name)"
                  @input="onTagInput(name, $event)"
                  @blur="commitTagEdit(name)"
                  @keyup.enter="($event.target as HTMLInputElement).blur()"
                  @keyup.escape="cancelTagEdit(); ($event.target as HTMLInputElement).blur()"
                  class="inline-input tag-input"
                  placeholder="tag_name"
                  :disabled="!canEdit"
                />
                <!-- Invisible sizer: floors the TAG column at the full tag name so
                     the width:100% input can never shrink below the text. Column
                     stays user-resizable (drag wider), but drag stops at the name. -->
                <span class="tag-sizer" aria-hidden="true">{{ name }}</span>
              </td>
              <!-- CHANNEL - physical channel with dropdown when discovery available -->
              <td class="col-channel editable-cell" @click.stop>
                <!-- Modbus: path is fully derived ([device]:[slave]:[FC]:[reg]),
                     so it's shown read-only; edit the parts in the sidebar. -->
                <span
                  v-if="config.channel_type === 'modbus_register' || config.channel_type === 'modbus_coil'"
                  class="modbus-channel-path"
                  :title="modbusPathForChannel(config)"
                >
                  {{ modbusPathForChannel(config) }}
                </span>
                <!-- Hardware channels are a fixed physical address, so this is a
                     type-restricted dropdown (only channels of the same type, from
                     any card) rather than free text. Editable only in Edit mode. -->
                <select
                  v-else
                  :value="config.physical_channel || ''"
                  @change="updateChannelField(name, 'physical_channel', ($event.target as HTMLSelectElement).value)"
                  class="inline-select channel-select"
                  :disabled="!canEdit"
                  :title="`${(physicalChannelOptionsByName[name] || []).length} compatible channels`"
                >
                  <option value="">-- Select Channel --</option>
                  <option
                    v-for="ch in (physicalChannelOptionsByName[name] || [])"
                    :key="ch.value"
                    :value="ch.value"
                    :disabled="ch.inUse"
                    :class="{ 'option-in-use': ch.inUse }"
                  >
                    {{ ch.label }}
                  </option>
                </select>
                <!-- Invisible sizer: forces the CHANNEL column to always be wide
                     enough to show the full selected physical-channel path. A
                     native <select> is width:100% and would otherwise clip to
                     whatever narrow width the column is squeezed to. This span
                     (height:0, hidden) contributes only its width to the column's
                     min-content, so the column can never shrink below the path. -->
                <span
                  v-if="config.channel_type !== 'modbus_register' && config.channel_type !== 'modbus_coil'"
                  class="channel-sizer"
                  aria-hidden="true"
                >{{ channelSelectLabel(name, config) }}</span>
              </td>
              <!-- DESCRIPTION - long text -->
              <td class="col-description editable-cell" @click.stop>
                <input
                  type="text"
                  :value="inlineValue(name, 'description', config.description || '')"
                  @focus="onInlineFocus(name, 'description', config.description || '')"
                  @input="onInlineInput($event)"
                  @blur="onInlineBlurText(name, 'description')"
                  @keyup.enter="($event.target as HTMLInputElement).blur()"
                  class="inline-input description-input"
                  placeholder="Description..."
                  :disabled="!canEdit"
                />
              </td>

              <!-- Type-specific columns with inline editing -->
              <template v-if="activeTypeTab === 'thermocouple'">
                <td class="editable-cell" @click.stop>
                  <select
                    :value="config.thermocouple_type || ''"
                    @change="updateChannelField(name, 'thermocouple_type', ($event.target as HTMLSelectElement).value)"
                    :disabled="!canEdit"
                    :class="{ 'select-error': !config.thermocouple_type }"
                  >
                    <option v-if="!config.thermocouple_type" value="" disabled>-</option>
                    <option v-for="tc in THERMOCOUPLE_TYPES" :key="tc.value" :value="tc.value">{{ tc.value }}</option>
                  </select>
                </td>
                <td class="editable-cell" @click.stop>
                  <select
                    :value="config.cjc_source || ''"
                    @change="updateChannelField(name, 'cjc_source', ($event.target as HTMLSelectElement).value)"
                    :disabled="!canEdit"
                    :class="{ 'select-warning': !config.cjc_source }"
                  >
                    <option v-if="!config.cjc_source" value="" disabled>-</option>
                    <option value="internal">INT</option>
                    <option value="constant">CONST</option>
                    <option value="channel">EXT</option>
                  </select>
                </td>
                <td class="editable-cell" @click.stop>
                  <select
                    :value="canonicalTempUnit(config.unit)"
                    @change="updateChannelField(name, 'units', ($event.target as HTMLSelectElement).value)"
                    :disabled="!canEdit"
                  >
                    <option value="°C">°C</option>
                    <option value="°F">°F</option>
                    <option value="K">K</option>
                  </select>
                </td>
              </template>
              <template v-else-if="activeTypeTab === 'rtd'">
                <td class="editable-cell" @click.stop>
                  <select
                    :value="config.rtd_type || ''"
                    @change="updateChannelField(name, 'rtd_type', ($event.target as HTMLSelectElement).value)"
                    :disabled="!canEdit"
                    :class="{ 'select-error': !config.rtd_type }"
                  >
                    <option v-if="!config.rtd_type" value="" disabled>-</option>
                    <option v-for="rtd in RTD_TYPES" :key="rtd.value" :value="rtd.value">{{ rtd.label }}</option>
                  </select>
                </td>
                <td class="editable-cell" @click.stop>
                  <select
                    :value="config.wiring || '4-wire'"
                    @change="updateChannelField(name, 'wiring', ($event.target as HTMLSelectElement).value)"
                    :disabled="!canEdit"
                  >
                    <option value="2-wire">2-wire</option>
                    <option value="3-wire">3-wire</option>
                    <option value="4-wire">4-wire</option>
                  </select>
                </td>
                <td class="editable-cell" @click.stop>
                  <select
                    :value="canonicalTempUnit(config.unit)"
                    @change="updateChannelField(name, 'units', ($event.target as HTMLSelectElement).value)"
                    :disabled="!canEdit"
                  >
                    <option value="°C">°C</option>
                    <option value="°F">°F</option>
                    <option value="K">K</option>
                  </select>
                </td>
              </template>
              <template v-else-if="activeTypeTab === 'voltage_input'">
                <td class="editable-cell" @click.stop>
                  <select
                    :value="terminalConfigForDisplay(config.channel_type, config.physical_channel, config.terminal_config, channelModuleType(config))"
                    @change="updateChannelField(name, 'terminal_config', ($event.target as HTMLSelectElement).value)"
                    :disabled="!canEdit"
                  >
                    <option v-for="t in getAllowedTerminalConfigs(config.channel_type, config.physical_channel, channelModuleType(config))" :key="t.value" :value="t.value">{{ t.label }}</option>
                  </select>
                </td>
                <td class="editable-cell" @click.stop>
                  <input
                    type="text"
                    :value="inlineValue(name, 'pre_scaled_min', config.pre_scaled_min ?? (typeof config.voltage_range === 'number' ? -Math.abs(config.voltage_range) : -10))"
                    @focus="onInlineFocus(name, 'pre_scaled_min', config.pre_scaled_min ?? (typeof config.voltage_range === 'number' ? -Math.abs(config.voltage_range) : -10))"
                    @input="onInlineInput($event)"
                    @blur="onInlineBlurNumeric(name, 'pre_scaled_min')"
                    class="inline-input narrow"
                    :disabled="!canEdit"
                  />
                </td>
                <td class="editable-cell" @click.stop>
                  <input
                    type="text"
                    :value="inlineValue(name, 'pre_scaled_max', config.pre_scaled_max ?? (config.voltage_range ?? 10))"
                    @focus="onInlineFocus(name, 'pre_scaled_max', config.pre_scaled_max ?? (config.voltage_range ?? 10))"
                    @input="onInlineInput($event)"
                    @blur="onInlineBlurNumeric(name, 'pre_scaled_max')"
                    class="inline-input narrow"
                    :disabled="!canEdit"
                  />
                </td>
                <td class="editable-cell" @click.stop>
                  <input
                    type="text"
                    :value="inlineValue(name, 'scaled_min', config.scaled_min ?? 0)"
                    @focus="onInlineFocus(name, 'scaled_min', config.scaled_min ?? 0)"
                    @input="onInlineInput($event)"
                    @blur="onInlineBlurNumeric(name, 'scaled_min')"
                    class="inline-input narrow"
                    :disabled="!canEdit"
                  />
                </td>
                <td class="editable-cell" @click.stop>
                  <input
                    type="text"
                    :value="inlineValue(name, 'scaled_max', config.scaled_max ?? 100)"
                    @focus="onInlineFocus(name, 'scaled_max', config.scaled_max ?? 100)"
                    @input="onInlineInput($event)"
                    @blur="onInlineBlurNumeric(name, 'scaled_max')"
                    class="inline-input narrow"
                    :disabled="!canEdit"
                  />
                </td>
                <td class="editable-cell" @click.stop>
                  <input
                    type="text"
                    :value="inlineValue(name, 'unit', config.unit || '')"
                    @focus="onInlineFocus(name, 'unit', config.unit || '')"
                    @input="onInlineInput($event)"
                    @blur="onInlineBlurText(name, 'unit')"
                    class="inline-input"
                    :disabled="!canEdit"
                    placeholder="unit"
                  />
                </td>
                <td class="col-value" :class="getAlarmStatus(name)">
                  <span class="value">{{ getCurrentValue(name) }}</span>
                </td>
              </template>
              <template v-else-if="activeTypeTab === 'current_input'">
                <!-- No TERM cell: current modules are RSE-only in DAQmx and not
                     user-configurable (see tableColumns). -->
                <td class="editable-cell" @click.stop>
                  <input
                    type="text"
                    :value="inlineValue(name, 'pre_scaled_min', currentRawMin(config))"
                    @focus="onInlineFocus(name, 'pre_scaled_min', currentRawMin(config))"
                    @input="onInlineInput($event)"
                    @blur="onInlineBlurNumeric(name, 'pre_scaled_min')"
                    class="inline-input narrow"
                    :disabled="!canEdit"
                  />
                </td>
                <td class="editable-cell" @click.stop>
                  <input
                    type="text"
                    :value="inlineValue(name, 'pre_scaled_max', currentRawMax(config))"
                    @focus="onInlineFocus(name, 'pre_scaled_max', currentRawMax(config))"
                    @input="onInlineInput($event)"
                    @blur="onInlineBlurNumeric(name, 'pre_scaled_max')"
                    class="inline-input narrow"
                    :disabled="!canEdit"
                  />
                </td>
                <!-- Scaled Min/Max = the 4-20mA engineering range (eng_units),
                     the SAME fields as the side panel's 4-20mA Scaling. When no
                     scaling is set it mirrors the RAW range (passthrough). Falls
                     back to legacy scaled_min/max for older map-scaled channels. -->
                <td class="editable-cell" @click.stop>
                  <input
                    type="text"
                    :value="inlineValue(name, 'eng_units_min', currentScaledMin(config))"
                    @focus="onInlineFocus(name, 'eng_units_min', currentScaledMin(config))"
                    @input="onInlineInput($event)"
                    @blur="onCurrentScaledBlur(name, 'min')"
                    class="inline-input narrow"
                    :disabled="!canEdit"
                  />
                </td>
                <td class="editable-cell" @click.stop>
                  <input
                    type="text"
                    :value="inlineValue(name, 'eng_units_max', currentScaledMax(config))"
                    @focus="onInlineFocus(name, 'eng_units_max', currentScaledMax(config))"
                    @input="onInlineInput($event)"
                    @blur="onCurrentScaledBlur(name, 'max')"
                    class="inline-input narrow"
                    :disabled="!canEdit"
                  />
                </td>
                <td class="editable-cell" @click.stop>
                  <input
                    type="text"
                    :value="inlineValue(name, 'unit', config.unit || '')"
                    @focus="onInlineFocus(name, 'unit', config.unit || '')"
                    @input="onInlineInput($event)"
                    @blur="onInlineBlurText(name, 'unit')"
                    class="inline-input"
                    :disabled="!canEdit"
                    placeholder="unit"
                  />
                </td>
                <td class="col-value" :class="getAlarmStatus(name)">
                  <span class="value">{{ getCurrentValue(name) }}</span>
                </td>
              </template>
              <template v-else-if="activeTypeTab === 'strain'">
                <td class="editable-cell" @click.stop>
                  <select
                    :value="config.bridge_config || 'full'"
                    @change="updateChannelField(name, 'bridge_config', ($event.target as HTMLSelectElement).value)"
                    :disabled="!canEdit"
                  >
                    <option v-for="b in BRIDGE_CONFIGS" :key="b.value" :value="b.value">{{ b.label }}</option>
                  </select>
                </td>
                <td class="editable-cell" @click.stop>
                  <input
                    type="number"
                    :value="config.gage_factor ?? 2.0"
                    @change="updateChannelField(name, 'gage_factor', parseFloat(($event.target as HTMLInputElement).value))"
                    class="inline-input"
                    step="0.01"
                    :disabled="!canEdit"
                  />
                </td>
                <td class="editable-cell" @click.stop>
                  <input
                    type="number"
                    :value="config.excitation_voltage ?? 2.5"
                    @change="updateChannelField(name, 'excitation_voltage', parseFloat(($event.target as HTMLInputElement).value))"
                    class="inline-input"
                    step="0.1"
                    :disabled="!canEdit"
                  />V
                </td>
                <td class="col-value" :class="getAlarmStatus(name)">
                  <span class="value">{{ getCurrentValue(name) }}</span>
                </td>
              </template>
              <template v-else-if="activeTypeTab === 'iepe'">
                <td class="editable-cell" @click.stop>
                  <select
                    :value="terminalConfigForDisplay(config.channel_type, config.physical_channel, config.terminal_config, channelModuleType(config))"
                    @change="updateChannelField(name, 'terminal_config', ($event.target as HTMLSelectElement).value)"
                    :disabled="!canEdit"
                  >
                    <option v-for="t in getAllowedTerminalConfigs(config.channel_type, config.physical_channel, channelModuleType(config))" :key="t.value" :value="t.value">{{ t.label }}</option>
                  </select>
                </td>
                <td class="editable-cell" @click.stop>
                  <select
                    :value="config.coupling || 'AC'"
                    @change="updateChannelField(name, 'coupling', ($event.target as HTMLSelectElement).value)"
                    :disabled="!canEdit"
                  >
                    <option value="AC">AC</option>
                    <option value="DC">DC</option>
                  </select>
                </td>
                <td class="editable-cell" @click.stop>
                  <input
                    type="number"
                    :value="config.sensitivity ?? 100"
                    @change="updateChannelField(name, 'sensitivity', parseFloat(($event.target as HTMLInputElement).value))"
                    class="inline-input"
                    step="1"
                    :disabled="!canEdit"
                  />
                </td>
                <td class="editable-cell" @click.stop>
                  <input
                    type="text"
                    :value="config.unit || 'g'"
                    @change="updateChannelField(name, 'units', ($event.target as HTMLInputElement).value)"
                    class="inline-input"
                    :disabled="!canEdit"
                  />
                </td>
                <td class="col-value" :class="getAlarmStatus(name)">
                  <span class="value">{{ getCurrentValue(name) }}</span>
                </td>
              </template>
              <template v-else-if="activeTypeTab === 'counter'">
                <!-- TERM — CI channel terminal configuration. NI 9361 etc.
                     accept RSE (single-ended) or DIFF (differential). -->
                <td class="editable-cell" @click.stop>
                  <select
                    :value="config.terminal_config || 'rse'"
                    @change="updateChannelField(name, 'terminal_config', ($event.target as HTMLSelectElement).value)"
                    :disabled="!canEdit"
                    title="Input terminal configuration"
                  >
                    <option value="rse">RSE</option>
                    <option value="differential">DIFF</option>
                  </select>
                </td>
                <td class="editable-cell" @click.stop>
                  <select
                    :value="config.counter_mode || 'count'"
                    @change="updateChannelField(name, 'counter_mode', ($event.target as HTMLSelectElement).value)"
                    :disabled="!canEdit"
                  >
                    <option value="count">Count (Edges)</option>
                    <option value="frequency">Frequency</option>
                    <option value="period">Period</option>
                  </select>
                </td>
                <td class="editable-cell" @click.stop>
                  <select
                    :value="config.counter_edge || config.edge || 'rising'"
                    @change="updateChannelField(name, 'counter_edge', ($event.target as HTMLSelectElement).value)"
                    :disabled="!canEdit"
                  >
                    <option value="rising">Rising</option>
                    <option value="falling">Falling</option>
                  </select>
                </td>
                <td class="editable-cell" @click.stop>
                  <input
                    type="number"
                    :value="inlineValue(name, 'pulses_per_unit', config.pulses_per_unit ?? 1.0)"
                    @focus="onInlineFocus(name, 'pulses_per_unit', config.pulses_per_unit ?? 1.0)"
                    @input="onInlineInput($event)"
                    @blur="onInlineBlurNumeric(name, 'pulses_per_unit')"
                    @keyup.enter="($event.target as HTMLInputElement).blur()"
                    class="inline-input"
                    placeholder="1.0"
                    step="0.1"
                    min="0.001"
                    :disabled="!canEdit"
                    title="Pulses per engineering unit (e.g. 100 pulses = 1 gallon)"
                  />
                </td>
                <td class="editable-cell" @click.stop>
                  <input
                    type="number"
                    :value="inlineValue(name, 'counter_min_freq', config.counter_min_freq ?? 0.1)"
                    @focus="onInlineFocus(name, 'counter_min_freq', config.counter_min_freq ?? 0.1)"
                    @input="onInlineInput($event)"
                    @blur="onInlineBlurNumeric(name, 'counter_min_freq')"
                    @keyup.enter="($event.target as HTMLInputElement).blur()"
                    class="inline-input"
                    placeholder="0.1"
                    step="0.1"
                    min="0"
                    :disabled="!canEdit || (config.counter_mode || 'count') === 'count'"
                    :title="(config.counter_mode || 'count') === 'count' ? 'Not used in count mode' : 'Minimum expected frequency (Hz)'"
                  />
                </td>
                <td class="editable-cell" @click.stop>
                  <input
                    type="number"
                    :value="inlineValue(name, 'counter_max_freq', config.counter_max_freq ?? 1000)"
                    @focus="onInlineFocus(name, 'counter_max_freq', config.counter_max_freq ?? 1000)"
                    @input="onInlineInput($event)"
                    @blur="onInlineBlurNumeric(name, 'counter_max_freq')"
                    @keyup.enter="($event.target as HTMLInputElement).blur()"
                    class="inline-input"
                    placeholder="1000"
                    step="1"
                    min="0"
                    :disabled="!canEdit || (config.counter_mode || 'count') === 'count'"
                    :title="(config.counter_mode || 'count') === 'count' ? 'Not used in count mode' : 'Maximum expected frequency (Hz)'"
                  />
                </td>
                <!-- PULLUP — checkbox, enables the module's internal pull-up resistor for
                     open-collector / open-drain sensors (e.g., NI 9361). -->
                <td class="editable-cell" @click.stop style="text-align: center;">
                  <input
                    type="checkbox"
                    :checked="!!config.pullup_enabled"
                    @change="updateChannelField(name, 'pullup_enabled', ($event.target as HTMLInputElement).checked)"
                    :disabled="!canEdit"
                    title="Enable internal pull-up resistor (for open-collector inputs)"
                  />
                </td>
                <!-- THRESHOLD — comparator voltage that decides logic-high vs logic-low
                     on the counter input. NI 9361 supports 1.0–4.0 V. -->
                <td class="editable-cell" @click.stop>
                  <input
                    type="number"
                    :value="inlineValue(name, 'voltage_threshold', config.voltage_threshold ?? 1.5)"
                    @focus="onInlineFocus(name, 'voltage_threshold', config.voltage_threshold ?? 1.5)"
                    @input="onInlineInput($event)"
                    @blur="onInlineBlurNumeric(name, 'voltage_threshold')"
                    @keyup.enter="($event.target as HTMLInputElement).blur()"
                    class="inline-input"
                    placeholder="1.5"
                    step="0.1"
                    min="1.0"
                    max="4.0"
                    :disabled="!canEdit"
                    title="Logic-high threshold voltage (1.0–4.0 V, clamped on save). Below = LOW, above = HIGH."
                  />
                </td>
              </template>
              <template v-else-if="activeTypeTab === 'pulse_output'">
                <td class="editable-cell" @click.stop>
                  <input
                    type="number"
                    :value="config.pulse_frequency || 1000"
                    @change="updateChannelField(name, 'pulse_frequency', parseFloat(($event.target as HTMLInputElement).value) || 1000)"
                    class="inline-input"
                    placeholder="1000"
                    step="1"
                    min="0.1"
                    :disabled="!canEdit"
                  />
                </td>
                <td class="editable-cell" @click.stop>
                  <input
                    type="number"
                    :value="config.pulse_duty_cycle || 50"
                    @change="updateChannelField(name, 'pulse_duty_cycle', parseFloat(($event.target as HTMLInputElement).value) || 50)"
                    class="inline-input"
                    placeholder="50"
                    step="1"
                    min="0"
                    max="100"
                    :disabled="!canEdit"
                  />
                </td>
                <td class="editable-cell" @click.stop>
                  <select
                    :value="config.pulse_idle_state || 'LOW'"
                    @change="updateChannelField(name, 'pulse_idle_state', ($event.target as HTMLSelectElement).value)"
                    :disabled="!canEdit"
                  >
                    <option value="LOW">LOW</option>
                    <option value="HIGH">HIGH</option>
                  </select>
                </td>
              </template>
              <template v-else-if="activeTypeTab === 'resistance'">
                <td class="editable-cell" @click.stop>
                  <select
                    :value="config.wiring || '4-wire'"
                    @change="updateChannelField(name, 'wiring', ($event.target as HTMLSelectElement).value)"
                    :disabled="!canEdit"
                  >
                    <option value="2-wire">2-wire</option>
                    <option value="3-wire">3-wire</option>
                    <option value="4-wire">4-wire</option>
                  </select>
                </td>
                <td class="editable-cell" @click.stop>
                  <select
                    :value="config.resistance_range || '1000'"
                    @change="updateChannelField(name, 'resistance_range', ($event.target as HTMLSelectElement).value)"
                    :disabled="!canEdit"
                  >
                    <option value="100">100Ω</option>
                    <option value="1000">1kΩ</option>
                    <option value="10000">10kΩ</option>
                    <option value="100000">100kΩ</option>
                  </select>
                </td>
              </template>
              <template v-else-if="activeTypeTab === 'digital_input' || activeTypeTab === 'digital_output'">
                <td class="editable-cell" @click.stop>
                  <select
                    :value="config.logic_level || '24V'"
                    @change="updateChannelField(name, 'logic_level', ($event.target as HTMLSelectElement).value)"
                    :disabled="!canEdit"
                  >
                    <option value="5V">5V TTL</option>
                    <option value="24V">24V</option>
                  </select>
                </td>
                <td class="editable-cell" @click.stop>
                  <input
                    type="checkbox"
                    :checked="config.invert === true"
                    @change="updateChannelField(name, 'invert', ($event.target as HTMLInputElement).checked)"
                    :disabled="!canEdit"
                  />
                </td>
              </template>
              <template v-else-if="activeTypeTab === 'voltage_output'">
                <td class="editable-cell" @click.stop>
                  <input
                    type="text"
                    :value="inlineValue(name, 'pre_scaled_min', config.pre_scaled_min ?? 0)"
                    @focus="onInlineFocus(name, 'pre_scaled_min', config.pre_scaled_min ?? 0)"
                    @input="onInlineInput($event)"
                    @blur="onInlineBlurNumeric(name, 'pre_scaled_min')"
                    class="inline-input narrow"
                    :disabled="!canEdit"
                  />
                </td>
                <td class="editable-cell" @click.stop>
                  <input
                    type="text"
                    :value="inlineValue(name, 'pre_scaled_max', config.pre_scaled_max ?? 10)"
                    @focus="onInlineFocus(name, 'pre_scaled_max', config.pre_scaled_max ?? 10)"
                    @input="onInlineInput($event)"
                    @blur="onInlineBlurNumeric(name, 'pre_scaled_max')"
                    class="inline-input narrow"
                    :disabled="!canEdit"
                  />
                </td>
                <td class="editable-cell" @click.stop>
                  <input
                    type="text"
                    :value="inlineValue(name, 'scaled_min', config.scaled_min ?? 0)"
                    @focus="onInlineFocus(name, 'scaled_min', config.scaled_min ?? 0)"
                    @input="onInlineInput($event)"
                    @blur="onInlineBlurNumeric(name, 'scaled_min')"
                    class="inline-input narrow"
                    :disabled="!canEdit"
                  />
                </td>
                <td class="editable-cell" @click.stop>
                  <input
                    type="text"
                    :value="inlineValue(name, 'scaled_max', config.scaled_max ?? 100)"
                    @focus="onInlineFocus(name, 'scaled_max', config.scaled_max ?? 100)"
                    @input="onInlineInput($event)"
                    @blur="onInlineBlurNumeric(name, 'scaled_max')"
                    class="inline-input narrow"
                    :disabled="!canEdit"
                  />
                </td>
                <td class="editable-cell" @click.stop>
                  <input
                    type="text"
                    :value="inlineValue(name, 'unit', config.unit || '')"
                    @focus="onInlineFocus(name, 'unit', config.unit || '')"
                    @input="onInlineInput($event)"
                    @blur="onInlineBlurText(name, 'unit')"
                    class="inline-input"
                    :disabled="!canEdit"
                    placeholder="unit"
                  />
                </td>
                <td class="editable-cell" @click.stop>
                  <input
                    type="number"
                    step="0.01"
                    :value="inlineValue(name, 'output_setpoint', config.output_setpoint ?? 0)"
                    @focus="onInlineFocus(name, 'output_setpoint', config.output_setpoint ?? 0)"
                    @input="onInlineInput($event)"
                    @blur="onInlineBlurOutputSetpoint(name)"
                    @keydown.enter="($event.target as HTMLInputElement).blur()"
                    class="inline-input narrow"
                    :disabled="!canSetOutput"
                    :title="`Write value to ${name} (range: ±${config.voltage_range ?? 10}V). Saved as startup setpoint and pushed live when running.`"
                  />
                </td>
                <td class="col-value" :class="getAlarmStatus(name)">
                  <span class="value">{{ getCurrentValue(name) }}</span>
                </td>
              </template>
              <template v-else-if="activeTypeTab === 'current_output'">
                <td class="editable-cell" @click.stop>
                  <input
                    type="text"
                    :value="inlineValue(name, 'pre_scaled_min', config.pre_scaled_min ?? (config.ao_range === '4-20mA' ? 4 : 0))"
                    @focus="onInlineFocus(name, 'pre_scaled_min', config.pre_scaled_min ?? (config.ao_range === '4-20mA' ? 4 : 0))"
                    @input="onInlineInput($event)"
                    @blur="onInlineBlurNumeric(name, 'pre_scaled_min')"
                    class="inline-input narrow"
                    :disabled="!canEdit"
                  />
                </td>
                <td class="editable-cell" @click.stop>
                  <input
                    type="text"
                    :value="inlineValue(name, 'pre_scaled_max', config.pre_scaled_max ?? 20)"
                    @focus="onInlineFocus(name, 'pre_scaled_max', config.pre_scaled_max ?? 20)"
                    @input="onInlineInput($event)"
                    @blur="onInlineBlurNumeric(name, 'pre_scaled_max')"
                    class="inline-input narrow"
                    :disabled="!canEdit"
                  />
                </td>
                <!-- Scaled Min/Max — universal fields, same as all analog types -->
                <td class="editable-cell" @click.stop>
                  <input
                    type="text"
                    :value="inlineValue(name, 'scaled_min', config.scaled_min ?? 0)"
                    @focus="onInlineFocus(name, 'scaled_min', config.scaled_min ?? 0)"
                    @input="onInlineInput($event)"
                    @blur="onInlineBlurNumeric(name, 'scaled_min')"
                    class="inline-input narrow"
                    :disabled="!canEdit"
                  />
                </td>
                <td class="editable-cell" @click.stop>
                  <input
                    type="text"
                    :value="inlineValue(name, 'scaled_max', config.scaled_max ?? 100)"
                    @focus="onInlineFocus(name, 'scaled_max', config.scaled_max ?? 100)"
                    @input="onInlineInput($event)"
                    @blur="onInlineBlurNumeric(name, 'scaled_max')"
                    class="inline-input narrow"
                    :disabled="!canEdit"
                  />
                </td>
                <td class="editable-cell" @click.stop>
                  <input
                    type="text"
                    :value="inlineValue(name, 'unit', config.unit || '')"
                    @focus="onInlineFocus(name, 'unit', config.unit || '')"
                    @input="onInlineInput($event)"
                    @blur="onInlineBlurText(name, 'unit')"
                    class="inline-input"
                    :disabled="!canEdit"
                    placeholder="unit"
                  />
                </td>
                <td class="editable-cell" @click.stop>
                  <input
                    type="number"
                    min="0"
                    :max="config.current_range_ma ?? 20"
                    step="0.01"
                    :value="inlineValue(name, 'output_setpoint', config.output_setpoint ?? 0)"
                    @focus="onInlineFocus(name, 'output_setpoint', config.output_setpoint ?? 0)"
                    @input="onInlineInput($event)"
                    @blur="onInlineBlurOutputSetpoint(name)"
                    @keydown.enter="($event.target as HTMLInputElement).blur()"
                    class="inline-input narrow"
                    :disabled="!canSetOutput"
                    :title="`Write value to ${name} (range: 0–${config.current_range_ma ?? 20} mA). Saved as startup setpoint and pushed live when running.`"
                  />
                </td>
                <td class="col-value" :class="getAlarmStatus(name)">
                  <span class="value">{{ getCurrentValue(name) }}</span>
                </td>
              </template>
              <template v-else-if="activeTypeTab === 'analog_output'">
                <!-- Fallback for generic analog output -->
                <td class="editable-cell" @click.stop>
                  <input
                    type="text"
                    :value="inlineValue(name, 'pre_scaled_min', config.pre_scaled_min ?? 0)"
                    @focus="onInlineFocus(name, 'pre_scaled_min', config.pre_scaled_min ?? 0)"
                    @input="onInlineInput($event)"
                    @blur="onInlineBlurNumeric(name, 'pre_scaled_min')"
                    class="inline-input narrow"
                    :disabled="!canEdit"
                  />
                </td>
                <td class="editable-cell" @click.stop>
                  <input
                    type="text"
                    :value="inlineValue(name, 'pre_scaled_max', config.pre_scaled_max ?? 10)"
                    @focus="onInlineFocus(name, 'pre_scaled_max', config.pre_scaled_max ?? 10)"
                    @input="onInlineInput($event)"
                    @blur="onInlineBlurNumeric(name, 'pre_scaled_max')"
                    class="inline-input narrow"
                    :disabled="!canEdit"
                  />
                </td>
                <td class="editable-cell" @click.stop>
                  <input
                    type="text"
                    :value="inlineValue(name, 'scaled_min', config.scaled_min ?? 0)"
                    @focus="onInlineFocus(name, 'scaled_min', config.scaled_min ?? 0)"
                    @input="onInlineInput($event)"
                    @blur="onInlineBlurNumeric(name, 'scaled_min')"
                    class="inline-input narrow"
                    :disabled="!canEdit"
                  />
                </td>
                <td class="editable-cell" @click.stop>
                  <input
                    type="text"
                    :value="inlineValue(name, 'scaled_max', config.scaled_max ?? 100)"
                    @focus="onInlineFocus(name, 'scaled_max', config.scaled_max ?? 100)"
                    @input="onInlineInput($event)"
                    @blur="onInlineBlurNumeric(name, 'scaled_max')"
                    class="inline-input narrow"
                    :disabled="!canEdit"
                  />
                </td>
                <td class="editable-cell" @click.stop>
                  <input
                    type="text"
                    :value="inlineValue(name, 'unit', config.unit || '')"
                    @focus="onInlineFocus(name, 'unit', config.unit || '')"
                    @input="onInlineInput($event)"
                    @blur="onInlineBlurText(name, 'unit')"
                    class="inline-input"
                    :disabled="!canEdit"
                    placeholder="unit"
                  />
                </td>
                <td class="col-value" :class="getAlarmStatus(name)">
                  <span class="value">{{ getCurrentValue(name) }}</span>
                </td>
              </template>
              <!-- Modbus: just UNITS (no MIN/MAX — meaningless for register/coil values) -->
              <template v-else-if="activeTypeTab === 'modbus'">
                <td class="editable-cell col-numeric" @click.stop>
                  <input
                    type="text"
                    :value="formatUnitSymbol(config.unit) || '-'"
                    @change="updateChannelField(name, 'units', ($event.target as HTMLInputElement).value)"
                    class="inline-input"
                    :disabled="!canEdit"
                  />
                </td>
              </template>
              <template v-else>
                <td class="editable-cell col-numeric" @click.stop>
                  <input
                    type="text"
                    :value="formatUnitSymbol(config.unit) || '-'"
                    @change="updateChannelField(name, 'units', ($event.target as HTMLInputElement).value)"
                    class="inline-input"
                    :disabled="!canEdit"
                  />
                </td>
                <td class="col-numeric" :class="{ 'limit-error': config.low_limit != null && config.high_limit != null && Number(config.low_limit) > Number(config.high_limit) }" :title="config.low_limit != null && config.high_limit != null && Number(config.low_limit) > Number(config.high_limit) ? 'Low limit is greater than high limit' : ''">{{ config.low_limit ?? '-' }}</td>
                <!-- Counters have no meaningful upper limit (32-bit rollover ceiling is noise), so blank MAX for them -->
                <td class="col-numeric" :class="{ 'limit-error': config.low_limit != null && config.high_limit != null && Number(config.low_limit) > Number(config.high_limit) }" :title="config.low_limit != null && config.high_limit != null && Number(config.low_limit) > Number(config.high_limit) ? 'High limit is less than low limit' : ''">{{ ['counter', 'counter_input'].includes(config.channel_type) ? '-' : (config.high_limit ?? '-') }}</td>
              </template>

              <!-- Value column - only for tabs that don't have built-in value display -->
              <td
                v-if="!['voltage_input', 'current_input', 'voltage_output', 'current_output', 'analog_output'].includes(activeTypeTab)"
                class="col-value"
                :class="[getAlarmStatus(name), { 'col-value-digital': config.channel_type === 'digital_input' || config.channel_type === 'digital_output' }]"
              >
                <!-- Modbus write channels (FC6): inline write value + (one-time) send button -->
                <template v-if="config.modbus_write_mode === 'continuous' || config.modbus_write_mode === 'onetime'">
                  <!-- Modbus write value + one-time trigger are operational
                       controls: always editable/pressable, independent of Edit
                       mode and acquisition state. -->
                  <input
                    type="number"
                    step="any"
                    :value="inlineValue(name, 'output_setpoint', config.output_setpoint ?? 0)"
                    @focus="onInlineFocus(name, 'output_setpoint', config.output_setpoint ?? 0)"
                    @input="onInlineInput($event)"
                    @blur="onModbusWriteValueBlur(name)"
                    @keyup.enter="($event.target as HTMLInputElement).blur()"
                    @click.stop
                    class="inline-input modbus-write-value"
                    title="Value to write to the register"
                  />
                  <button
                    v-if="config.modbus_write_mode === 'onetime'"
                    class="trigger-btn"
                    @click.stop="triggerModbusWrite(name)"
                    :title="`Write ${config.output_setpoint ?? 0} to ${name} once`"
                  >
                    <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                      <line x1="22" y1="2" x2="11" y2="13"/><polygon points="22 2 15 22 11 13 2 9 22 2"/>
                    </svg>
                  </button>
                </template>
                <template v-else-if="config.channel_type === 'digital_input' || config.channel_type === 'digital_output'">
                  <!-- Digital output: light-bulb toggle. Bypasses Edit mode and
                       fires immediately via setOutput — operational control. -->
                  <button
                    v-if="config.channel_type === 'digital_output'"
                    class="do-toggle-btn"
                    :class="{ on: store.values[name]?.value }"
                    @click.stop="toggleDigitalOutput(name)"
                    :disabled="!store.isAcquiring"
                    :title="!store.isAcquiring
                      ? 'Start acquisition to control this output'
                      : (store.values[name]?.value ? `${name} is ON — click to turn OFF` : `${name} is OFF — click to turn ON`)"
                  >
                    <svg width="16" height="16" viewBox="0 0 24 24" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" fill="none">
                      <path d="M9 18h6M10 22h4M12 3a6 6 0 0 0-4 10.5c.5.7 1 1.5 1 2.5v2h6v-2c0-1 .5-1.8 1-2.5A6 6 0 0 0 12 3z"/>
                    </svg>
                  </button>
                  <span class="digital-state" :class="{ on: store.values[name]?.value }">
                    {{ store.values[name]?.value ? 'ON' : 'OFF' }}
                  </span>
                </template>
                <template v-else-if="config.channel_type === 'voltage_output' || config.channel_type === 'current_output' || config.channel_type === 'analog_output'">
                  <!-- Analog output: inline setpoint, operational. Editable during
                       acquisition (only gated by edit-permission, not edit-mode),
                       writes output_setpoint + pushes live via setOutput on blur.
                       step="0.01" — fine decimal increments via the spinner. -->
                  <input
                    type="number"
                    step="0.01"
                    :value="inlineValue(name, 'output_setpoint', outputCellValue(name, config))"
                    @focus="onInlineFocus(name, 'output_setpoint', outputCellValue(name, config))"
                    @input="onInlineInput($event)"
                    @blur="onInlineBlurOutputSetpoint(name)"
                    @keydown.enter="($event.target as HTMLInputElement).blur()"
                    @click.stop
                    class="inline-input narrow ao-row-output"
                    :disabled="!canSetOutput"
                    :title="`Write value to ${name}`"
                  />
                  <span class="unit">{{ config.unit }}</span>
                </template>
                <template v-else>
                  <span class="value">{{ getCurrentValue(name) }}</span>
                  <span class="unit">{{ formatUnitSymbol(config.unit) }}</span>
                </template>
              </td>

              <!-- Reset button for counter channels -->
              <td v-if="activeTypeTab === 'counter'" class="col-reset">
                <button
                  class="reset-btn"
                  @click.stop="resetCounter(name)"
                  title="Reset counter to zero"
                  :disabled="!store.isConnected"
                >
                  <svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                    <path d="M3 12a9 9 0 1 0 9-9 9.75 9.75 0 0 0-6.74 2.74L3 8"/>
                    <path d="M3 3v5h5"/>
                  </svg>
                  0
                </button>
              </td>

              <!-- Actions: alarm bell, config error/warning icons, configure, delete -->
              <td class="col-actions" @click.stop>
                <div class="row-actions">
                <button
                  class="alarm-btn"
                  :class="getAlarmButtonClass(name, config)"
                  @click="openAlarmConfig(name)"
                  :title="getAlarmTooltip(name, config)"
                >
                  <!-- Bell icon -->
                  <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                    <path d="M18 8A6 6 0 0 0 6 8c0 7-3 9-3 9h18s-3-2-3-9"/>
                    <path d="M13.73 21a2 2 0 0 1-3.46 0"/>
                  </svg>
                  <span v-if="config.alarm_enabled" class="alarm-indicator"></span>
                </button>

                <span
                  v-if="getChannelErrors(name, config).length > 0"
                  class="status-indicator-icon error-icon"
                  :title="getChannelErrors(name, config).join('\n')"
                >
                  <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                    <circle cx="12" cy="12" r="10"/>
                    <line x1="12" y1="8" x2="12" y2="12"/>
                    <line x1="12" y1="16" x2="12.01" y2="16"/>
                  </svg>
                </span>
                <span
                  v-if="getChannelWarnings(name, config).length > 0"
                  class="status-indicator-icon warning-icon"
                  :title="getChannelWarnings(name, config).join('\n')"
                >
                  <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                    <path d="M10.29 3.86L1.82 18a2 2 0 001.71 3h16.94a2 2 0 001.71-3L13.71 3.86a2 2 0 00-3.42 0z"/>
                    <line x1="12" y1="9" x2="12" y2="13"/>
                    <line x1="12" y1="17" x2="12.01" y2="17"/>
                  </svg>
                </span>

                <button class="config-btn" @click.stop="openChannelConfig(name)" title="Configure">
                  <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                    <circle cx="12" cy="12" r="3"/>
                    <path d="M12 1v4M12 19v4M4.22 4.22l2.83 2.83M16.95 16.95l2.83 2.83M1 12h4M19 12h4M4.22 19.78l2.83-2.83M16.95 7.05l2.83-2.83"/>
                  </svg>
                </button>
                <button class="delete-btn" @click="deleteChannel(name, $event)" title="Delete">
                  <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                    <polyline points="3 6 5 6 21 6"/>
                    <path d="M19 6v14a2 2 0 0 1-2 2H7a2 2 0 0 1-2-2V6m3 0V4a2 2 0 0 1 2-2h4a2 2 0 0 1 2 2v2"/>
                  </svg>
                </button>
                </div>
              </td>
            </tr>
            <tr v-if="filteredChannels.length === 0" class="empty-row">
              <td :colspan="tableColumns.length + 2">
                <div class="empty-state">
                  <p v-if="searchQuery">No channels matching "{{ searchQuery }}"</p>
                  <p v-else>No channels configured</p>
                </div>
              </td>
            </tr>
            <!-- Add Channel Row (hidden on ALL tab) -->
            <tr
              v-if="activeTypeTab !== 'all'"
              class="add-channel-row"
              @click="openAddChannelModal"
            >
              <td :colspan="tableColumns.length + 4">
                <div class="add-channel-cell">
                  <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                    <line x1="12" y1="5" x2="12" y2="19"/><line x1="5" y1="12" x2="19" y2="12"/>
                  </svg>
                  <span>Add Channel...</span>
                </div>
              </td>
            </tr>
            <!-- Hint row on ALL tab -->
            <tr v-else class="add-channel-hint-row">
              <td :colspan="tableColumns.length + 4">
                <div class="add-channel-hint">
                  Select a channel type tab (TC, V-IN, DO, etc.) to add channels
                </div>
              </td>
            </tr>
          </tbody>
        </table>
        </div><!-- /.table-min-wrap -->
      </div>

      <!-- Configuration Panel (Sidebar). Only reserve its 380px slot when it
           actually has a channel to show — an empty panel must not steal width
           from the table. -->
      <div class="config-panel" :class="{ visible: showConfigPanel && !!editingConfig }">
        <template v-if="editingConfig">
          <div class="panel-header">
            <h3>{{ editingConfig.name }}</h3>
            <button class="close-btn" @click="closeConfigPanel">
              <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/>
              </svg>
            </button>
          </div>

          <div class="panel-content">
            <!-- Common Settings -->
            <div class="config-section">
              <h4>General</h4>
              <div class="form-row">
                <label>Channel Name</label>
                <input type="text" v-model="editingConfig.newName" />
                <span class="form-hint">Changing this will rename the channel</span>
              </div>
              <!-- Modbus channels bind to a device + derive their path; NI channels use a DAQmx address -->
              <template v-if="editingModbus">
                <div class="form-row">
                  <label>Modbus Device</label>
                  <select v-model="editingConfig.config.module">
                    <option v-if="modbusDevices.length === 0" value="" disabled>Add a device first</option>
                    <option v-else value="" disabled>-- Select device --</option>
                    <option v-for="dev in modbusDevices" :key="dev.name" :value="dev.name">{{ dev.label }}</option>
                  </select>
                  <span class="form-hint">The Modbus device this channel reads/writes</span>
                </div>
                <div class="form-row">
                  <label>Function Code</label>
                  <select v-model="editingModbusFc">
                    <option v-for="opt in MODBUS_FC_OPTIONS" :key="opt.value" :value="opt.value">{{ opt.label }}</option>
                  </select>
                  <span class="form-hint">Read vs write & register vs coil</span>
                </div>
                <div class="form-row" v-if="editingModbusIsWrite">
                  <label>Write Mode</label>
                  <select v-model="editingConfig.config.modbus_write_mode">
                    <option value="continuous">Continuous Write</option>
                    <option value="onetime">One-Time Trigger</option>
                  </select>
                  <span class="form-hint">Continuous re-asserts each scan; one-time writes only on trigger</span>
                </div>
                <div class="form-row">
                  <label>Channel Path</label>
                  <input type="text" :value="editingModbusPath" readonly class="readonly-input" />
                  <span class="form-hint">[device]:[slave]:[FC]:[register] — derived, read-only</span>
                </div>
              </template>
              <div class="form-row" v-else>
                <label>Physical Channel</label>
                <!-- Same type-restricted dropdown as the row's CHANNEL cell, bound
                     to the same stored value so the two stay in sync. Real hardware
                     address — only same-type channels, only editable in Edit mode. -->
                <select
                  :value="store.channels[editingConfig.name]?.physical_channel || ''"
                  @change="updateChannelField(editingConfig.name, 'physical_channel', ($event.target as HTMLSelectElement).value)"
                  :disabled="!canEdit"
                >
                  <option value="">-- Select Channel --</option>
                  <option
                    v-for="ch in (physicalChannelOptionsByName[editingConfig.name] || getAvailablePhysicalChannelsForType(editingConfig.config))"
                    :key="ch.value"
                    :value="ch.value"
                    :disabled="ch.inUse"
                    :class="{ 'option-in-use': ch.inUse }"
                  >
                    {{ ch.label }}
                  </option>
                </select>
                <span class="form-hint">NI-DAQmx hardware address — same-type channels only</span>
              </div>
              <!-- Bidirectional DIO line: same selector as the row's type cell -->
              <div class="form-row" v-if="!editingModbus && store.channels[editingConfig.name]?.bidirectional">
                <label>Direction <span class="dio-tag">DIO</span></label>
                <select
                  :value="store.channels[editingConfig.name]?.channel_type"
                  :disabled="!canEdit"
                  @change="setDioDirection(editingConfig.name, $event)"
                >
                  <option value="digital_input">Input (DI)</option>
                  <option value="digital_output">Output (DO)</option>
                </select>
                <span class="form-hint">Bidirectional line — applies immediately; the channel moves to the DI or DO tab</span>
              </div>
              <!-- display_name removed - TAG is the only identifier -->
              <div class="form-row-group">
                <div class="form-row half">
                  <label>Units</label>
                  <input type="text" v-model="editingConfig.config.unit" />
                </div>
                <div class="form-row half">
                  <label>Group</label>
                  <input type="text" v-model="editingConfig.config.group" placeholder="Default" />
                </div>
              </div>
              <div class="form-row">
                <label>Description</label>
                <input type="text" v-model="editingConfig.config.description" />
              </div>
            </div>

            <!-- Display Options -->
            <div class="config-section">
              <h4>Display Options</h4>
              <div class="form-row checkbox-row">
                <label>
                  <input type="checkbox" v-model="editingConfig.config.chartable" />
                  Show in Charts
                </label>
              </div>
              <div class="form-row">
                <label>Chart Color</label>
                <div class="color-picker-row">
                  <input
                    type="color"
                    v-model="editingConfig.config.color"
                    class="color-input"
                  />
                  <input
                    type="text"
                    v-model="editingConfig.config.color"
                    placeholder="#60a5fa"
                    class="color-text"
                  />
                </div>
              </div>
              <div class="form-row">
                <label>Default Widget</label>
                <select v-model="editingConfig.config.widget">
                  <option value="">Auto (based on type)</option>
                  <option value="numeric">Numeric Display</option>
                  <option value="gauge">Gauge</option>
                  <option value="chart">Chart</option>
                  <option value="led">LED Indicator</option>
                  <option value="toggle">Toggle Switch</option>
                  <option value="setpoint">Setpoint Control</option>
                </select>
              </div>
            </div>

            <!-- Logging Settings -->
            <div class="config-section">
              <h4>Logging Settings</h4>
              <div class="form-row checkbox-row">
                <label>
                  <input type="checkbox" v-model="editingConfig.moduleConfig.log" />
                  Enable Data Logging
                </label>
              </div>
              <div class="form-row" v-if="editingConfig.moduleConfig.log">
                <label>Log Interval (ms)</label>
                <input type="number" v-model.number="editingConfig.moduleConfig.log_interval_ms" min="100" step="100" />
                <span class="form-hint">Minimum interval between logged samples</span>
              </div>
            </div>

            <!-- ISA-18.2 Alarm Configuration -->
            <div class="config-section">
              <h4>Alarm Configuration</h4>
              <div class="form-row checkbox-row">
                <label>
                  <input type="checkbox" v-model="editingConfig.moduleConfig.alarm_enabled" />
                  Enable Alarm Checking
                </label>
              </div>

              <template v-if="editingConfig.moduleConfig.alarm_enabled">
                <!-- Alarm Setpoints -->
                <div class="form-row-group">
                  <div class="form-row half">
                    <label>HiHi Limit</label>
                    <input
                      type="number"
                      v-model.number="editingConfig.moduleConfig.hihi_limit"
                      step="any"
                      placeholder="Critical high"
                    />
                  </div>
                  <div class="form-row half">
                    <label>LoLo Limit</label>
                    <input
                      type="number"
                      v-model.number="editingConfig.moduleConfig.lolo_limit"
                      step="any"
                      placeholder="Critical low"
                    />
                  </div>
                </div>
                <div class="form-row-group">
                  <div class="form-row half">
                    <label>Hi Limit</label>
                    <input
                      type="number"
                      v-model.number="editingConfig.moduleConfig.hi_limit"
                      step="any"
                      placeholder="Warning high"
                    />
                  </div>
                  <div class="form-row half">
                    <label>Lo Limit</label>
                    <input
                      type="number"
                      v-model.number="editingConfig.moduleConfig.lo_limit"
                      step="any"
                      placeholder="Warning low"
                    />
                  </div>
                </div>
                <span class="form-hint alarm-hint">HiHi/LoLo = Critical (red), Hi/Lo = Warning (yellow)</span>

                <!-- Alarm Options -->
                <div class="form-row-group">
                  <div class="form-row half">
                    <label>Priority</label>
                    <select v-model="editingConfig.moduleConfig.alarm_priority">
                      <option value="diagnostic">Diagnostic</option>
                      <option value="low">Low</option>
                      <option value="medium">Medium</option>
                      <option value="high">High</option>
                      <option value="critical">Critical</option>
                    </select>
                  </div>
                  <div class="form-row half">
                    <label>Deadband</label>
                    <input
                      type="number"
                      v-model.number="editingConfig.moduleConfig.alarm_deadband"
                      step="0.1"
                      min="0"
                      placeholder="1.0"
                    />
                  </div>
                </div>

                <div class="form-row">
                  <label>On-Delay (sec)</label>
                  <input
                    type="number"
                    v-model.number="editingConfig.moduleConfig.alarm_delay_sec"
                    step="0.1"
                    min="0"
                    placeholder="0"
                  />
                  <span class="form-hint">Delay before alarm triggers (prevents nuisance alarms)</span>
                </div>

                <!-- Safety System Integration (ISA-18.2) -->
                <div class="form-row">
                  <label>Safety Action</label>
                  <select v-model="editingConfig.moduleConfig.safety_action">
                    <option value="">None (visual-only alarm)</option>
                    <option
                      v-for="(action, actionId) in safety.safetyActions.value"
                      :key="actionId"
                      :value="actionId"
                    >
                      {{ action.name }} ({{ action.type }})
                    </option>
                  </select>
                  <span class="form-hint">Automatically execute when alarm triggers</span>
                </div>

                <!-- Digital Input Alarm Configuration -->
                <template v-if="editingConfig.config.channel_type === 'digital_input'">
                  <div class="form-row-group">
                    <div class="form-row half">
                      <label>Expected State</label>
                      <select v-model="editingConfig.moduleConfig.di_alarm_expected_state">
                        <option :value="true">HIGH (1) - Alarm on LOW</option>
                        <option :value="false">LOW (0) - Alarm on HIGH</option>
                      </select>
                    </div>
                    <div class="form-row half">
                      <label>DI Alarm Debounce (ms)</label>
                      <input
                        type="number"
                        v-model.number="editingConfig.moduleConfig.di_alarm_debounce_ms"
                        step="10"
                        min="0"
                        placeholder="100"
                      />
                    </div>
                  </div>
                  <div class="form-row checkbox-row">
                    <label>
                      <input type="checkbox" v-model="editingConfig.moduleConfig.di_alarm_invert" />
                      Invert DI for Alarm (NC sensor)
                    </label>
                    <span class="form-hint">Check for NC sensors where signal LOW = normal state</span>
                  </div>
                </template>
              </template>

              <div class="form-row">
                <label>Safety Interlock</label>
                <input
                  type="text"
                  v-model="editingConfig.moduleConfig.safety_interlock"
                  placeholder="e.g., door_closed == true"
                />
                <span class="form-hint">Condition required for output control</span>
              </div>
            </div>

            <!-- Thermocouple-specific settings -->
            <template v-if="editingConfig.config.channel_type === 'thermocouple'">
              <div class="config-section">
                <h4>Thermocouple Settings</h4>
                <div class="form-row">
                  <label>TC Type</label>
                  <select v-model="editingConfig.moduleConfig.tc_type" :class="{ 'select-error': !editingConfig.moduleConfig.tc_type }">
                    <option v-if="!editingConfig.moduleConfig.tc_type" value="" disabled>- Select TC Type -</option>
                    <option v-for="tc in THERMOCOUPLE_TYPES" :key="tc.value" :value="tc.value">
                      {{ tc.label }} ({{ tc.range }})
                    </option>
                  </select>
                </div>
                <div class="form-row">
                  <label>Temperature Units</label>
                  <!-- Same options + values as the row TEMP dropdown so they stay
                       in sync (was a separate "C/F/K/R" set on moduleConfig.units
                       that saveChannelConfig never even persisted). -->
                  <select v-model="editingConfig.config.unit">
                    <option value="°C">Celsius (°C)</option>
                    <option value="°F">Fahrenheit (°F)</option>
                    <option value="K">Kelvin (K)</option>
                  </select>
                </div>
                <div class="form-row">
                  <label>CJC Source</label>
                  <select v-model="editingConfig.moduleConfig.cjc_source" :class="{ 'select-warning': !editingConfig.moduleConfig.cjc_source }">
                    <option v-if="!editingConfig.moduleConfig.cjc_source" value="" disabled>- Select CJC Source -</option>
                    <option value="internal">Internal (Built-in sensor)</option>
                    <option value="constant">Constant Value</option>
                    <option value="channel">External Channel</option>
                  </select>
                </div>
                <div class="form-row" v-if="editingConfig.moduleConfig.cjc_source === 'constant'">
                  <label>CJC Value</label>
                  <input type="number" v-model="editingConfig.moduleConfig.cjc_value" step="0.1" />
                </div>
                <div class="form-row checkbox-row">
                  <label>
                    <input type="checkbox" v-model="editingConfig.moduleConfig.open_detect" />
                    Open Thermocouple Detection
                  </label>
                </div>
                <div class="form-row checkbox-row">
                  <label>
                    <input type="checkbox" v-model="editingConfig.moduleConfig.auto_zero" />
                    Auto-Zero (Improved Accuracy)
                  </label>
                </div>
              </div>
            </template>

            <!-- Voltage Input settings -->
            <template v-if="editingConfig.config.channel_type === 'voltage' || editingConfig.config.channel_type === 'voltage_input'">
              <div class="config-section">
                <h4>Voltage Input Settings</h4>
                <div class="form-row">
                  <label>Input Range</label>
                  <select v-model="editingConfig.moduleConfig.range">
                    <option v-for="r in VOLTAGE_RANGES" :key="r.value" :value="r.value">
                      {{ r.label }}
                    </option>
                  </select>
                </div>
                <div class="form-row">
                  <label>Terminal Configuration</label>
                  <select v-model="editingConfig.moduleConfig.terminal_config">
                    <option v-for="t in getAllowedTerminalConfigs(editingConfig.config.channel_type, editingConfig.config.physical_channel, channelModuleType(editingConfig.config))" :key="t.value" :value="t.value">
                      {{ t.label }}
                    </option>
                  </select>
                </div>
                <div class="form-row">
                  <label>Scaling Type</label>
                  <select v-model="editingConfig.moduleConfig.scale_type">
                    <option value="none">None (Raw Voltage)</option>
                    <option value="linear">Linear (y = mx + b)</option>
                    <option value="map">Map Range</option>
                  </select>
                </div>
                <template v-if="editingConfig.moduleConfig.scale_type === 'linear'">
                  <div class="form-row">
                    <label>Slope (m)</label>
                    <input type="number" v-model="editingConfig.moduleConfig.scale_slope" step="0.001" />
                  </div>
                  <div class="form-row">
                    <label>Offset (b)</label>
                    <input type="number" v-model="editingConfig.moduleConfig.scale_offset" step="0.001" />
                  </div>
                </template>
                <template v-if="editingConfig.moduleConfig.scale_type === 'map'">
                  <div class="form-row-group">
                    <div class="form-row half">
                      <label>Voltage Min</label>
                      <input type="number" v-model.number="editingConfig.moduleConfig.pre_scaled_min" />
                    </div>
                    <div class="form-row half">
                      <label>Voltage Max</label>
                      <input type="number" v-model.number="editingConfig.moduleConfig.pre_scaled_max" />
                    </div>
                  </div>
                  <div class="form-row-group">
                    <div class="form-row half">
                      <label>Scaled Min</label>
                      <input type="number" v-model.number="editingConfig.moduleConfig.scaled_min" />
                    </div>
                    <div class="form-row half">
                      <label>Scaled Max</label>
                      <input type="number" v-model.number="editingConfig.moduleConfig.scaled_max" />
                    </div>
                  </div>
                  <div class="form-row">
                    <label>Scaled Units</label>
                    <input type="text" v-model="editingConfig.moduleConfig.scaled_units" placeholder="e.g., PSI" />
                  </div>
                  <!-- Map Scaling Validation Preview -->
                  <div class="scaling-preview" v-if="editingConfig.moduleConfig.pre_scaled_min != null && editingConfig.moduleConfig.pre_scaled_max != null && editingConfig.moduleConfig.scaled_min != null && editingConfig.moduleConfig.scaled_max != null">
                    <h5>Scaling Preview</h5>
                    <div class="preview-row">
                      <span class="preview-label">{{ editingConfig.moduleConfig.pre_scaled_min }}V →</span>
                      <span class="preview-value">{{ editingConfig.moduleConfig.scaled_min }} {{ editingConfig.moduleConfig.scaled_units }}</span>
                    </div>
                    <div class="preview-row">
                      <span class="preview-label">{{ ((editingConfig.moduleConfig.pre_scaled_min + editingConfig.moduleConfig.pre_scaled_max) / 2).toFixed(2) }}V →</span>
                      <span class="preview-value">{{ ((editingConfig.moduleConfig.scaled_min + editingConfig.moduleConfig.scaled_max) / 2).toFixed(2) }} {{ editingConfig.moduleConfig.scaled_units }}</span>
                    </div>
                    <div class="preview-row">
                      <span class="preview-label">{{ editingConfig.moduleConfig.pre_scaled_max }}V →</span>
                      <span class="preview-value">{{ editingConfig.moduleConfig.scaled_max }} {{ editingConfig.moduleConfig.scaled_units }}</span>
                    </div>
                  </div>
                </template>
                <!-- Linear Scaling Preview -->
                <template v-if="editingConfig.moduleConfig.scale_type === 'linear'">
                  <div class="scaling-preview">
                    <h5>Scaling Preview</h5>
                    <div class="preview-formula">
                      Formula: value = (raw × {{ editingConfig.moduleConfig.scale_slope }}) + {{ editingConfig.moduleConfig.scale_offset }}
                    </div>
                    <div class="preview-row">
                      <span class="preview-label">1V →</span>
                      <span class="preview-value">{{ (1 * editingConfig.moduleConfig.scale_slope + editingConfig.moduleConfig.scale_offset).toFixed(3) }}</span>
                    </div>
                    <div class="preview-row">
                      <span class="preview-label">5V →</span>
                      <span class="preview-value">{{ (5 * editingConfig.moduleConfig.scale_slope + editingConfig.moduleConfig.scale_offset).toFixed(3) }}</span>
                    </div>
                  </div>
                </template>
              </div>
            </template>

            <!-- Current Input settings -->
            <template v-if="editingConfig.config.channel_type === 'current' || editingConfig.config.channel_type === 'current_input'">
              <div class="config-section">
                <h4>Current Input Settings</h4>
                <div class="form-row">
                  <label>Input Range</label>
                  <select v-model="editingConfig.moduleConfig.range">
                    <option v-for="r in CURRENT_RANGES" :key="r.value" :value="r.value">
                      {{ r.label }}
                    </option>
                  </select>
                </div>
                <div class="form-row">
                  <label>Terminal Configuration</label>
                  <input type="text" value="RSE (fixed)" readonly class="readonly-input" />
                  <span class="form-hint">NI current modules (e.g. 9208) are RSE-only in the DAQmx API — not configurable.</span>
                </div>
                <div class="form-row">
                  <label>Shunt Location</label>
                  <select v-model="editingConfig.moduleConfig.shunt_location">
                    <option value="internal">Internal</option>
                    <option value="external">External</option>
                  </select>
                </div>
                <div class="form-row checkbox-row">
                  <label>
                    <input type="checkbox" v-model="editingConfig.moduleConfig.four_twenty_scaling" @change="onFourTwentyToggle" />
                    Enable 4-20mA Scaling
                  </label>
                </div>
                <template v-if="editingConfig.moduleConfig.four_twenty_scaling">
                  <div class="scaling-info">
                    4mA = Min Value, 20mA = Max Value
                  </div>
                  <div class="form-row-group">
                    <div class="form-row half">
                      <label>Min Value (at 4mA)</label>
                      <input type="number" v-model.number="editingConfig.moduleConfig.eng_units_min" @change="onScaleRangeChange" />
                    </div>
                    <div class="form-row half">
                      <label>Max Value (at 20mA)</label>
                      <input type="number" v-model.number="editingConfig.moduleConfig.eng_units_max" @change="onScaleRangeChange" />
                    </div>
                  </div>
                  <div class="form-row">
                    <label>Engineering Units</label>
                    <input type="text" v-model="editingConfig.moduleConfig.scaled_units" placeholder="e.g., PSI, GPM" />
                  </div>
                  <!-- Scaling Validation Preview -->
                  <div class="scaling-preview" v-if="editingConfig.moduleConfig.eng_units_min != null && editingConfig.moduleConfig.eng_units_max != null">
                    <h5>Scaling Preview</h5>
                    <div class="preview-row">
                      <span class="preview-label">4mA →</span>
                      <span class="preview-value">{{ editingConfig.moduleConfig.eng_units_min }} {{ editingConfig.moduleConfig.scaled_units }}</span>
                    </div>
                    <div class="preview-row">
                      <span class="preview-label">12mA →</span>
                      <span class="preview-value">{{ ((editingConfig.moduleConfig.eng_units_min + editingConfig.moduleConfig.eng_units_max) / 2).toFixed(2) }} {{ editingConfig.moduleConfig.scaled_units }}</span>
                    </div>
                    <div class="preview-row">
                      <span class="preview-label">20mA →</span>
                      <span class="preview-value">{{ editingConfig.moduleConfig.eng_units_max }} {{ editingConfig.moduleConfig.scaled_units }}</span>
                    </div>
                    <div class="preview-formula">
                      Formula: value = {{ editingConfig.moduleConfig.eng_units_min }} + ((mA - 4) / 16) × {{ (editingConfig.moduleConfig.eng_units_max - editingConfig.moduleConfig.eng_units_min).toFixed(2) }}
                    </div>
                  </div>
                </template>
              </div>
            </template>

            <!-- RTD settings -->
            <template v-if="editingConfig.config.channel_type === 'rtd'">
              <div class="config-section">
                <h4>RTD Settings</h4>
                <div class="form-row">
                  <label>RTD Type</label>
                  <select v-model="editingConfig.moduleConfig.rtd_type" :class="{ 'select-error': !editingConfig.moduleConfig.rtd_type }">
                    <option v-if="!editingConfig.moduleConfig.rtd_type" value="" disabled>- Select RTD Type -</option>
                    <option v-for="rtd in RTD_TYPES" :key="rtd.value" :value="rtd.value">
                      {{ rtd.label }} (R₀={{ rtd.r0 }}Ω)
                    </option>
                  </select>
                </div>
                <div class="form-row">
                  <label>Wiring Configuration</label>
                  <select v-model="editingConfig.moduleConfig.wiring">
                    <option value="2-wire">2-Wire</option>
                    <option value="3-wire">3-Wire</option>
                    <option value="4-wire">4-Wire (Best accuracy)</option>
                  </select>
                </div>
                <div class="form-row">
                  <label>Temperature Units</label>
                  <!-- Same options + values as the row TEMP dropdown so they stay
                       in sync (was a separate "C/F/K/R" set on moduleConfig.units
                       that saveChannelConfig never even persisted). -->
                  <select v-model="editingConfig.config.unit">
                    <option value="°C">Celsius (°C)</option>
                    <option value="°F">Fahrenheit (°F)</option>
                    <option value="K">Kelvin (K)</option>
                  </select>
                </div>
                <div class="form-row">
                  <label>Resistance at 0°C (R₀)</label>
                  <input type="number" v-model="editingConfig.moduleConfig.r0" step="1" />
                </div>
                <div class="form-row">
                  <label>Excitation Current (µA)</label>
                  <select v-model="editingConfig.moduleConfig.excitation_current">
                    <option :value="500">500 µA</option>
                    <option :value="1000">1000 µA</option>
                  </select>
                </div>
              </div>
            </template>

            <!-- Strain/Bridge settings -->
            <template v-if="editingConfig.config.channel_type === 'strain'">
              <div class="config-section">
                <h4>Strain/Bridge Settings</h4>
                <div class="form-row">
                  <label>Bridge Configuration</label>
                  <select v-model="editingConfig.moduleConfig.bridge_config">
                    <option v-for="bc in BRIDGE_CONFIGS" :key="bc.value" :value="bc.value">
                      {{ bc.label }}
                    </option>
                  </select>
                </div>
                <div class="form-row">
                  <label>Nominal Resistance (Ω)</label>
                  <select v-model="editingConfig.moduleConfig.nominal_resistance">
                    <option :value="120">120 Ω</option>
                    <option :value="350">350 Ω</option>
                    <option :value="1000">1000 Ω</option>
                  </select>
                </div>
                <div class="form-row">
                  <label>Gage Factor</label>
                  <input type="number" v-model="editingConfig.moduleConfig.gage_factor" step="0.01" />
                </div>
                <div class="form-row">
                  <label>Excitation Voltage (V)</label>
                  <select v-model="editingConfig.moduleConfig.excitation_voltage">
                    <option :value="2.5">2.5 V</option>
                    <option :value="5">5 V</option>
                    <option :value="10">10 V</option>
                  </select>
                </div>
                <div class="form-row">
                  <label>Poisson Ratio (for quarter bridge)</label>
                  <input type="number" v-model="editingConfig.moduleConfig.poisson_ratio" step="0.01" />
                </div>
                <div class="form-row">
                  <label>Output Units</label>
                  <select v-model="editingConfig.moduleConfig.units">
                    <option value="strain">Strain (µε)</option>
                    <option value="mV_per_V">mV/V</option>
                    <option value="custom">Custom</option>
                  </select>
                </div>
              </div>
            </template>

            <!-- IEPE/Accelerometer settings -->
            <template v-if="editingConfig.config.channel_type === 'iepe'">
              <div class="config-section">
                <h4>IEPE/Accelerometer Settings</h4>
                <div class="form-row">
                  <label>Terminal Configuration</label>
                  <select v-model="editingConfig.moduleConfig.terminal_config">
                    <option v-for="t in getAllowedTerminalConfigs(editingConfig.config.channel_type, editingConfig.config.physical_channel, channelModuleType(editingConfig.config))" :key="t.value" :value="t.value">
                      {{ t.label }}
                    </option>
                  </select>
                </div>
                <div class="form-row">
                  <label>Input Coupling</label>
                  <select v-model="editingConfig.moduleConfig.coupling">
                    <option value="AC">AC Coupling (blocks DC offset)</option>
                    <option value="DC">DC Coupling</option>
                  </select>
                </div>
                <div class="form-row">
                  <label>Excitation Current (mA)</label>
                  <select v-model="editingConfig.moduleConfig.excitation_current">
                    <option :value="2">2 mA</option>
                    <option :value="4">4 mA (typical)</option>
                  </select>
                </div>
                <div class="form-row">
                  <label>Sensitivity (mV/g)</label>
                  <input type="number" v-model="editingConfig.moduleConfig.sensitivity" step="0.1" />
                </div>
                <div class="form-row">
                  <label>Output Units</label>
                  <select v-model="editingConfig.moduleConfig.units">
                    <option value="g">Acceleration (g)</option>
                    <option value="m_s2">Acceleration (m/s²)</option>
                    <option value="mV">Raw Voltage (mV)</option>
                  </select>
                </div>
              </div>
            </template>

            <!-- Counter settings -->
            <template v-if="editingConfig.config.channel_type === 'counter' || editingConfig.config.channel_type === 'counter_input'">
              <div class="config-section">
                <h4>Counter/Timer Settings</h4>
                <div class="form-row">
                  <label>Measurement Mode</label>
                  <select v-model="editingConfig.moduleConfig.mode">
                    <option value="count">Count (Edges)</option>
                    <option value="frequency">Frequency</option>
                    <option value="period">Period</option>
                  </select>
                </div>
                <div class="form-row">
                  <label>Edge Detection</label>
                  <select v-model="editingConfig.moduleConfig.edge">
                    <option value="rising">Rising Edge</option>
                    <option value="falling">Falling Edge</option>
                  </select>
                </div>
                <div class="form-row">
                  <label>Count Direction</label>
                  <select v-model="editingConfig.moduleConfig.count_direction">
                    <option value="up">Count Up</option>
                    <option value="down">Count Down</option>
                  </select>
                </div>
                <div class="form-row">
                  <label>Initial Count</label>
                  <input type="number" v-model.number="editingConfig.moduleConfig.initial_count" />
                </div>
                <template v-if="editingConfig.moduleConfig.mode === 'frequency' || editingConfig.moduleConfig.mode === 'period'">
                  <div class="form-row">
                    <label>Min Frequency (Hz)</label>
                    <input type="number" v-model.number="editingConfig.moduleConfig.min_freq" step="0.1" min="0" placeholder="0.1" />
                  </div>
                  <div class="form-row">
                    <label>Max Frequency (Hz)</label>
                    <input type="number" v-model.number="editingConfig.moduleConfig.max_freq" step="1" min="0" placeholder="1000" />
                  </div>
                </template>
                <div class="form-row">
                  <label>Pulses Per Unit</label>
                  <input type="number" v-model.number="editingConfig.moduleConfig.pulses_per_unit" step="0.1" min="0.001" placeholder="1.0" />
                  <span class="form-hint">e.g. 100 pulses = 1 gallon</span>
                </div>
                <div class="form-row checkbox-row">
                  <label>
                    <input type="checkbox" v-model="editingConfig.moduleConfig.reset_on_read" />
                    Reset on Read (counts since last scan)
                  </label>
                  <span class="form-hint">On: each sample is the count since the previous scan (per-interval delta). Off: running total that keeps accumulating.</span>
                </div>
                <!-- NI 9361 input conditioning -->
                <div class="form-row">
                  <label>Terminal Configuration</label>
                  <select v-model="editingConfig.moduleConfig.terminal_config">
                    <option value="rse">RSE (single-ended)</option>
                    <option value="differential">Differential</option>
                  </select>
                </div>
                <div class="form-row checkbox-row">
                  <label>
                    <input type="checkbox" v-model="editingConfig.moduleConfig.pullup_enabled" />
                    Enable Pull-Up Resistor
                  </label>
                  <span class="form-hint">For open-collector / open-drain sensors</span>
                </div>
                <div class="form-row">
                  <label>Threshold Voltage (V)</label>
                  <input
                    type="number"
                    v-model.number="editingConfig.moduleConfig.voltage_threshold"
                    step="0.1"
                    min="1.0"
                    max="4.0"
                    placeholder="1.5"
                  />
                  <span class="form-hint">Logic-high threshold (1.0–4.0 V, clamped on save)</span>
                </div>
              </div>
            </template>

            <!-- Pulse/Counter Output settings -->
            <template v-if="editingConfig.config.channel_type === 'pulse_output'">
              <div class="config-section">
                <h4>Pulse Output Settings</h4>
                <div class="form-row">
                  <label>Frequency (Hz)</label>
                  <input type="number" v-model.number="editingConfig.config.pulse_frequency" min="0.1" step="1" placeholder="1000" />
                </div>
                <div class="form-row">
                  <label>Duty Cycle (%)</label>
                  <input type="number" v-model.number="editingConfig.config.pulse_duty_cycle" min="0" max="100" step="1" placeholder="50" />
                </div>
                <div class="form-row">
                  <label>Idle State</label>
                  <select v-model="editingConfig.config.pulse_idle_state">
                    <option value="LOW">LOW</option>
                    <option value="HIGH">HIGH</option>
                  </select>
                </div>
              </div>
            </template>

            <!-- Resistance settings -->
            <template v-if="editingConfig.config.channel_type === 'resistance'">
              <div class="config-section">
                <h4>Resistance Settings</h4>
                <div class="form-row">
                  <label>Wiring Configuration</label>
                  <select v-model="editingConfig.moduleConfig.wiring">
                    <option value="2-wire">2-Wire</option>
                    <option value="4-wire">4-Wire (Best accuracy)</option>
                  </select>
                </div>
                <div class="form-row">
                  <label>Measurement Range</label>
                  <select v-model="editingConfig.moduleConfig.range">
                    <option value="100">100 Ω</option>
                    <option value="1k">1 kΩ</option>
                    <option value="10k">10 kΩ</option>
                    <option value="100k">100 kΩ</option>
                    <option value="1M">1 MΩ</option>
                  </select>
                </div>
                <div class="form-row">
                  <label>Excitation Current (µA)</label>
                  <select v-model="editingConfig.moduleConfig.excitation_current">
                    <option :value="500">500 µA</option>
                    <option :value="1000">1000 µA</option>
                  </select>
                </div>
              </div>
            </template>

            <!-- Digital I/O settings -->
            <template v-if="editingConfig.config.channel_type === 'digital_input'">
              <div class="config-section">
                <h4>Digital Input Settings</h4>
                <div class="form-row">
                  <label>Logic Level</label>
                  <select v-model="editingConfig.moduleConfig.logic_level">
                    <option value="TTL">TTL (5V)</option>
                    <option value="LVTTL">LVTTL (3.3V)</option>
                    <option value="24V">24V Industrial</option>
                    <option value="60V">60V</option>
                  </select>
                </div>
                <div class="form-row checkbox-row">
                  <label>
                    <input type="checkbox" v-model="editingConfig.moduleConfig.invert" />
                    Invert Logic (Active Low)
                  </label>
                </div>
                <div class="form-row">
                  <label>Debounce Time (µs)</label>
                  <input type="number" v-model="editingConfig.moduleConfig.debounce_time" min="0" />
                </div>
              </div>
            </template>

            <template v-if="editingConfig.config.channel_type === 'digital_output'">
              <div class="config-section">
                <h4>Digital Output Settings</h4>
                <div class="form-row">
                  <label>Drive Type</label>
                  <select v-model="editingConfig.moduleConfig.drive_type">
                    <option value="sourcing">Sourcing (PNP)</option>
                    <option value="sinking">Sinking (NPN)</option>
                    <option value="relay">Relay</option>
                    <option value="SSR">Solid State Relay</option>
                  </select>
                </div>
                <div class="form-row checkbox-row">
                  <label>
                    <input type="checkbox" v-model="editingConfig.moduleConfig.invert" />
                    Invert Logic
                  </label>
                </div>
                <div class="form-row checkbox-row">
                  <label>
                    <input type="checkbox" v-model="editingConfig.moduleConfig.initial_state" />
                    Initial State: ON
                  </label>
                </div>
                <div class="form-row">
                  <label>Relay Type</label>
                  <select v-model="editingConfig.config.relay_type">
                    <option value="none">None (Transistor)</option>
                    <option value="spst">SPST Relay</option>
                    <option value="spdt">SPDT Relay</option>
                    <option value="ssr">Solid State Relay</option>
                  </select>
                </div>
                <div class="form-row">
                  <label>Momentary Pulse (ms)</label>
                  <input
                    type="number"
                    v-model.number="editingConfig.config.momentary_pulse_ms"
                    min="0"
                    step="100"
                    placeholder="0 = latching"
                  />
                  <span class="form-hint">0 = latching (stays ON). >0 = auto-OFF after N ms</span>
                </div>
              </div>
            </template>

            <!-- Modbus Register settings (also shown for CFP channels which use Modbus transport) -->
            <template v-if="editingConfig.config.channel_type === 'modbus_register' || editingConfig.config.source_type === 'cfp'">
              <div class="config-section">
                <h4>Modbus Settings</h4>
                <!-- CFP channels use Modbus transport but have no Function Code selector,
                     so they keep an explicit register-type picker. -->
                <div class="form-row" v-if="editingConfig.config.source_type === 'cfp'">
                  <label>Register Type</label>
                  <select v-model="editingConfig.config.modbus_register_type">
                    <option value="holding">Holding Register (R/W)</option>
                    <option value="input">Input Register (R)</option>
                  </select>
                </div>
                <div class="form-hint" v-else style="margin-bottom: 8px;">Register type is set by the Function Code above.</div>
                <div class="form-row-group">
                  <div class="form-row half">
                    <label>Slave/Unit ID</label>
                    <input type="number" v-model.number="editingConfig.config.modbus_slave_id" min="1" max="247" placeholder="From module" />
                  </div>
                  <div class="form-row half">
                    <label>Register Address</label>
                    <input type="number" v-model.number="editingConfig.config.modbus_address" min="0" max="65535" />
                  </div>
                </div>
                <div class="form-row">
                  <label>Data Type</label>
                  <select v-model="editingConfig.config.modbus_data_type">
                    <option value="int16">Int16 (1 register)</option>
                    <option value="uint16">UInt16 (1 register)</option>
                    <option value="int32">Int32 (2 registers)</option>
                    <option value="uint32">UInt32 (2 registers)</option>
                    <option value="float32">Float32 (2 registers)</option>
                    <option value="float64">Float64 (4 registers)</option>
                  </select>
                </div>
                <div class="form-row-group">
                  <div class="form-row half">
                    <label>Byte Order</label>
                    <select v-model="editingConfig.config.modbus_byte_order">
                      <option value="big">Big Endian</option>
                      <option value="little">Little Endian</option>
                    </select>
                  </div>
                  <div class="form-row half">
                    <label>Word Order</label>
                    <select v-model="editingConfig.config.modbus_word_order">
                      <option value="big">Big (Normal)</option>
                      <option value="little">Little (Swapped)</option>
                    </select>
                  </div>
                </div>
                <div class="form-row-group">
                  <div class="form-row half">
                    <label>Scale Factor</label>
                    <input type="number" v-model="editingConfig.config.modbus_scale" step="any" />
                  </div>
                  <div class="form-row half">
                    <label>Offset</label>
                    <input type="number" v-model="editingConfig.config.modbus_offset" step="any" />
                  </div>
                </div>
                <div class="form-hint">Value = Raw * Scale + Offset</div>

                <!-- Batch Reading (Advanced) -->
                <h4 style="margin-top: 16px;">Batch Reading (Advanced)</h4>
                <div class="form-hint" style="margin-bottom: 8px;">
                  Read multiple registers in one transaction. Use when device requires atomic reads
                  or for efficiency when multiple channels share contiguous registers.
                </div>
                <div class="form-row-group">
                  <div class="form-row half">
                    <label>Register Count</label>
                    <input type="number" v-model="editingConfig.config.modbus_register_count" min="1" max="125" placeholder="Auto" />
                  </div>
                  <div class="form-row half">
                    <label>Register Index</label>
                    <input type="number" v-model="editingConfig.config.modbus_register_index" min="0" placeholder="0" />
                  </div>
                </div>
                <div class="form-hint">
                  Index = position within batch where this channel's value starts (0-based).
                  Example: Read 13 registers, extract UINT16 at index 4 → registers[4].
                </div>
              </div>
            </template>

            <!-- Modbus Coil settings -->
            <template v-if="editingConfig.config.channel_type === 'modbus_coil'">
              <div class="config-section">
                <h4>Modbus Coil Settings</h4>
                <div class="form-hint" style="margin-bottom: 8px;">Coil/discrete type is set by the Function Code above.</div>
                <div class="form-row-group">
                  <div class="form-row half">
                    <label>Slave/Unit ID</label>
                    <input type="number" v-model.number="editingConfig.config.modbus_slave_id" min="1" max="247" placeholder="From module" />
                  </div>
                  <div class="form-row half">
                    <label>Coil Address</label>
                    <input type="number" v-model.number="editingConfig.config.modbus_address" min="0" max="65535" />
                  </div>
                </div>
                <div class="form-row checkbox-row">
                  <label>
                    <input type="checkbox" v-model="editingConfig.config.invert" />
                    Invert Logic
                  </label>
                </div>
              </div>
            </template>

            <!-- Signal Failures (red, low_limit/high_limit) = signal out of the
                 expected range → sensor unplugged or misconfigured.
                 Soft Warnings (yellow, low_warning/high_warning) = real values
                 trending toward a problem.
                 Hidden for counters: a monotonically rising count has no meaningful
                 out-of-range band, and the high default (32-bit ceiling) is noise. -->
            <div v-if="!['counter', 'counter_input'].includes(editingConfig.config.channel_type)" class="config-section">
              <h4>Signal Failures & Soft Warnings</h4>
              <div class="form-row-group">
                <div class="form-row half">
                  <label>Low Signal Failure</label>
                  <input type="number" v-model="editingConfig.config.low_limit" :class="{ 'input-error': editingConfig.config.low_limit != null && editingConfig.config.high_limit != null && Number(editingConfig.config.low_limit) > Number(editingConfig.config.high_limit) }" />
                </div>
                <div class="form-row half">
                  <label>High Signal Failure</label>
                  <input type="number" v-model="editingConfig.config.high_limit" :class="{ 'input-error': editingConfig.config.low_limit != null && editingConfig.config.high_limit != null && Number(editingConfig.config.low_limit) > Number(editingConfig.config.high_limit) }" />
                </div>
              </div>
              <div class="form-hint">Out-of-range signal — sensor not connected or misconfigured. Value shown red.</div>
              <div class="form-row-group">
                <div class="form-row half">
                  <label>Low Soft Warning</label>
                  <input type="number" v-model="editingConfig.config.low_warning" />
                </div>
                <div class="form-row half">
                  <label>High Soft Warning</label>
                  <input type="number" v-model="editingConfig.config.high_warning" />
                </div>
              </div>
              <div class="form-hint">Real value trending toward a problem. Value shown yellow.</div>
            </div>
          </div>

          <div class="panel-footer">
            <button class="btn btn-secondary" @click="closeConfigPanel">Cancel</button>
            <button
              class="btn btn-primary"
              @click="saveChannelConfig"
              :disabled="!canEdit"
              :title="canEdit ? 'Apply changes' : 'Enable Edit mode to apply changes'"
            >Apply</button>
          </div>
        </template>
      </div>
    </div>

    <!-- Simulation Mode Warning (only when active) -->
    <div v-if="store.status?.simulation_mode" class="sim-banner">
      <span class="sim-icon">⚠️</span> SIMULATION MODE - No real hardware connected
    </div>

    <!-- Discovery Panel Modal -->
    <Transition name="modal">
      <div v-if="showDiscoveryPanel" class="discovery-overlay" @click.self="closeDiscoveryPanel">
        <div class="discovery-panel">
          <div class="discovery-header">
            <h3>Device Discovery</h3>
            <button class="close-btn" @click="closeDiscoveryPanel">
              <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/>
              </svg>
            </button>
          </div>

          <div class="discovery-content">
            <template v-if="isScanning">
              <div class="scanning-state">
                <div class="spinner large"></div>
                <p>Discovering hardware devices...</p>
                <button class="btn btn-secondary" @click="closeDiscoveryPanel" style="margin-top: 1rem;">Cancel</button>
              </div>
            </template>

            <template v-else-if="discoveryResult?.chassis?.length > 0 || discoveryResult?.standalone_devices?.length > 0 || discoveryResult?.crio_nodes?.length > 0 || discoveryResult?.opto22_nodes?.length > 0">
              <div class="discovery-toolbar">
                <span class="discovery-count">{{ getAvailableDiscoveryChannels() }} of {{ getTotalDiscoveryChannels() }} channels available</span>
                <div class="discovery-actions">
                  <button class="btn-link" @click="expandAllDiscovery">Expand All</button>
                  <button class="btn-link" @click="collapseAllDiscovery">Collapse All</button>
                  <span class="separator">|</span>
                  <button class="btn-link" @click="selectAllDiscoveryChannels">Select All</button>
                  <button class="btn-link" @click="deselectAllDiscoveryChannels">Deselect All</button>
                </div>
              </div>

              <!-- Quick Populate Banner -->
              <div class="quick-populate-banner">
                <div class="banner-text">
                  <strong>Quick Setup:</strong> Add all channels as tag_0, tag_1, tag_2, etc.
                </div>
                <button class="btn btn-success" @click="quickPopulateAllChannels"
                        :disabled="getAvailableDiscoveryChannels() === 0">
                  <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                    <path d="M22 11.08V12a10 10 0 1 1-5.93-9.14"/>
                    <polyline points="22 4 12 14.01 9 11.01"/>
                  </svg>
                  Populate All ({{ getAvailableDiscoveryChannels() }})
                </button>
              </div>

              <!-- Simulation Mode Banner -->
              <div v-if="discoveryResult?.simulation_mode" class="simulation-banner">
                <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                  <path d="M10.29 3.86L1.82 18a2 2 0 0 0 1.71 3h16.94a2 2 0 0 0 1.71-3L13.71 3.86a2 2 0 0 0-3.42 0z"/>
                  <line x1="12" y1="9" x2="12" y2="13"/><line x1="12" y1="17" x2="12.01" y2="17"/>
                </svg>
                <span>Simulation Mode - No real hardware detected</span>
              </div>

              <!-- Tree View -->
              <div class="discovery-tree">
                <!-- Chassis (cDAQ) -->
                <div v-for="chassis in discoveryResult.chassis" :key="chassis.name" class="tree-chassis">
                  <div class="tree-header chassis-header" @click="toggleChassis(chassis.name)">
                    <svg class="tree-arrow" :class="{ expanded: expandedChassis.has(chassis.name) }" width="12" height="12" viewBox="0 0 24 24" fill="currentColor">
                      <path d="M8 5l8 7-8 7V5z"/>
                    </svg>
                    <svg class="tree-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                      <rect x="2" y="3" width="20" height="14" rx="2" ry="2"/>
                      <line x1="8" y1="21" x2="16" y2="21"/><line x1="12" y1="17" x2="12" y2="21"/>
                    </svg>
                    <span class="tree-name">{{ chassis.name }}</span>
                    <span class="device-badge cdaq">cDAQ</span>
                    <span class="tree-type">{{ chassis.product_type }}</span>
                    <span class="tree-count">{{ chassis.modules?.length || 0 }} modules</span>
                  </div>

                  <!-- Modules within Chassis -->
                  <div v-if="expandedChassis.has(chassis.name)" class="tree-children">
                    <div v-for="module in [...chassis.modules].sort((a, b) => a.slot - b.slot)" :key="module.name" class="tree-module">
                      <div class="tree-header module-header" @click="toggleModule(module.name)">
                        <svg class="tree-arrow" :class="{ expanded: expandedModules.has(module.name) }" width="12" height="12" viewBox="0 0 24 24" fill="currentColor">
                          <path d="M8 5l8 7-8 7V5z"/>
                        </svg>
                        <input
                          type="checkbox"
                          :checked="isModuleFullySelected(module)"
                          :indeterminate="isModulePartiallySelected(module)"
                          @click.stop
                          @change="selectModuleChannels(module, ($event.target as HTMLInputElement).checked)"
                        />
                        <span class="tree-name">Slot {{ module.slot }}: {{ module.product_type }}</span>
                        <span class="tree-desc">{{ module.description }}</span>
                        <span class="tree-count">{{ discoveryTreeChannels(module).length }} ch</span>
                      </div>

                      <!-- Channels within Module -->
                      <div v-if="expandedModules.has(module.name)" class="tree-children channel-list">
                        <div
                          v-for="channel in discoveryTreeChannels(module)"
                          :key="channel.name"
                          class="tree-channel"
                          :class="{ selected: selectedDiscoveryChannels.includes(channel.name), 'in-use': usedPhysicalChannels[channel.name] }"
                          @click="!usedPhysicalChannels[channel.name] && toggleDiscoveryChannel(channel.name)"
                        >
                          <input
                            type="checkbox"
                            :checked="selectedDiscoveryChannels.includes(channel.name)"
                            :disabled="!!usedPhysicalChannels[channel.name]"
                            @click.stop
                            @change="toggleDiscoveryChannel(channel.name)"
                          />
                          <span class="channel-name">{{ channel.name }}</span>
                          <span class="type-badge" :class="channel.channel_type">{{ formatChannelType(channel.channel_type) }}</span>
                          <span v-if="usedPhysicalChannels[channel.name]" class="used-badge">{{ usedPhysicalChannels[channel.name] }}</span>
                          <span class="channel-desc">{{ channel.description }}</span>
                        </div>
                      </div>
                    </div>
                  </div>
                </div>

                <!-- Standalone Devices -->
                <div v-for="device in discoveryResult.standalone_devices" :key="device.name" class="tree-module standalone">
                  <div class="tree-header module-header" @click="toggleModule(device.name)">
                    <svg class="tree-arrow" :class="{ expanded: expandedModules.has(device.name) }" width="12" height="12" viewBox="0 0 24 24" fill="currentColor">
                      <path d="M8 5l8 7-8 7V5z"/>
                    </svg>
                    <input
                      type="checkbox"
                      :checked="isModuleFullySelected(device)"
                      :indeterminate="isModulePartiallySelected(device)"
                      @click.stop
                      @change="selectModuleChannels(device, ($event.target as HTMLInputElement).checked)"
                    />
                    <span class="tree-name">{{ device.product_type }}</span>
                    <span class="tree-desc">{{ device.description }}</span>
                    <span class="tree-count">{{ discoveryTreeChannels(device).length }} ch</span>
                  </div>

                  <!-- Channels -->
                  <div v-if="expandedModules.has(device.name)" class="tree-children channel-list">
                    <div
                      v-for="channel in discoveryTreeChannels(device)"
                      :key="channel.name"
                      class="tree-channel"
                      :class="{ selected: selectedDiscoveryChannels.includes(channel.name), 'in-use': usedPhysicalChannels[channel.name] }"
                      @click="!usedPhysicalChannels[channel.name] && toggleDiscoveryChannel(channel.name)"
                    >
                      <input
                        type="checkbox"
                        :checked="selectedDiscoveryChannels.includes(channel.name)"
                        :disabled="!!usedPhysicalChannels[channel.name]"
                        @click.stop
                        @change="toggleDiscoveryChannel(channel.name)"
                      />
                      <span class="channel-name">{{ channel.name }}</span>
                      <span class="type-badge" :class="channel.channel_type">{{ formatChannelType(channel.channel_type) }}</span>
                      <span v-if="usedPhysicalChannels[channel.name]" class="used-badge">{{ usedPhysicalChannels[channel.name] }}</span>
                      <span class="channel-desc">{{ channel.description }}</span>
                    </div>
                  </div>
                </div>

                <!-- cRIO Nodes (Remote CompactRIO devices) - hidden in cDAQ mode -->
                <template v-if="!isCdaqMode">
                <div v-for="node in discoveryResult.crio_nodes" :key="node.node_id" class="tree-crio">
                  <div class="tree-header crio-header" @click="toggleCrioNode(node.node_id)">
                    <svg class="tree-arrow" :class="{ expanded: expandedCrioNodes.has(node.node_id) }" width="12" height="12" viewBox="0 0 24 24" fill="currentColor">
                      <path d="M8 5l8 7-8 7V5z"/>
                    </svg>
                    <!-- cRIO icon (server/rack) -->
                    <svg class="tree-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                      <rect x="2" y="2" width="20" height="8" rx="2"/>
                      <rect x="2" y="14" width="20" height="8" rx="2"/>
                      <circle cx="6" cy="6" r="1" fill="currentColor"/>
                      <circle cx="6" cy="18" r="1" fill="currentColor"/>
                    </svg>
                    <span class="tree-name">{{ node.node_id }}</span>
                    <span class="device-badge crio">cRIO</span>
                    <span class="tree-type">{{ node.product_type }}</span>
                    <span class="crio-status" :class="node.status">{{ node.status }}</span>
                    <span class="tree-count">{{ node.modules?.length || 0 }} modules</span>
                    <button
                      class="btn-push-config"
                      @click.stop="pushConfigToCrio(node)"
                      :disabled="node.status !== 'online'"
                      :title="node.status !== 'online' ? 'Node is offline' : 'Push current project config to this cRIO'"
                    >
                      <svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                        <path d="M12 5v14M5 12l7 7 7-7"/>
                      </svg>
                      Push
                    </button>
                  </div>

                  <!-- cRIO Info Bar -->
                  <div v-if="expandedCrioNodes.has(node.node_id)" class="crio-info-bar">
                    <span class="crio-ip">{{ node.ip_address }}</span>
                    <span class="crio-serial" v-if="node.serial_number">S/N: {{ node.serial_number }}</span>
                    <span class="crio-last-seen">Last seen: {{ node.last_seen }}</span>
                  </div>

                  <!-- Modules within cRIO -->
                  <div v-if="expandedCrioNodes.has(node.node_id)" class="tree-children">
                    <div v-for="module in [...node.modules].sort((a, b) => a.slot - b.slot)" :key="module.name" class="tree-module">
                      <div class="tree-header module-header" @click="toggleModule(module.name)">
                        <svg class="tree-arrow" :class="{ expanded: expandedModules.has(module.name) }" width="12" height="12" viewBox="0 0 24 24" fill="currentColor">
                          <path d="M8 5l8 7-8 7V5z"/>
                        </svg>
                        <input
                          type="checkbox"
                          :checked="isModuleFullySelected(module)"
                          :indeterminate="isModulePartiallySelected(module)"
                          @click.stop
                          @change="selectModuleChannels(module, ($event.target as HTMLInputElement).checked)"
                        />
                        <span class="tree-name">Slot {{ module.slot }}: {{ module.product_type }}</span>
                        <span class="tree-desc">{{ module.description }}</span>
                        <span class="tree-count">{{ discoveryTreeChannels(module).length }} ch</span>
                      </div>

                      <!-- Channels within Module -->
                      <div v-if="expandedModules.has(module.name)" class="tree-children channel-list">
                        <div
                          v-for="channel in discoveryTreeChannels(module)"
                          :key="channel.name"
                          class="tree-channel"
                          :class="{ selected: selectedDiscoveryChannels.includes(channel.name), 'in-use': usedPhysicalChannels[channel.name] }"
                          @click="!usedPhysicalChannels[channel.name] && toggleDiscoveryChannel(channel.name)"
                        >
                          <input
                            type="checkbox"
                            :checked="selectedDiscoveryChannels.includes(channel.name)"
                            :disabled="!!usedPhysicalChannels[channel.name]"
                            @click.stop
                            @change="toggleDiscoveryChannel(channel.name)"
                          />
                          <span class="channel-name">{{ channel.name }}</span>
                          <span class="type-badge" :class="channel.channel_type">{{ formatChannelType(channel.channel_type) }}</span>
                          <span v-if="usedPhysicalChannels[channel.name]" class="used-badge">{{ usedPhysicalChannels[channel.name] }}</span>
                          <span class="channel-desc">{{ channel.description }}</span>
                        </div>
                      </div>
                    </div>
                  </div>
                </div>
                </template>

                <!-- Opto22 Nodes (Remote groov EPIC/RIO devices) - hidden in cDAQ mode -->
                <template v-if="!isCdaqMode">
                <div v-for="node in discoveryResult.opto22_nodes" :key="node.node_id" class="tree-opto22">
                  <div class="tree-header opto22-header" @click="toggleOpto22Node(node.node_id)">
                    <svg class="tree-arrow" :class="{ expanded: expandedOpto22Nodes.has(node.node_id) }" width="12" height="12" viewBox="0 0 24 24" fill="currentColor">
                      <path d="M8 5l8 7-8 7V5z"/>
                    </svg>
                    <!-- Opto22 icon (groov style - rounded modern PLC) -->
                    <svg class="tree-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                      <rect x="3" y="4" width="18" height="16" rx="3"/>
                      <circle cx="7" cy="9" r="1.5" fill="currentColor"/>
                      <circle cx="12" cy="9" r="1.5" fill="currentColor"/>
                      <circle cx="17" cy="9" r="1.5" fill="currentColor"/>
                      <line x1="6" y1="15" x2="18" y2="15"/>
                    </svg>
                    <span class="tree-name">{{ node.node_id }}</span>
                    <span class="device-badge opto22">Opto22</span>
                    <span class="tree-type">{{ node.product_type }}</span>
                    <span class="opto22-status" :class="node.status">{{ node.status }}</span>
                    <span class="tree-count">{{ node.modules?.length || 0 }} modules</span>
                    <button
                      class="btn-push-config"
                      @click.stop="pushConfigToOpto22(node)"
                      :disabled="node.status !== 'online'"
                      :title="node.status !== 'online' ? 'Node is offline' : 'Push current project config to this Opto22'"
                    >
                      <svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                        <path d="M12 5v14M5 12l7 7 7-7"/>
                      </svg>
                      Push
                    </button>
                  </div>

                  <!-- Opto22 Info Bar -->
                  <div v-if="expandedOpto22Nodes.has(node.node_id)" class="opto22-info-bar">
                    <span class="opto22-ip">{{ node.ip_address }}</span>
                    <span class="opto22-serial" v-if="node.serial_number">S/N: {{ node.serial_number }}</span>
                    <span class="opto22-last-seen">Last seen: {{ node.last_seen }}</span>
                  </div>

                  <!-- Modules within Opto22 -->
                  <div v-if="expandedOpto22Nodes.has(node.node_id)" class="tree-children">
                    <div v-for="module in [...node.modules].sort((a, b) => a.slot - b.slot)" :key="module.name" class="tree-module">
                      <div class="tree-header module-header" @click="toggleModule(module.name)">
                        <svg class="tree-arrow" :class="{ expanded: expandedModules.has(module.name) }" width="12" height="12" viewBox="0 0 24 24" fill="currentColor">
                          <path d="M8 5l8 7-8 7V5z"/>
                        </svg>
                        <input
                          type="checkbox"
                          :checked="isModuleFullySelected(module)"
                          :indeterminate="isModulePartiallySelected(module)"
                          @click.stop
                          @change="selectModuleChannels(module, ($event.target as HTMLInputElement).checked)"
                        />
                        <span class="tree-name">Slot {{ module.slot }}: {{ module.product_type }}</span>
                        <span class="tree-desc">{{ module.description }}</span>
                        <span class="tree-count">{{ discoveryTreeChannels(module).length }} ch</span>
                      </div>

                      <!-- Channels within Module -->
                      <div v-if="expandedModules.has(module.name)" class="tree-children channel-list">
                        <div
                          v-for="channel in discoveryTreeChannels(module)"
                          :key="channel.name"
                          class="tree-channel"
                          :class="{ selected: selectedDiscoveryChannels.includes(channel.name), 'in-use': usedPhysicalChannels[channel.name] }"
                          @click="!usedPhysicalChannels[channel.name] && toggleDiscoveryChannel(channel.name)"
                        >
                          <input
                            type="checkbox"
                            :checked="selectedDiscoveryChannels.includes(channel.name)"
                            :disabled="!!usedPhysicalChannels[channel.name]"
                            @click.stop
                            @change="toggleDiscoveryChannel(channel.name)"
                          />
                          <span class="channel-name">{{ channel.name }}</span>
                          <span class="type-badge" :class="channel.channel_type">{{ formatChannelType(channel.channel_type) }}</span>
                          <span v-if="usedPhysicalChannels[channel.name]" class="used-badge">{{ usedPhysicalChannels[channel.name] }}</span>
                          <span class="channel-desc">{{ channel.description }}</span>
                        </div>
                      </div>
                    </div>
                  </div>
                </div>
                </template>
              </div>
            </template>

            <template v-else>
              <div class="empty-discovery">
                <svg width="48" height="48" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1">
                  <circle cx="12" cy="12" r="10"/>
                  <path d="M12 6v6l4 2"/>
                </svg>
                <p>No devices found</p>
                <p class="hint">Make sure NI-DAQmx drivers are installed and devices are connected.</p>
              </div>
            </template>
          </div>

          <div class="discovery-footer">
            <button class="btn btn-secondary" @click="closeDiscoveryPanel">Cancel</button>
            <button class="btn btn-secondary" @click="scanDevices" :disabled="isScanning">
              {{ isScanning ? 'Discovering...' : 'Re-discover' }}
            </button>
            <button
              class="btn btn-primary"
              @click="addSelectedChannels"
              :disabled="selectedDiscoveryChannels.length === 0"
            >
              Add {{ selectedDiscoveryChannels.length }} Channel(s)
            </button>
          </div>
        </div>
      </div>
    </Transition>

    <!-- Load Config Dialog -->
    <Transition name="modal">
      <div v-if="showLoadDialog" class="discovery-overlay" @click.self="showLoadDialog = false">
        <div class="load-dialog">
          <div class="discovery-header">
            <h3>Load Configuration</h3>
            <button class="close-btn" @click="showLoadDialog = false">
              <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/>
              </svg>
            </button>
          </div>

          <div class="load-dialog-content">
            <template v-if="availableConfigs.length > 0">
              <p class="load-hint">Select a configuration file to load:</p>
              <div class="config-list">
                <div
                  v-for="config in availableConfigs"
                  :key="config"
                  class="config-item"
                  :class="{ selected: selectedConfigFile === config }"
                  @click="selectedConfigFile = config"
                >
                  <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                    <path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/>
                    <polyline points="14 2 14 8 20 8"/>
                  </svg>
                  <span>{{ config }}</span>
                </div>
              </div>
            </template>
            <template v-else>
              <div class="empty-discovery">
                <svg width="48" height="48" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1">
                  <path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/>
                  <polyline points="14 2 14 8 20 8"/>
                </svg>
                <p>No configuration files found</p>
                <p class="hint">Save a configuration first to create a file.</p>
              </div>
            </template>
          </div>

          <div class="discovery-footer">
            <button class="btn btn-secondary" @click="showLoadDialog = false">Cancel</button>
            <button
              class="btn btn-primary"
              @click="loadFromFile"
              :disabled="!selectedConfigFile"
            >
              Load Configuration
            </button>
          </div>
        </div>
      </div>
    </Transition>

    <!-- Add Channel Modal -->
    <Transition name="modal">
      <div v-if="showAddChannelModal" class="discovery-overlay" @click.self="closeAddChannelModal">
        <div class="add-channel-dialog">
          <div class="discovery-header">
            <h3>Add New Channel</h3>
            <button class="close-btn" @click="closeAddChannelModal">
              <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/>
              </svg>
            </button>
          </div>

          <div class="add-channel-content">
            <!-- Show type hint when on a specific tab -->
            <div v-if="activeTypeTab !== 'all'" class="type-hint-banner">
              Adding to: <strong>{{ channelTypeTabs.find(t => t.id === activeTypeTab)?.label }}</strong> channels
            </div>

            <div class="form-row">
              <label>Channel Type <span class="required">*</span></label>
              <select v-model="newChannelForm.channel_type">
                <option value="thermocouple">Thermocouple</option>
                <option value="rtd">RTD</option>
                <option value="voltage_input">Voltage Input</option>
                <option value="current_input">Current Input</option>
                <option value="strain_input">Strain/Bridge</option>
                <option value="iepe_input">IEPE/Accelerometer</option>
                <option value="counter_input">Counter</option>
                <option value="pulse_output">Pulse Output</option>
                <option value="resistance">Resistance</option>
                <option value="digital_input">Digital Input</option>
                <option value="digital_output">Digital Output</option>
                <option value="voltage_output">Voltage Output</option>
                <option value="current_output">Current Output</option>
                <option value="modbus_register">Modbus Register</option>
                <option value="modbus_coil">Modbus Coil</option>
              </select>
              <span v-if="activeTypeTab !== 'all'" class="form-hint">
                Pre-selected based on current view. Change if needed.
              </span>
            </div>

            <!-- Node Selector (for remote sources - only shown when project_mode is crio or opto22) -->
            <div class="form-row" v-if="newChannelForm.source_type !== 'cdaq'">
              <label>Node</label>
              <select v-model="newChannelForm.node_id" class="node-select">
                <option value="" disabled>Select a node...</option>
                <option
                  v-for="node in getAvailableNodes(newChannelForm.source_type)"
                  :key="node.id"
                  :value="node.id"
                  :class="{ offline: node.status !== 'online' }"
                >
                  {{ node.name }} {{ node.status !== 'online' ? '(offline)' : '' }}
                </option>
              </select>
              <span class="form-hint" v-if="getAvailableNodes(newChannelForm.source_type).length === 0">
                No {{ newChannelForm.source_type === 'crio' ? 'cRIO' : 'Opto22' }} nodes discovered. Run Discovery first.
              </span>
              <span class="form-hint" v-else>
                Select target {{ newChannelForm.source_type === 'crio' ? 'cRIO' : 'Opto22' }} node
              </span>
            </div>

            <div class="form-row">
              <label>Channel Name <span class="required">*</span></label>
              <input
                type="text"
                v-model="newChannelForm.name"
                placeholder="e.g., TC_Zone1"
              />
              <span class="form-hint">Unique identifier (no spaces)</span>
            </div>

            <!-- ===== Modbus channel configuration ===== -->
            <template v-if="isModbusChannel">
              <div class="form-row">
                <label>Modbus Device <span class="required">*</span></label>
                <select v-model="newChannelForm.modbus_device" class="physical-channel-select">
                  <option v-if="modbusDevices.length === 0" value="" disabled>
                    No Modbus devices — add one with "Add Device" first
                  </option>
                  <option v-else value="" disabled>-- Select device --</option>
                  <option v-for="dev in modbusDevices" :key="dev.name" :value="dev.name">
                    {{ dev.label }}
                  </option>
                </select>
                <span class="form-hint">The serial/TCP device this channel reads from</span>
              </div>

              <div class="form-row-group">
                <div class="form-row half">
                  <label>Device Address</label>
                  <input
                    type="number"
                    v-model.number="newChannelForm.modbus_slave_id"
                    min="0"
                    max="255"
                    step="1"
                    placeholder="1"
                  />
                  <span class="form-hint">Modbus unit/slave ID (0–255)</span>
                </div>
                <div class="form-row half">
                  <label>Function Code</label>
                  <select v-model="newChannelForm.modbus_function" @change="onModbusFunctionChange">
                    <option value="coil">Coil (x1)</option>
                    <option value="discrete">Discrete Input (x2)</option>
                    <option value="holding">Holding Register (x3)</option>
                    <option value="input">Input Register (x4)</option>
                    <option value="write_register">Write Single Register (x6)</option>
                  </select>
                </div>
              </div>

              <div class="form-row">
                <label>Register Address</label>
                <input
                  type="number"
                  v-model.number="newChannelForm.modbus_address"
                  min="0"
                  step="1"
                  placeholder="0"
                />
                <span class="form-hint">Raw address (no 40001/30001 offset)</span>
              </div>

              <!-- Data type: read registers (1-2 regs) and FC6 write (1 reg, 16-bit) -->
              <div class="form-row" v-if="isModbusRegisterFn || isModbusWriteFn">
                <label>Register Length / Data Type</label>
                <select v-model="newChannelForm.modbus_data_type">
                  <option value="uint16">Unsigned Int — 1 register (uint16)</option>
                  <option value="int16">Signed Int — 1 register (int16)</option>
                  <template v-if="!isModbusWriteFn">
                    <option value="uint32">Unsigned Long — 2 registers (uint32)</option>
                    <option value="int32">Signed Long — 2 registers (int32)</option>
                    <option value="float32">Float — 2 registers (float32)</option>
                  </template>
                </select>
                <span class="form-hint" v-if="isModbusWriteFn">FC6 writes a single 16-bit register</span>
              </div>

              <!-- Byte format only for multi-register reads -->
              <div class="form-row" v-if="isModbusRegisterFn">
                <label>Byte Format</label>
                <select v-model="newChannelForm.modbus_byte_format">
                  <option value="big">Big Endian (ABCD)</option>
                  <option value="little">Little Endian (DCBA)</option>
                  <option value="byteswap">Byte Swap (BADC)</option>
                  <option value="wordswap">Word Swap (CDAB)</option>
                </select>
                <span class="form-hint">Byte/word order for multi-register values</span>
              </div>

              <!-- FC6 Write Single Register: write mode + value -->
              <template v-if="isModbusWriteFn">
                <div class="form-row">
                  <label>Write Mode</label>
                  <select v-model="newChannelForm.modbus_write_mode">
                    <option value="continuous">Continuous Write</option>
                    <option value="onetime">One-Time Trigger</option>
                  </select>
                  <span class="form-hint">
                    {{ newChannelForm.modbus_write_mode === 'onetime'
                      ? 'Written only when you press the trigger button on the channel row'
                      : 'Re-written to the register every poll cycle' }}
                  </span>
                </div>
                <div class="form-row">
                  <label>Write Value</label>
                  <input
                    type="number"
                    v-model.number="newChannelForm.modbus_write_value"
                    step="any"
                    placeholder="0"
                  />
                  <span class="form-hint">Value sent to the register (editable later)</span>
                </div>
              </template>
            </template>

            <!-- ===== Non-Modbus: physical hardware channel ===== -->
            <div class="form-row" v-else>
              <label>Physical Channel <span class="required">*</span></label>
              <!-- Always show a dropdown for physical channel selection -->
              <select
                v-model="newChannelForm.physical_channel"
                class="physical-channel-select"
                :disabled="isScanning && getAvailablePhysicalChannelsForType().length === 0"
              >
                <option v-if="isScanning && getAvailablePhysicalChannelsForType().length === 0" value="" disabled>
                  Scanning for hardware...
                </option>
                <option v-else-if="getAvailablePhysicalChannelsForType().length === 0 && getAvailablePhysicalChannels().length > 0" value="" disabled>
                  No {{ newChannelForm.channel_type }} channels ({{ getAvailablePhysicalChannels().length }} other type available)
                </option>
                <option v-else-if="getAvailablePhysicalChannelsForType().length === 0" value="" disabled>
                  No channels found — run discovery or enter manually
                </option>
                <option v-else value="">-- Select channel --</option>
                <option
                  v-for="ch in getAvailablePhysicalChannelsForType()"
                  :key="ch.value"
                  :value="ch.value"
                  :disabled="ch.inUse"
                  :class="{ 'option-in-use': ch.inUse }"
                >
                  {{ ch.label }}
                </option>
                <option value="__manual__">Enter manually...</option>
              </select>
              <!-- Manual entry shown when "Enter manually" selected -->
              <input
                v-if="newChannelForm.physical_channel === '__manual__'"
                type="text"
                v-model="manualPhysicalChannel"
                :placeholder="getPhysicalChannelHint(newChannelForm.source_type)"
                class="manual-channel-input"
              />
              <!-- Hints -->
              <span class="form-hint" v-if="isScanning">
                Discovering hardware...
              </span>
              <span class="form-hint" v-else-if="getAvailablePhysicalChannelsForType().length > 0">
                {{ getAvailablePhysicalChannelsForType().length }} compatible {{ newChannelForm.channel_type }} channels found
              </span>
              <span class="form-hint" v-else-if="getAvailablePhysicalChannels().length > 0">
                No {{ newChannelForm.channel_type }} channels found ({{ getAvailablePhysicalChannels().length }} other channels available). Try changing Channel Type above, or
                <button class="btn-link" @click="scanDevices">re-scan</button>.
              </span>
              <span class="form-hint" v-else>
                No hardware found.
                <button class="btn-link" @click="scanDevices">Re-scan</button>
                or select "Enter manually" above.
              </span>
            </div>

            <!-- display_name removed - TAG is the only identifier -->

            <div class="form-row-group">
              <div class="form-row half">
                <label>Units</label>
                <input
                  type="text"
                  v-model="newChannelForm.unit"
                  :placeholder="getDefaultUnit(newChannelForm.channel_type)"
                />
              </div>
              <div class="form-row half">
                <label>Group</label>
                <input
                  type="text"
                  v-model="newChannelForm.group"
                  placeholder="Default"
                />
              </div>
            </div>

            <div class="form-row">
              <label>Description</label>
              <input
                type="text"
                v-model="newChannelForm.description"
                placeholder="Optional description"
              />
            </div>
          </div>

          <div class="discovery-footer">
            <button class="btn btn-secondary" @click="closeAddChannelModal">Cancel</button>
            <button
              class="btn btn-primary"
              @click="addNewChannel"
              :disabled="!canAddChannel"
            >
              Add Channel
            </button>
          </div>
        </div>
      </div>
    </Transition>

    <!-- System Settings Modal -->
    <Transition name="modal">
      <div v-if="showSystemSettings" class="discovery-overlay" @click.self="showSystemSettings = false">
        <div class="settings-dialog">
          <div class="discovery-header">
            <h3>System Settings</h3>
            <button class="close-btn" @click="showSystemSettings = false">
              <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/>
              </svg>
            </button>
          </div>

          <div class="settings-content">
            <div class="settings-section" v-if="projectFiles.currentProject.value">
              <h4>Project</h4>
              <div class="form-row">
                <label>Project Title</label>
                <input
                  type="text"
                  v-model="systemSettingsForm.project_name"
                  placeholder="Enter project title"
                  maxlength="100"
                />
                <span class="form-hint">Display name shown in the control bar</span>
              </div>
            </div>

            <div class="settings-section">
              <h4>System Architecture</h4>
              <div class="form-row">
                <label>Project Mode</label>
                <select v-model="systemSettingsForm.project_mode" class="mode-select">
                  <option value="cdaq">cDAQ (PC is controller)</option>
                  <option value="crio">cRIO (cRIO is PLC)</option>
                  <option value="opto22">Opto22 (groov EPIC is PLC)</option>
                  <option value="cfp">CFP (CompactFieldPoint via Modbus)</option>
                </select>
                <span class="form-hint">
                  {{ systemSettingsForm.project_mode === 'cdaq'
                    ? 'PC handles all control logic locally'
                    : systemSettingsForm.project_mode === 'crio'
                      ? 'cRIO runs autonomously - PC is HMI only'
                      : systemSettingsForm.project_mode === 'cfp'
                        ? 'CompactFieldPoint I/O via Modbus — PC handles all control logic'
                        : 'groov EPIC/RIO runs autonomously - PC is HMI only' }}
                </span>
              </div>
            </div>

            <div class="settings-section">
              <h4>Acquisition Rates</h4>
              <div class="form-row">
                <label>Scan Rate (Hz)</label>
                <input
                  type="number"
                  v-model.number="systemSettingsForm.scan_rate_hz"
                  min="1"
                  max="10000"
                />
                <span class="form-hint">Hardware sampling rate</span>
              </div>
              <div class="form-row">
                <label>Publish Rate (Hz)</label>
                <input
                  type="number"
                  v-model.number="systemSettingsForm.publish_rate_hz"
                  min="1"
                  max="1000"
                />
                <span class="form-hint">MQTT publish rate</span>
              </div>
            </div>

            <div class="settings-section">
              <h4>Watchdog Output</h4>
              <span class="form-hint" style="margin-bottom: 8px; display: block;">
                Toggles a digital output at a fixed rate so an external safety relay can detect the edge node is alive. Pushed to cRIO and Opto22 nodes.
              </span>
              <div class="form-row">
                <label>Enabled</label>
                <label class="toggle-label">
                  <input
                    type="checkbox"
                    v-model="systemSettingsForm.watchdog_output.enabled"
                  />
                  <span>{{ systemSettingsForm.watchdog_output.enabled ? 'Active' : 'Disabled' }}</span>
                </label>
              </div>
              <div class="form-row" v-if="systemSettingsForm.watchdog_output.enabled">
                <label>Output Channel</label>
                <select v-model="systemSettingsForm.watchdog_output.channel">
                  <option value="">-- Select Output --</option>
                  <option
                    v-for="ch in outputChannels"
                    :key="ch.name"
                    :value="ch.name"
                  >{{ ch.name }}</option>
                </select>
                <span class="form-hint">Digital output to pulse</span>
              </div>
              <div class="form-row" v-if="systemSettingsForm.watchdog_output.enabled">
                <label>Pulse Rate (Hz)</label>
                <input
                  type="number"
                  v-model.number="systemSettingsForm.watchdog_output.frequency_hz"
                  min="0.1"
                  max="10"
                  step="0.1"
                />
                <span class="form-hint">Toggle frequency (1 Hz = 1 full cycle/sec)</span>
              </div>
            </div>

            <div class="settings-section">
              <h4>Output Safety (ISA-101)</h4>
              <span class="form-hint" style="margin-bottom: 8px; display: block;">
                Require operator confirmation before energizing digital outputs and relays.
              </span>
              <div class="form-row">
                <label>Confirm Output Changes</label>
                <label class="toggle-label">
                  <input
                    type="checkbox"
                    v-model="systemSettingsForm.confirm_output_changes"
                  />
                  <span>{{ systemSettingsForm.confirm_output_changes ? 'Required' : 'Off' }}</span>
                </label>
              </div>
            </div>

            <div class="settings-section">
              <h4>Alarm Flood Detection (ISA-18.2)</h4>
              <span class="form-hint" style="margin-bottom: 8px; display: block;">
                Suppresses non-critical alarms when the alarm rate exceeds the threshold within the time window.
              </span>
              <div class="form-row-group">
                <div class="form-row half">
                  <label>Flood Threshold</label>
                  <input
                    type="number"
                    v-model.number="systemSettingsForm.alarm_flood.threshold"
                    min="2"
                    max="100"
                  />
                  <span class="form-hint">Alarms to trigger flood</span>
                </div>
                <div class="form-row half">
                  <label>Time Window (s)</label>
                  <input
                    type="number"
                    v-model.number="systemSettingsForm.alarm_flood.window_s"
                    min="10"
                    max="600"
                  />
                  <span class="form-hint">Detection window (seconds)</span>
                </div>
              </div>
            </div>

            <!-- ============================================ -->
            <!-- Logging -->
            <!-- ============================================ -->
            <div class="settings-section">
              <h4>Logging</h4>
              <div class="form-row-group">
                <div class="form-row half">
                  <label>Log Level</label>
                  <select v-model="systemSettingsForm.log_level">
                    <option value="DEBUG">DEBUG</option>
                    <option value="INFO">INFO</option>
                    <option value="WARNING">WARNING</option>
                    <option value="ERROR">ERROR</option>
                  </select>
                  <span class="form-hint">Minimum severity to log</span>
                </div>
                <div class="form-row half">
                  <label>Max File Size (MB)</label>
                  <input type="number" v-model.number="systemSettingsForm.log_max_file_size_mb" min="1" max="500" />
                  <span class="form-hint">Per log file</span>
                </div>
              </div>
              <div class="form-row-group">
                <div class="form-row half">
                  <label>Backup Count</label>
                  <input type="number" v-model.number="systemSettingsForm.log_backup_count" min="0" max="20" />
                  <span class="form-hint">Rotated log files to keep</span>
                </div>
              </div>
            </div>

            <!-- ============================================ -->
            <!-- Service Timing -->
            <!-- ============================================ -->
            <div class="settings-section">
              <h4>Service Timing</h4>
              <div class="form-row-group">
                <div class="form-row half">
                  <label>Heartbeat Interval (s)</label>
                  <input type="number" v-model.number="systemSettingsForm.service_heartbeat_interval_sec" min="0.5" max="30" step="0.5" />
                  <span class="form-hint">Status publish interval</span>
                </div>
                <div class="form-row half">
                  <label>Health Timeout (s)</label>
                  <input type="number" v-model.number="systemSettingsForm.service_health_timeout_sec" min="1" max="60" step="1" />
                  <span class="form-hint">Before marking unhealthy</span>
                </div>
              </div>
              <div class="form-row-group">
                <div class="form-row half">
                  <label>Shutdown Timeout (s)</label>
                  <input type="number" v-model.number="systemSettingsForm.service_shutdown_timeout_sec" min="1" max="60" step="1" />
                  <span class="form-hint">Grace period on stop</span>
                </div>
                <div class="form-row half">
                  <label>Command ACK Timeout (s)</label>
                  <input type="number" v-model.number="systemSettingsForm.service_command_ack_timeout_sec" min="1" max="30" step="1" />
                  <span class="form-hint">Wait for command response</span>
                </div>
              </div>
            </div>

            <!-- ============================================ -->
            <!-- Data Viewer -->
            <!-- ============================================ -->
            <div class="settings-section">
              <h4>Data Viewer</h4>
              <div class="form-row-group">
                <div class="form-row half">
                  <label>Retention (days)</label>
                  <input type="number" v-model.number="systemSettingsForm.dataviewer_retention_days" min="1" max="365" />
                  <span class="form-hint">Local cache retention</span>
                </div>
              </div>
            </div>

            <!-- ============================================ -->
            <!-- SMS Notifications (Twilio) -->
            <!-- ============================================ -->
            <div class="settings-section">
              <h4>SMS Notifications (Twilio)</h4>
              <div class="form-row">
                <label>Enable SMS</label>
                <label class="toggle-label">
                  <input type="checkbox" v-model="systemSettingsForm.notifications.twilio.enabled" />
                  <span>{{ systemSettingsForm.notifications.twilio.enabled ? 'Active' : 'Off' }}</span>
                </label>
              </div>

              <template v-if="systemSettingsForm.notifications.twilio.enabled">
                <!-- Connection -->
                <div class="form-row">
                  <label>Account SID</label>
                  <input type="text" v-model="systemSettingsForm.notifications.twilio.account_sid" placeholder="ACxxxxxxxxxx" />
                </div>
                <div class="form-row">
                  <label>Auth Token</label>
                  <input type="password" v-model="systemSettingsForm.notifications.twilio.auth_token" placeholder="Auth token" />
                </div>
                <div class="form-row">
                  <label>From Number</label>
                  <input type="text" v-model="systemSettingsForm.notifications.twilio.from_number" placeholder="+1234567890" />
                </div>
                <div class="form-row">
                  <label>To Numbers</label>
                  <input type="text" v-model="notifTwilioToNumbers" placeholder="+1234567890, +0987654321" />
                  <span class="form-hint">Comma-separated phone numbers</span>
                </div>

                <!-- Trigger Rules -->
                <h5 style="margin: 12px 0 6px; color: var(--text-secondary);">Trigger Rules</h5>
                <div class="form-row">
                  <label>Severity</label>
                  <div class="checkbox-group">
                    <label v-for="sev in (['critical', 'high', 'medium', 'low'] as const)" :key="sev" class="checkbox-inline">
                      <input type="checkbox" :checked="systemSettingsForm.notifications.twilio.rules.severities.includes(sev)" @change="toggleSeverity(systemSettingsForm.notifications.twilio.rules, sev)" />
                      <span :class="'sev-' + sev">{{ sev.charAt(0).toUpperCase() + sev.slice(1) }}</span>
                    </label>
                  </div>
                </div>
                <div class="form-row">
                  <label>Events</label>
                  <div class="checkbox-group">
                    <label v-for="evt in [{ id: 'triggered', label: 'New Alarm' }, { id: 'cleared', label: 'Cleared' }, { id: 'acknowledged', label: 'Acknowledged' }, { id: 'alarm_flood', label: 'Alarm Flood' }]" :key="evt.id" class="checkbox-inline">
                      <input type="checkbox" :checked="systemSettingsForm.notifications.twilio.rules.event_types.includes(evt.id as any)" @change="toggleEventType(systemSettingsForm.notifications.twilio.rules, evt.id)" />
                      <span>{{ evt.label }}</span>
                    </label>
                  </div>
                </div>
                <div class="form-row" v-if="alarmGroupList.length > 0">
                  <label>Groups</label>
                  <div class="checkbox-group">
                    <span class="form-hint" style="margin-bottom: 4px;">Empty = all groups</span>
                    <label v-for="grp in alarmGroupList" :key="grp" class="checkbox-inline">
                      <input type="checkbox" :checked="systemSettingsForm.notifications.twilio.rules.groups.includes(grp)" @change="toggleGroup(systemSettingsForm.notifications.twilio.rules, grp)" />
                      <span>{{ grp }}</span>
                    </label>
                  </div>
                </div>

                <!-- Alarm selection -->
                <div class="form-row">
                  <label>Alarm Selection</label>
                  <select v-model="systemSettingsForm.notifications.twilio.rules.alarm_select_mode" class="mode-select">
                    <option value="all">All matching rules</option>
                    <option value="include_only">Only selected alarms</option>
                    <option value="exclude">All except excluded</option>
                  </select>
                </div>
                <div v-if="systemSettingsForm.notifications.twilio.rules.alarm_select_mode !== 'all'" class="alarm-select-list">
                  <div v-for="alarm in configuredAlarmList" :key="alarm.id" class="alarm-select-item">
                    <label class="checkbox-inline">
                      <input type="checkbox" :checked="systemSettingsForm.notifications.twilio.rules.alarm_ids.includes(alarm.id)" @change="toggleAlarmId(systemSettingsForm.notifications.twilio.rules, alarm.id)" />
                      <span>{{ alarm.name }}</span>
                      <span class="alarm-select-meta">{{ alarm.channel }} &middot; <span :class="'sev-' + alarm.severity">{{ alarm.severity }}</span></span>
                    </label>
                  </div>
                  <div v-if="configuredAlarmList.length === 0" class="form-hint">No enabled alarms configured</div>
                </div>

                <button class="btn btn-sm btn-secondary" style="margin-top: 8px;" @click="sendTestNotification('twilio')" :disabled="notifSendingTest">
                  {{ notifSendingTest ? 'Sending...' : 'Send Test SMS' }}
                </button>
              </template>
            </div>

            <!-- ============================================ -->
            <!-- Email Notifications (SMTP) -->
            <!-- ============================================ -->
            <div class="settings-section">
              <h4>Email Notifications (SMTP)</h4>
              <div class="form-row">
                <label>Enable Email</label>
                <label class="toggle-label">
                  <input type="checkbox" v-model="systemSettingsForm.notifications.email.enabled" />
                  <span>{{ systemSettingsForm.notifications.email.enabled ? 'Active' : 'Off' }}</span>
                </label>
              </div>

              <template v-if="systemSettingsForm.notifications.email.enabled">
                <!-- Connection -->
                <div class="form-row">
                  <label>SMTP Host</label>
                  <input type="text" v-model="systemSettingsForm.notifications.email.smtp_host" placeholder="smtp.gmail.com" />
                </div>
                <div class="form-row">
                  <label>SMTP Port</label>
                  <input type="number" v-model.number="systemSettingsForm.notifications.email.smtp_port" min="1" max="65535" />
                </div>
                <div class="form-row">
                  <label>Use TLS</label>
                  <label class="toggle-label">
                    <input type="checkbox" v-model="systemSettingsForm.notifications.email.use_tls" />
                    <span>{{ systemSettingsForm.notifications.email.use_tls ? 'Yes' : 'No' }}</span>
                  </label>
                </div>
                <div class="form-row">
                  <label>Username</label>
                  <input type="text" v-model="systemSettingsForm.notifications.email.username" placeholder="user@example.com" />
                </div>
                <div class="form-row">
                  <label>Password</label>
                  <input type="password" v-model="systemSettingsForm.notifications.email.password" placeholder="App password" />
                </div>
                <div class="form-row">
                  <label>From Address</label>
                  <input type="text" v-model="systemSettingsForm.notifications.email.from_address" placeholder="alerts@example.com" />
                </div>
                <div class="form-row">
                  <label>To Addresses</label>
                  <input type="text" v-model="notifEmailToAddresses" placeholder="admin@example.com, ops@example.com" />
                  <span class="form-hint">Comma-separated email addresses</span>
                </div>

                <!-- Trigger Rules -->
                <h5 style="margin: 12px 0 6px; color: var(--text-secondary);">Trigger Rules</h5>
                <div class="form-row">
                  <label>Severity</label>
                  <div class="checkbox-group">
                    <label v-for="sev in (['critical', 'high', 'medium', 'low'] as const)" :key="sev" class="checkbox-inline">
                      <input type="checkbox" :checked="systemSettingsForm.notifications.email.rules.severities.includes(sev)" @change="toggleSeverity(systemSettingsForm.notifications.email.rules, sev)" />
                      <span :class="'sev-' + sev">{{ sev.charAt(0).toUpperCase() + sev.slice(1) }}</span>
                    </label>
                  </div>
                </div>
                <div class="form-row">
                  <label>Events</label>
                  <div class="checkbox-group">
                    <label v-for="evt in [{ id: 'triggered', label: 'New Alarm' }, { id: 'cleared', label: 'Cleared' }, { id: 'acknowledged', label: 'Acknowledged' }, { id: 'alarm_flood', label: 'Alarm Flood' }]" :key="evt.id" class="checkbox-inline">
                      <input type="checkbox" :checked="systemSettingsForm.notifications.email.rules.event_types.includes(evt.id as any)" @change="toggleEventType(systemSettingsForm.notifications.email.rules, evt.id)" />
                      <span>{{ evt.label }}</span>
                    </label>
                  </div>
                </div>
                <div class="form-row" v-if="alarmGroupList.length > 0">
                  <label>Groups</label>
                  <div class="checkbox-group">
                    <span class="form-hint" style="margin-bottom: 4px;">Empty = all groups</span>
                    <label v-for="grp in alarmGroupList" :key="grp" class="checkbox-inline">
                      <input type="checkbox" :checked="systemSettingsForm.notifications.email.rules.groups.includes(grp)" @change="toggleGroup(systemSettingsForm.notifications.email.rules, grp)" />
                      <span>{{ grp }}</span>
                    </label>
                  </div>
                </div>

                <!-- Alarm selection -->
                <div class="form-row">
                  <label>Alarm Selection</label>
                  <select v-model="systemSettingsForm.notifications.email.rules.alarm_select_mode" class="mode-select">
                    <option value="all">All matching rules</option>
                    <option value="include_only">Only selected alarms</option>
                    <option value="exclude">All except excluded</option>
                  </select>
                </div>
                <div v-if="systemSettingsForm.notifications.email.rules.alarm_select_mode !== 'all'" class="alarm-select-list">
                  <div v-for="alarm in configuredAlarmList" :key="alarm.id" class="alarm-select-item">
                    <label class="checkbox-inline">
                      <input type="checkbox" :checked="systemSettingsForm.notifications.email.rules.alarm_ids.includes(alarm.id)" @change="toggleAlarmId(systemSettingsForm.notifications.email.rules, alarm.id)" />
                      <span>{{ alarm.name }}</span>
                      <span class="alarm-select-meta">{{ alarm.channel }} &middot; <span :class="'sev-' + alarm.severity">{{ alarm.severity }}</span></span>
                    </label>
                  </div>
                  <div v-if="configuredAlarmList.length === 0" class="form-hint">No enabled alarms configured</div>
                </div>

                <button class="btn btn-sm btn-secondary" style="margin-top: 8px;" @click="sendTestNotification('email')" :disabled="notifSendingTest">
                  {{ notifSendingTest ? 'Sending...' : 'Send Test Email' }}
                </button>
              </template>
            </div>

            <!-- ============================================ -->
            <!-- Notification Rate Limits -->
            <!-- ============================================ -->
            <div class="settings-section" v-if="systemSettingsForm.notifications.twilio.enabled || systemSettingsForm.notifications.email.enabled">
              <h4>Notification Limits</h4>
              <div class="form-row">
                <label>Cooldown (seconds)</label>
                <input type="number" v-model.number="systemSettingsForm.notifications.cooldown_seconds" min="60" max="3600" />
                <span class="form-hint">Minimum time between notifications for the same alarm</span>
              </div>
              <div class="form-row">
                <label>Daily Limit</label>
                <input type="number" v-model.number="systemSettingsForm.notifications.daily_limit" min="1" max="1000" />
                <span class="form-hint">Maximum notifications per day (resets at midnight)</span>
              </div>
              <div class="form-row">
                <label>Quiet Hours</label>
                <label class="toggle-label">
                  <input type="checkbox" v-model="systemSettingsForm.notifications.quiet_hours_enabled" />
                  <span>{{ systemSettingsForm.notifications.quiet_hours_enabled ? 'Active' : 'Off' }}</span>
                </label>
              </div>
              <template v-if="systemSettingsForm.notifications.quiet_hours_enabled">
                <div class="form-row">
                  <label>Start Time</label>
                  <input type="time" v-model="systemSettingsForm.notifications.quiet_hours_start" />
                </div>
                <div class="form-row">
                  <label>End Time</label>
                  <input type="time" v-model="systemSettingsForm.notifications.quiet_hours_end" />
                </div>
                <span class="form-hint">Critical alarms always send during quiet hours</span>
              </template>
            </div>

            <div class="settings-info">
              <div class="info-row">
                <span class="info-label">Status:</span>
                <span class="info-value" :class="{ online: store.status?.status === 'online' }">
                  {{ store.status?.status || 'Unknown' }}
                </span>
              </div>
              <div class="info-row">
                <span class="info-label">Channels:</span>
                <span class="info-value">{{ Object.keys(store.channels).length }}</span>
              </div>
              <div class="info-row">
                <span class="info-label">Config Path:</span>
                <span class="info-value mono">{{ store.status?.config_path || '--' }}</span>
              </div>
            </div>
          </div>

          <div class="discovery-footer">
            <button class="btn btn-secondary" @click="showSystemSettings = false">Cancel</button>
            <button class="btn btn-primary" @click="saveSystemSettings">
              Apply Settings
            </button>
          </div>
        </div>
      </div>
    </Transition>

    <!-- Auto-Gen Widgets Modal -->
    <Transition name="modal">
      <div v-if="showAutoGenModal" class="discovery-overlay" @click.self="showAutoGenModal = false">
        <div class="settings-dialog" style="max-width: 520px;">
          <div class="discovery-header">
            <h3>Auto-Generate Widgets</h3>
            <button class="close-btn" @click="showAutoGenModal = false">
              <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/>
              </svg>
            </button>
          </div>

          <div class="settings-content">
            <div class="auto-gen-info">
              <strong>{{ getAutoGenChannelCount() }}</strong> channels match current filters.
              Widgets will be placed on the Overview page.
            </div>

            <div class="settings-section">
              <h4>Channel Types to Include</h4>
              <div class="type-checkbox-grid">
                <label class="type-checkbox-select-all">
                  <button
                    class="btn btn-sm"
                    @click="setAllAutoGenTypes(true)"
                  >Select All</button>
                  <button
                    class="btn btn-sm"
                    @click="setAllAutoGenTypes(false)"
                  >Clear All</button>
                </label>
                <label
                  v-for="type in availableChannelTypes"
                  :key="type.id"
                  class="type-checkbox"
                >
                  <input
                    type="checkbox"
                    :checked="autoGenForm.channelTypes.includes(type.id)"
                    @change="toggleAutoGenType(type.id)"
                  />
                  <span class="type-icon">{{ type.icon }}</span>
                  <span>{{ type.label }}</span>
                </label>
              </div>
            </div>

            <div class="settings-section">
              <h4>Options</h4>
              <div class="form-row">
                <label>
                  <input
                    type="checkbox"
                    v-model="autoGenForm.onlyEnabled"
                  />
                  Only include enabled channels
                </label>
              </div>
              <div class="form-row">
                <label>Widget Size</label>
                <select v-model="autoGenForm.widgetSize">
                  <option value="compact">Compact (small)</option>
                  <option value="normal">Normal</option>
                  <option value="large">Large</option>
                </select>
              </div>
              <div class="form-row">
                <label>Widgets per Row</label>
                <select v-model.number="autoGenForm.columns">
                  <option :value="2">2 columns</option>
                  <option :value="3">3 columns</option>
                  <option :value="4">4 columns</option>
                  <option :value="6">6 columns</option>
                  <option :value="8">8 columns</option>
                </select>
              </div>
            </div>
          </div>

          <div class="discovery-footer">
            <button class="btn btn-secondary" @click="showAutoGenModal = false">Cancel</button>
            <button
              class="btn btn-primary"
              @click="executeAutoGenWidgets"
              :disabled="getAutoGenChannelCount() === 0"
            >
              Generate {{ getAutoGenChannelCount() }} Widgets
            </button>
          </div>
        </div>
      </div>
    </Transition>

    <!-- Project Manager Dialog -->
    <Transition name="modal">
      <div v-if="showProjectManager" class="discovery-overlay" @click.self="showProjectManager = false">
        <div class="settings-dialog">
          <div class="discovery-header">
            <h3>Project Manager</h3>
            <button class="close-btn" @click="showProjectManager = false">
              <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/>
              </svg>
            </button>
          </div>

          <div class="settings-content">
            <!-- Current Project -->
            <div v-if="projectFiles.currentProject.value" class="current-project-banner">
              <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <path d="M22 19a2 2 0 0 1-2 2H4a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h5l2 3h9a2 2 0 0 1 2 2z"/>
              </svg>
              <div>
                <strong>Current Project:</strong> {{ projectFiles.currentProject.value.replace('.json', '') }}
              </div>
            </div>
            <div v-else class="current-project-banner no-project">
              <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <circle cx="12" cy="12" r="10"/>
                <line x1="12" y1="8" x2="12" y2="12"/>
                <line x1="12" y1="16" x2="12.01" y2="16"/>
              </svg>
              <div>No project loaded - start fresh or load an existing project</div>
            </div>

            <!-- New Project Button -->
            <div class="form-row">
              <button class="btn btn-primary" @click="startNewProject" style="width: 100%;">
                <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                  <line x1="12" y1="5" x2="12" y2="19"/>
                  <line x1="5" y1="12" x2="19" y2="12"/>
                </svg>
                Start New Project
              </button>
            </div>

            <!-- Available Projects -->
            <div class="form-row" style="margin-top: 24px;">
              <label>Available Projects</label>
              <div v-if="projectFiles.projects.value.length === 0" class="no-projects-message">
                No saved projects found. Create channels and click "Save" to create your first project.
              </div>
              <div v-else class="projects-list">
                <div
                  v-for="project in projectFiles.projects.value"
                  :key="project.filename"
                  class="project-item"
                  :class="{ active: project.filename === projectFiles.currentProject.value }"
                >
                  <div class="project-info">
                    <div class="project-name">{{ project.name }}</div>
                    <div class="project-meta">{{ project.modified }}</div>
                  </div>
                  <button
                    class="btn btn-secondary btn-sm"
                    @click="loadSelectedProject(project.filename)"
                    :disabled="project.filename === projectFiles.currentProject.value"
                  >
                    {{ project.filename === projectFiles.currentProject.value ? 'Current' : 'Load' }}
                  </button>
                </div>
              </div>
            </div>
          </div>

          <div class="discovery-footer">
            <button class="btn btn-secondary" @click="showProjectManager = false">Close</button>
          </div>
        </div>
      </div>
    </Transition>

    <!-- Save As Dialog -->
    <Transition name="modal">
      <div v-if="showSaveAsDialog" class="discovery-overlay" @click.self="showSaveAsDialog = false">
        <div class="save-as-dialog">
          <div class="discovery-header">
            <h3>Save Configuration As</h3>
            <button class="close-btn" @click="showSaveAsDialog = false">
              <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/>
              </svg>
            </button>
          </div>

          <div class="save-as-content">
            <div class="form-row">
              <label>Filename</label>
              <div class="filename-input">
                <input
                  type="text"
                  v-model="saveAsFilename"
                  placeholder="config_name"
                  @keyup.enter="saveAsFile"
                />
                <span class="extension">.ini</span>
              </div>
              <span class="form-hint">Enter a name for the configuration file</span>
            </div>
          </div>

          <div class="discovery-footer">
            <button class="btn btn-secondary" @click="showSaveAsDialog = false">Cancel</button>
            <button class="btn btn-primary" @click="saveAsFile" :disabled="!saveAsFilename.trim()">
              Save
            </button>
          </div>
        </div>
      </div>
    </Transition>

    <!-- Create Project Dialog -->
    <Transition name="modal">
      <div v-if="showCreateProjectDialog" class="discovery-overlay" @click.self="showCreateProjectDialog = false">
        <div class="save-as-dialog">
          <div class="discovery-header">
            <h3>Create New Project</h3>
            <button class="close-btn" @click="showCreateProjectDialog = false">
              <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/>
              </svg>
            </button>
          </div>

          <div class="save-as-content">
            <p class="dialog-message">No project is currently loaded. Create a new project to save your configuration.</p>
            <div class="form-row">
              <label>Project Name</label>
              <div class="filename-input">
                <input
                  type="text"
                  v-model="newProjectName"
                  placeholder="My Project"
                  @keyup.enter="createAndSaveProject"
                />
                <span class="extension">.json</span>
              </div>
              <span class="form-hint">Enter a name for your project</span>
            </div>
          </div>

          <div class="discovery-footer">
            <button class="btn btn-secondary" @click="showCreateProjectDialog = false">Cancel</button>
            <button
              class="btn btn-primary"
              @click="createAndSaveProject"
              :disabled="!newProjectName.trim() || isSaving"
            >
              {{ isSaving ? 'Creating...' : 'Create & Save' }}
            </button>
          </div>
        </div>
      </div>
    </Transition>

    <!-- Safety Actions Modal -->
    <Transition name="modal">
      <div v-if="showSafetyActionsModal" class="discovery-overlay" @click.self="showSafetyActionsModal = false">
        <div class="safety-actions-dialog">
          <div class="discovery-header">
            <h3>Safety Actions (ISA-18.2)</h3>
            <button class="close-btn" @click="showSafetyActionsModal = false">
              <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/>
              </svg>
            </button>
          </div>

          <div class="safety-actions-content">
            <!-- Auto-Execute Toggle -->
            <div class="safety-auto-execute">
              <label>
                <input
                  type="checkbox"
                  :checked="safety.autoExecuteSafetyActions.value"
                  @change="safety.setAutoExecuteSafetyActions(($event.target as HTMLInputElement).checked)"
                />
                Auto-execute safety actions on alarm trigger
              </label>
              <span class="form-hint">When disabled, alarms will display but won't trigger automatic responses</span>
            </div>

            <!-- Actions List -->
            <div class="safety-actions-list" v-if="!editingSafetyAction">
              <div class="safety-actions-header">
                <h4>Configured Actions</h4>
                <button class="btn btn-primary btn-sm" @click="startNewSafetyAction">
                  + Add Action
                </button>
              </div>

              <div v-if="Object.keys(safety.safetyActions.value).length === 0" class="empty-state">
                No safety actions configured. Add one to link alarms to automatic responses.
              </div>

              <div v-else class="actions-table">
                <div
                  v-for="(action, actionId) in safety.safetyActions.value"
                  :key="actionId"
                  class="action-row"
                  :class="{ disabled: !action.enabled }"
                >
                  <div class="action-info">
                    <span class="action-name">{{ action.name }}</span>
                    <span class="action-type">{{ action.type }}</span>
                    <span v-if="action.description" class="action-desc">{{ action.description }}</span>
                  </div>
                  <div class="action-controls">
                    <button class="btn btn-icon" @click="editSafetyAction(actionId as string)" title="Edit">
                      ✏️
                    </button>
                    <button class="btn btn-icon btn-danger" @click="deleteSafetyAction(actionId as string)" title="Delete">
                      🗑️
                    </button>
                  </div>
                </div>
              </div>
            </div>

            <!-- Edit/Add Form -->
            <div class="safety-action-form" v-if="editingSafetyAction">
              <h4>{{ isNewSafetyAction ? 'New Safety Action' : 'Edit Safety Action' }}</h4>

              <div class="form-row">
                <label>Name</label>
                <input type="text" v-model="editingSafetyAction.name" placeholder="e.g., Emergency Shutdown" />
              </div>

              <div class="form-row">
                <label>Description</label>
                <input type="text" v-model="editingSafetyAction.description" placeholder="Optional description" />
              </div>

              <div class="form-row">
                <label>Action Type</label>
                <select v-model="editingSafetyAction.type">
                  <option value="trip_system">Trip System (all outputs to safe state)</option>
                  <option value="stop_session">Stop Test Session</option>
                  <option value="stop_recording">Stop Recording</option>
                  <option value="set_output_safe">Set Specific Outputs to Safe State</option>
                  <option value="run_sequence">Run Safety Sequence</option>
                  <option value="custom">Custom MQTT Action</option>
                </select>
              </div>

              <!-- Conditional fields based on type -->
              <template v-if="editingSafetyAction.type === 'set_output_safe'">
                <div class="form-row">
                  <label>Output Channels</label>
                  <div class="checkbox-list">
                    <label v-for="ch in outputChannels" :key="ch.name" class="checkbox-item">
                      <input
                        type="checkbox"
                        :value="ch.name"
                        v-model="editingSafetyAction.outputChannels"
                      />
                      {{ ch.displayName }} ({{ ch.type }})
                    </label>
                  </div>
                </div>
                <div class="form-row-group">
                  <div class="form-row half">
                    <label>Digital Safe Value</label>
                    <select v-model.number="editingSafetyAction.safeValue">
                      <option :value="0">OFF (0)</option>
                      <option :value="1">ON (1)</option>
                    </select>
                  </div>
                  <div class="form-row half">
                    <label>Analog Safe Value</label>
                    <input type="number" v-model.number="editingSafetyAction.analogSafeValue" step="0.1" />
                  </div>
                </div>
              </template>

              <template v-if="editingSafetyAction.type === 'run_sequence'">
                <div class="form-row">
                  <label>Sequence ID</label>
                  <input type="text" v-model="editingSafetyAction.sequenceId" placeholder="sequence_id" />
                </div>
              </template>

              <template v-if="editingSafetyAction.type === 'custom'">
                <div class="form-row">
                  <label>MQTT Topic</label>
                  <input type="text" v-model="editingSafetyAction.mqttTopic" placeholder="nisystem/custom/action" />
                </div>
                <div class="form-row">
                  <label>MQTT Payload (JSON)</label>
                  <textarea v-model="editingSafetyAction.mqttPayload" placeholder="{}" rows="3"></textarea>
                </div>
              </template>

              <div class="form-row checkbox-row">
                <label>
                  <input type="checkbox" v-model="editingSafetyAction.enabled" />
                  Enabled
                </label>
              </div>

              <div class="form-actions">
                <button class="btn btn-secondary" @click="cancelEditSafetyAction">Cancel</button>
                <button class="btn btn-primary" @click="saveSafetyAction">
                  {{ isNewSafetyAction ? 'Create' : 'Save' }}
                </button>
              </div>
            </div>
          </div>
        </div>
      </div>
    </Transition>

    <!-- Unsaved Changes Dialog -->
    <Transition name="modal">
      <div v-if="showUnsavedChangesDialog" class="discovery-overlay">
        <div class="unsaved-dialog">
          <div class="discovery-header">
            <h3>Unsaved Changes</h3>
          </div>

          <div class="unsaved-content">
            <svg width="48" height="48" viewBox="0 0 24 24" fill="none" stroke="#f59e0b" stroke-width="2">
              <path d="M10.29 3.86L1.82 18a2 2 0 0 0 1.71 3h16.94a2 2 0 0 0 1.71-3L13.71 3.86a2 2 0 0 0-3.42 0z"/>
              <line x1="12" y1="9" x2="12" y2="13"/>
              <line x1="12" y1="17" x2="12.01" y2="17"/>
            </svg>
            <p>You have unsaved configuration changes.</p>
            <p class="hint">Would you like to save before continuing?</p>
          </div>

          <div class="unsaved-footer">
            <button class="btn btn-secondary" @click="handleUnsavedChanges('discard')">
              Discard
            </button>
            <button class="btn btn-secondary" @click="handleUnsavedChanges('cancel')">
              Cancel
            </button>
            <button class="btn btn-primary" @click="handleUnsavedChanges('save')">
              Save
            </button>
          </div>
        </div>
      </div>
    </Transition>

    <!-- Validation Report Modal -->
    <Transition name="modal">
      <div v-if="showValidationModal" class="discovery-overlay" @click.self="closeValidationModal">
        <div class="validation-dialog">
          <div class="discovery-header">
            <h3>Configuration Validation Report</h3>
            <button class="close-btn" @click="closeValidationModal">
              <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/>
              </svg>
            </button>
          </div>

          <div v-if="validationReport" class="validation-content">
            <!-- Summary -->
            <div class="validation-summary">
              <div class="summary-stat">
                <span class="stat-label">Total Channels:</span>
                <span class="stat-value">{{ validationReport.totalChannels }}</span>
              </div>
              <div class="summary-stat">
                <span class="stat-label">Valid Channels:</span>
                <span class="stat-value success">{{ validationReport.validChannels }}</span>
              </div>
              <div class="summary-stat">
                <span class="stat-label">Channels with Issues:</span>
                <span class="stat-value warning">{{ validationReport.totalChannels - validationReport.validChannels }}</span>
              </div>
              <div class="summary-stat">
                <span class="stat-label">Total Issues:</span>
                <span class="stat-value">{{ validationReport.issues.length }}</span>
              </div>
            </div>

            <!-- Issue breakdown -->
            <div class="issue-breakdown">
              <div class="breakdown-stat error">
                <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                  <circle cx="12" cy="12" r="10"/>
                  <line x1="15" y1="9" x2="9" y2="15"/>
                  <line x1="9" y1="9" x2="15" y2="15"/>
                </svg>
                {{ validationReport.issues.filter(i => i.severity === 'error').length }} Errors
              </div>
              <div class="breakdown-stat warning">
                <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                  <path d="M10.29 3.86L1.82 18a2 2 0 0 0 1.71 3h16.94a2 2 0 0 0 1.71-3L13.71 3.86a2 2 0 0 0-3.42 0z"/>
                  <line x1="12" y1="9" x2="12" y2="13"/>
                  <line x1="12" y1="17" x2="12.01" y2="17"/>
                </svg>
                {{ validationReport.issues.filter(i => i.severity === 'warning').length }} Warnings
              </div>
              <div class="breakdown-stat info">
                <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                  <circle cx="12" cy="12" r="10"/>
                  <line x1="12" y1="16" x2="12" y2="12"/>
                  <line x1="12" y1="8" x2="12.01" y2="8"/>
                </svg>
                {{ validationReport.issues.filter(i => i.severity === 'info').length }} Info
              </div>
            </div>

            <!-- Issues list -->
            <div v-if="validationReport.issues.length === 0" class="no-issues">
              <svg width="48" height="48" viewBox="0 0 24 24" fill="none" stroke="#22c55e" stroke-width="2">
                <path d="M22 11.08V12a10 10 0 1 1-5.93-9.14"/>
                <polyline points="22 4 12 14.01 9 11.01"/>
              </svg>
              <p>No issues found!</p>
              <p class="hint">All {{ validationReport.totalChannels }} channels passed validation.</p>
            </div>

            <div v-else class="issues-list">
              <div
                v-for="(issue, idx) in validationReport.issues"
                :key="idx"
                class="issue-item"
                :class="issue.severity"
              >
                <div class="issue-icon">
                  <svg v-if="issue.severity === 'error'" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                    <circle cx="12" cy="12" r="10"/>
                    <line x1="15" y1="9" x2="9" y2="15"/>
                    <line x1="9" y1="9" x2="15" y2="15"/>
                  </svg>
                  <svg v-else-if="issue.severity === 'warning'" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                    <path d="M10.29 3.86L1.82 18a2 2 0 0 0 1.71 3h16.94a2 2 0 0 0 1.71-3L13.71 3.86a2 2 0 0 0-3.42 0z"/>
                    <line x1="12" y1="9" x2="12" y2="13"/>
                    <line x1="12" y1="17" x2="12.01" y2="17"/>
                  </svg>
                  <svg v-else width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                    <circle cx="12" cy="12" r="10"/>
                    <line x1="12" y1="16" x2="12" y2="12"/>
                    <line x1="12" y1="8" x2="12.01" y2="8"/>
                  </svg>
                </div>
                <div class="issue-details">
                  <div class="issue-header">
                    <span class="issue-channel">{{ issue.channel }}</span>
                    <span class="issue-category">{{ issue.category }}</span>
                  </div>
                  <div class="issue-message">{{ issue.message }}</div>
                  <div v-if="issue.fix" class="issue-fix">Fix: {{ issue.fix }}</div>
                </div>
              </div>
            </div>
          </div>

          <div class="validation-footer">
            <button class="btn btn-primary" @click="closeValidationModal">Close</button>
          </div>
        </div>
      </div>
    </Transition>

    <!-- Import Preview Modal -->
    <Transition name="modal">
      <div v-if="showImportPreview" class="discovery-overlay" @click.self="cancelImport">
        <div class="import-preview-dialog">
          <div class="discovery-header">
            <h3>Import Preview</h3>
            <button class="close-btn" @click="cancelImport">
              <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/>
              </svg>
            </button>
          </div>

          <div v-if="importAnalysis" class="import-preview-content">
            <!-- Summary -->
            <div class="import-summary">
              <div class="summary-header">
                <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#3b82f6" stroke-width="2">
                  <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/>
                  <polyline points="7 10 12 15 17 10"/>
                  <line x1="12" y1="15" x2="12" y2="3"/>
                </svg>
                <div>
                  <h4>Importing {{ importAnalysis.totalChannels }} channel{{ importAnalysis.totalChannels !== 1 ? 's' : '' }}</h4>
                  <p class="summary-hint">Review the changes before confirming</p>
                </div>
              </div>

              <div class="import-stats">
                <div class="import-stat new">
                  <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                    <line x1="12" y1="5" x2="12" y2="19"/>
                    <line x1="5" y1="12" x2="19" y2="12"/>
                  </svg>
                  {{ importAnalysis.totalChannels }} Channels
                </div>
              </div>
            </div>

            <!-- Info notice: import replaces everything -->
            <div class="import-warnings" v-if="Object.keys(store.channels).length > 0">
              <div class="warning-section">
                <div class="warning-header">
                  <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="#f59e0b" stroke-width="2">
                    <path d="M10.29 3.86L1.82 18a2 2 0 0 0 1.71 3h16.94a2 2 0 0 0 1.71-3L13.71 3.86a2 2 0 0 0-3.42 0z"/>
                    <line x1="12" y1="9" x2="12" y2="13"/>
                    <line x1="12" y1="17" x2="12.01" y2="17"/>
                  </svg>
                  <strong>Current project ({{ Object.keys(store.channels).length }} channels) will be replaced</strong>
                </div>
              </div>
            </div>

            <!-- Backup notice -->
            <div class="backup-notice">
              <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="#3b82f6" stroke-width="2">
                <circle cx="12" cy="12" r="10"/>
                <line x1="12" y1="16" x2="12" y2="12"/>
                <line x1="12" y1="8" x2="12.01" y2="8"/>
              </svg>
              A backup of your current configuration will be created before import
            </div>
          </div>

          <div class="import-preview-footer">
            <button class="btn btn-secondary" @click="cancelImport">Cancel</button>
            <button
              class="btn btn-primary"
              @click="confirmImport"
            >
              Confirm Import
            </button>
          </div>
        </div>
      </div>
    </Transition>
  </div>
</template>

<style scoped>
.config-tab {
  display: flex;
  flex-direction: column;
  height: 100%;
  background: var(--bg-primary);
}

/* Signal Type Header Row - spans all columns, fixed in thead */
.signal-type-row .signal-type-header {
  text-align: left;
  font-size: 0.7rem;
  font-weight: 500;
  text-transform: uppercase;
  letter-spacing: 1px;
  color: var(--text-muted);
  background: var(--bg-secondary);
  padding: 6px 8px;
  border-bottom: 1px solid var(--bg-widget);
}

/* Channel Type Tabs Row (tabs + status) */
.type-tabs-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 6px 12px;
  background: var(--bg-secondary);
  border-bottom: 1px solid var(--border-color);
}

.type-tabs {
  display: flex;
  gap: 2px;
  overflow-x: auto;
}

/* Compact Status Bar (right side of tabs) */
.status-compact {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 0.65rem;
}

.status-item {
  padding: 3px 8px;
  border-radius: 3px;
  font-weight: 500;
}

.status-item.channels {
  background: var(--bg-surface);
  color: var(--text-secondary);
}

.status-item.mqtt {
  background: var(--indicator-danger-bg);
  color: var(--indicator-danger-text);
}

.status-item.mqtt.connected {
  background: var(--indicator-success-bg);
  color: var(--indicator-success-text);
}

.type-tab {
  display: flex;
  align-items: center;
  gap: 6px;
  padding: 6px 12px;
  background: transparent;
  border: 1px solid transparent;
  border-radius: 4px;
  color: var(--text-muted);
  font-size: 0.7rem;
  font-weight: 600;
  cursor: pointer;
  white-space: nowrap;
  transition: all 0.2s;
}

.type-tab:hover {
  background: var(--bg-widget);
  color: var(--text-secondary);
}

.type-tab.active {
  background: var(--color-accent-bg);
  border-color: var(--color-accent);
  color: var(--color-accent-light);
}

.tab-icon {
  font-size: 1rem;
  /* Idle (no channels of this type): desaturated + dimmed so it reads as gray,
     for both emoji glyphs (grayscale filter) and text-symbol glyphs (color). */
  color: var(--text-muted);
  filter: grayscale(1);
  opacity: 0.5;
  transition: filter 0.2s ease, opacity 0.2s ease, color 0.2s ease, transform 0.2s ease;
}

/* In use (≥1 configured channel): bring the icon to life — full color emoji,
   accent-tinted symbol glyphs, and a touch of lift. Per-type overrides below
   give certain signal types their own color. Note: selecting an empty tab does
   NOT colorize its icon — only actual usage does. */
.type-tab.in-use .tab-icon {
  color: var(--color-accent-light);
  filter: none;
  opacity: 1;
}

.type-tab.in-use:hover .tab-icon {
  transform: scale(1.12);
}

/* Per-type icon colors (applied only when in use). These intentionally match
   the TYPE-badge palette below so the toolbar and table read consistently. */
.type-tab.in-use[data-type="thermocouple"] .tab-icon {
  color: #ef4444; /* red — thermocouple */
}

.type-tab.in-use[data-type="rtd"] .tab-icon {
  color: #ea580c; /* orange-red — RTD (warmer than TC) */
}

.type-tab.in-use[data-type="current_input"] .tab-icon {
  color: #eab308; /* yellow — current in (mA-IN) */
}

.type-tab.in-use[data-type="current_output"] .tab-icon {
  color: #ca8a04; /* darker yellow — current out (mA-OUT) */
}

.type-tab.in-use[data-type="voltage_output"] .tab-icon {
  color: #a855f7; /* purple — voltage output */
}

.type-tab.in-use[data-type="counter"] .tab-icon {
  color: #22c55e; /* green — counter */
}

.type-tab.in-use[data-type="modbus"] .tab-icon {
  color: #64748b; /* slate — modbus */
}

.type-tab.in-use[data-type="digital_input"] .tab-icon {
  color: #38bdf8; /* light blue — DI */
}

.type-tab.in-use[data-type="digital_output"] .tab-icon {
  color: #1d4ed8; /* darker blue — DO */
}

/* Actions Bar */
.actions-bar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 8px 16px;
  background: var(--bg-secondary);
  border-bottom: 1px solid var(--border-color);
}

.search-box {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 6px 12px;
  background: var(--bg-widget);
  border: 1px solid var(--border-color);
  border-radius: 4px;
  color: var(--text-muted);
}

.search-input {
  background: transparent;
  border: none;
  color: var(--text-primary);
  font-size: 0.85rem;
  width: 200px;
  outline: none;
}

.search-input::placeholder {
  color: var(--text-dim);
}

.sort-box {
  display: flex;
  align-items: center;
  gap: 6px;
  padding: 6px 10px;
  background: var(--bg-widget);
  border: 1px solid var(--border-color);
  border-radius: 4px;
  color: var(--text-muted);
}

.sort-select {
  background: transparent;
  border: none;
  color: var(--text-primary);
  font-size: 0.85rem;
  outline: none;
  cursor: pointer;
}

.sort-select option {
  background: var(--bg-widget);
  color: var(--text-primary);
}

.sort-dir-btn {
  background: transparent;
  border: 1px solid var(--border-color);
  border-radius: 3px;
  color: var(--text-primary);
  font-size: 0.72rem;
  font-weight: 600;
  padding: 2px 6px;
  cursor: pointer;
  white-space: nowrap;
}

.sort-dir-btn:hover {
  border-color: var(--color-accent);
  color: var(--color-accent);
}

/* Main Content */
.main-content {
  display: flex;
  flex: 1;
  width: 100%;
  overflow: hidden;
}

/* Table Container — scrollable wrapper with sticky header */
.table-container {
  flex: 1;
  min-width: 0;  /* allow shrinking so the sidebar gets its 380px on the right */
  overflow-y: auto;
  overflow-x: auto;  /* horizontal scroll for wide tables (output/CTR tabs) when
                       sidebar is open — silent clipping would otherwise hide
                       ALARM/CONFIG columns behind the sidebar */
  padding: 0 16px;
  transition: flex 0.3s;
  scrollbar-width: thin;
  scrollbar-color: var(--border-color) var(--bg-primary);
}

.table-container::-webkit-scrollbar {
  width: 8px;
}

.table-container::-webkit-scrollbar-track {
  background: var(--bg-primary);
}

.table-container::-webkit-scrollbar-thumb {
  background: var(--border-color);
  border-radius: 4px;
}

.table-container::-webkit-scrollbar-thumb:hover {
  background: var(--border-light);
}

.table-container.with-panel {
  /* Fill ALL space the fixed-width panel doesn't use. flex-grow must be >= 1
   * here: a value < 1 (was 0.6) only claims that fraction of the free space,
   * leaving a blank gap between the table and the docked panel. */
  flex: 1;
}

/* Fills the scroll container so the table (width:100%) stretches to the window;
   the inline min-width floors it and triggers horizontal scroll when narrow. */
.table-min-wrap {
  width: 100%;
}

.channel-table {
  width: 100%;
  border-collapse: separate;
  border-spacing: 0;
  font-size: 0.75rem;
  /* auto (not fixed): every column sizes to its own content, so no column is ever
     narrower than the text inside it. DESCRIPTION is the flex column (width:100%)
     that soaks up spare width, and shrinks/scrolls first when the window narrows.
     The wrapper's min-width keeps columns comfortably wide and forces horizontal
     scroll instead of crushing anything. */
  table-layout: auto;
}

.channel-table thead th {
  position: sticky;
  top: 0;
  z-index: 2;
}

/* Signal type header row sticks at top */
.channel-table thead .signal-type-row th {
  z-index: 3;
}

/* Column headers offset below signal-type-row when it's present */
.channel-table thead .column-headers-row.has-signal-row th {
  top: 25px;
}

/* Column headers — resizable via drag handle on right edge */
.column-headers-row th {
  background: var(--bg-secondary);
  padding: 8px 6px;
  text-align: left;
  font-weight: 600;
  color: var(--text-secondary);
  border-bottom: 2px solid var(--border-color);
  white-space: nowrap;
  overflow: hidden;
  position: relative;
}
.column-headers-row th .col-resize-handle {
  position: absolute;
  right: -3px;        /* extend past the column edge for easier grabbing */
  top: 0;
  bottom: 0;
  width: 10px;        /* wider hit area (was 5px) */
  cursor: col-resize;
  background: transparent;
  z-index: 10;        /* above sticky headers */
  user-select: none;
  -webkit-user-select: none;
  touch-action: none; /* prevents browser default touch/drag interference */
}
.column-headers-row th .col-resize-handle:hover,
.column-headers-row th .col-resize-handle.dragging {
  background: var(--accent-color, #3b82f6);
  opacity: 0.6;
}
/* Disable text selection on header during drag */
.column-headers-row.resizing,
.column-headers-row.resizing th {
  user-select: none;
  -webkit-user-select: none;
}

/* When signal type row is present, column headers are offset via sticky top (see above) */

/* CONFIG column - normal column like the others */
.column-headers-row th.col-actions {
  /* Right-justified so the label sits over the action buttons, which are
     grouped to the right of the cell (.row-actions justify-content: flex-end). */
  text-align: right;
  width: 120px;
  min-width: 120px;
}

.channel-table td {
  padding: 6px;
  border-bottom: 1px solid var(--bg-widget);
  color: var(--text-bright);
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

/* Combined actions cell (alarm + status icons + configure + delete) */
.channel-table td.col-actions {
  text-align: center;
  width: 120px;
  min-width: 120px;
}

/* Group all the row's action buttons/icons together on the right. */
.row-actions {
  display: flex;
  align-items: center;
  justify-content: flex-end;
  gap: 2px;
}

.channel-row {
  cursor: pointer;
}

.channel-row td {
  background: var(--bg-secondary);
  transition: background 0.15s;
}

.channel-row.even-row td {
  background: var(--bg-widget);
}

.channel-row:hover td {
  background: var(--bg-hover);
}

.channel-row.selected td {
  background: var(--color-accent-bg);
}

.channel-row.warning td {
  background: rgba(251, 191, 36, 0.1);
}

.channel-row.alarm td {
  background: rgba(239, 68, 68, 0.15);
}

/* Column styling */
/* Selection checkbox column: tight and identical header-to-row on every tab.
   The combined th/td selector (0,2,1) outranks `.column-headers-row th` and
   `.channel-table td` (both 0,1,1), so width, centering AND padding stay
   consistent — otherwise the header kept text-align:left and 6px padding while
   the rows were centered, and the 40px colgroup flexed differently per tab. */
.channel-table th.col-select,
.channel-table td.col-select {
  width: 26px;
  min-width: 26px;
  text-align: center;
  padding-left: 2px;
  padding-right: 2px;
}
.col-enable { text-align: center; }
.col-tag { font-family: 'JetBrains Mono', monospace; font-size: 0.75rem; font-weight: 600; }
.col-actions { width: 50px; text-align: center; }

/* Batch selection styling */
.channel-row.batch-selected td {
  background: rgba(59, 130, 246, 0.15);
}

.channel-row.batch-selected:hover td {
  background: rgba(59, 130, 246, 0.25);
}

/* Batch action bar */
/* Compact vertical toolbar — sits to the left of the table as a flex item in
   .main-content (a row). align-self: flex-start keeps it hugging its content
   instead of stretching to the full table height; flex: 0 0 auto stops it from
   growing/shrinking. Buttons stack vertically and fill the narrow box. */
.batch-action-bar {
  display: flex;
  flex-direction: column;
  align-items: stretch;
  align-self: flex-start;
  flex: 0 0 auto;
  width: 140px;
  gap: 6px;
  padding: 8px;
  margin: 0 12px 0 16px;
  background: var(--bg-surface);
  border: 1px solid var(--border, #334155);
  border-radius: 6px;
}

.batch-count {
  font-size: 0.8rem;
  font-weight: 600;
  color: var(--color-accent-light);
  text-align: center;
  margin-bottom: 4px;
}

.btn-sm {
  padding: 4px 10px;
  font-size: 0.75rem;
  border-radius: 4px;
  background: var(--bg-hover);
  border: 1px solid var(--border, #475569);
  color: var(--text-secondary, #94a3b8);
  cursor: pointer;
  transition: all 0.15s;
}

.btn-sm:hover:not(:disabled) {
  background: var(--border-heavy);
  color: var(--text-primary, #e2e8f0);
}

.btn-sm.btn-danger {
  color: var(--color-error-light);
}

.btn-sm.btn-danger:hover:not(:disabled) {
  background: rgba(239, 68, 68, 0.2);
  border-color: rgba(239, 68, 68, 0.3);
}

.btn-sm:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}


/* Type Badge */
.type-badge {
  display: inline-block;
  padding: 2px 6px;
  border-radius: 3px;
  font-size: 0.65rem;
  font-weight: 700;
}

/* Single source of truth for TYPE badge colors. Palette is aligned with the
   toolbar type-tab icon colors so the table and toolbar read consistently.
   Warm/light backgrounds (yellow, green) use dark text for legibility. */
.type-badge.thermocouple { background: #ef4444; color: #fff; }             /* Red — TC */
.type-badge.rtd { background: #ea580c; color: #fff; }                      /* Orange-red — RTD (warmer than TC) */
.type-badge.voltage { background: #4f46e5; color: var(--text-primary); }   /* Indigo — V-IN */
.type-badge.voltage_input { background: #4f46e5; color: var(--text-primary); }  /* Indigo (same as voltage) */
.type-badge.analog_input { background: #4f46e5; color: var(--text-primary); }   /* Indigo (legacy = V-IN) */
.type-badge.current { background: #eab308; color: #1c1917; }               /* Yellow — mA-IN */
.type-badge.current_input { background: #eab308; color: #1c1917; }         /* Yellow (same as current) */
.type-badge.current_output { background: #ca8a04; color: #1c1917; }        /* Darker yellow — mA-OUT */
.type-badge.voltage_output { background: #a855f7; color: #fff; }           /* Purple — V-OUT */
.type-badge.analog_output { background: #a855f7; color: #fff; }            /* Purple (legacy = V-OUT) */
.type-badge.counter { background: #22c55e; color: #1c1917; }               /* Green — CTR */
.type-badge.modbus_register { background: #64748b; color: #fff; }          /* Slate — Modbus */
.type-badge.modbus_coil { background: #64748b; color: #fff; }              /* Slate — Modbus */
.type-badge.strain { background: #c026d3; color: var(--text-primary); }    /* Fuchsia — STR */
.type-badge.iepe { background: #db2777; color: var(--text-primary); }      /* Pink — IEPE */
.type-badge.digital_input { background: #38bdf8; color: #1c1917; }         /* Light blue — DI */
.type-badge.digital_output { background: #1d4ed8; color: #fff; }           /* Darker blue — DO */
.type-badge.resistance { background: #3f3f46; color: #d4d4d8; }            /* Zinc — resistance */
/* Bidirectional DIO (discovery tree, before a direction is chosen) — split DI/DO blue */
.type-badge.dio { background: linear-gradient(90deg, #38bdf8 50%, #1d4ed8 50%); color: #fff; text-shadow: 0 0 2px #000; }

/* Bidirectional DIO line in the table: outlined "DIO" marker + DI/DO selector
   that keeps the normal DI/DO badge color of the current direction. */
.dio-type {
  display: inline-flex;
  align-items: center;
  gap: 3px;
  white-space: nowrap;
}
.dio-tag {
  display: inline-block;
  padding: 1px 4px;
  border: 1px solid #38bdf8;
  border-radius: 3px;
  color: #38bdf8;
  font-size: 0.6rem;
  font-weight: 700;
  line-height: 1.2;
  vertical-align: middle;
}
.dio-select {
  border: none;
  cursor: pointer;
  font-family: inherit;
  appearance: auto;
}
.dio-select:disabled {
  cursor: default;
  opacity: 1;
}
.dio-select option {
  background: var(--bg-secondary, #1e1e1e);
  color: var(--text-primary, #fff);
}

/* Numeric column centering (ALL tab) */
.channel-table td.col-numeric {
  text-align: center;
}
.channel-table td.col-numeric .inline-input {
  text-align: center;
}

/* Value Cell */
.channel-table td.col-value {
  text-align: right;
}
.col-value .value {
  font-family: 'JetBrains Mono', monospace;
  font-weight: 600;
}

.col-value .unit {
  margin-left: 4px;
  font-size: 0.65rem;
  color: var(--text-muted);
}

.col-value.warning .value { color: #fbbf24; }
.col-value.alarm .value { color: var(--color-error); }

/* Raw/Scaled value columns */
.col-value.raw {
  font-family: 'JetBrains Mono', monospace;
  font-size: 0.75rem;
  color: var(--text-secondary);
}

.col-value.scaled {
  font-family: 'JetBrains Mono', monospace;
  font-size: 0.75rem;
  font-weight: 600;
  color: var(--color-accent-light);
}

.col-value.scaled.warning { color: #fbbf24; }
.col-value.scaled.alarm { color: var(--color-error); }

/* Error status styles for channel values */
.col-value.stale .value {
  color: var(--text-muted);
}

.col-value.disconnected .value {
  color: var(--color-warning);
  font-style: italic;
}

.col-value.open-tc .value {
  color: var(--color-error-dark);
  font-style: italic;
}

.col-value.overflow .value {
  color: var(--color-accent-light);
  font-style: italic;
}

/* Row-level error indicators */
.channel-row.stale td {
  background: rgba(107, 114, 128, 0.1);
}

.channel-row.disconnected td {
  background: rgba(249, 115, 22, 0.1);
}

.channel-row.disconnected {
  border-left: 3px solid var(--color-warning);
}

.channel-row.open-tc td {
  background: rgba(220, 38, 38, 0.1);
}

.channel-row.open-tc {
  border-left: 3px solid var(--color-error-dark);
}

.channel-row.overflow td {
  background: rgba(168, 85, 247, 0.1);
}

.channel-row.overflow {
  border-left: 3px solid var(--color-accent-light);
}

.digital-state {
  /* Fixed width sized for the wider "OFF" so the badge doesn't shrink on "ON". */
  display: inline-block;
  box-sizing: border-box;
  min-width: 40px;
  text-align: center;
  padding: 2px 8px;
  border-radius: 3px;
  font-weight: 600;
  font-size: 0.7rem;
  background: var(--btn-secondary-bg);
  color: var(--text-secondary);
}

.digital-state.on {
  background: var(--indicator-success-bg);
  color: var(--color-success);
}

/* Digital-output toggle: outline bulb when OFF, glowing yellow bulb when ON. */
.do-toggle-btn {
  background: transparent;
  border: 1px solid var(--border, #475569);
  color: var(--text-muted, #64748b);
  border-radius: 4px;
  padding: 3px 5px;
  margin-right: 6px;
  cursor: pointer;
  vertical-align: middle;
  display: inline-flex;
  align-items: center;
  transition: background-color 0.15s ease, color 0.15s ease, border-color 0.15s ease;
}
.do-toggle-btn:hover:not(:disabled) { background: var(--bg-hover); }
.do-toggle-btn:disabled {
  opacity: 0.4;
  cursor: not-allowed;
}
.do-toggle-btn.on {
  color: #fbbf24;
  background: rgba(251, 191, 36, 0.12);
  border-color: rgba(251, 191, 36, 0.4);
}
.do-toggle-btn.on svg path {
  fill: rgba(251, 191, 36, 0.25);
}

/* Digital state cell: center the DI badge / DO toggle under the VALUE column,
   matching the analog value cells (was left-justified). */
.channel-table td.col-value.col-value-digital {
  text-align: right;
}

/* Config Button */
.config-btn {
  background: transparent;
  border: none;
  color: var(--text-muted);
  cursor: pointer;
  padding: 4px;
  border-radius: 4px;
}

.config-btn:hover {
  background: var(--border-color);
  color: var(--text-primary);
}

/* Inline Modbus write-value input in the actions cell */
.modbus-write-value {
  width: 64px;
  margin-right: 4px;
  vertical-align: middle;
}

/* One-time Modbus write (FC6) trigger button */
.trigger-btn {
  background: transparent;
  border: none;
  color: var(--color-accent, #4a9eff);
  cursor: pointer;
  padding: 4px;
  border-radius: 4px;
}

.trigger-btn:hover:not(:disabled) {
  background: var(--color-accent, #4a9eff);
  color: #fff;
}

.trigger-btn:disabled {
  opacity: 0.4;
  cursor: not-allowed;
}

/* Inline Editable Cells */
.editable-cell {
  cursor: default;
}

.editable-cell select {
  background: var(--bg-secondary);
  border: 1px solid transparent;
  border-radius: 3px;
  color: var(--text-bright);
  font-size: 0.75rem;
  padding: 2px 4px;
  cursor: pointer;
  max-width: 100%;
}

.editable-cell select:hover:not(:disabled) {
  border-color: var(--color-accent);
}

.editable-cell select:focus {
  outline: none;
  border-color: var(--color-accent);
  background: var(--bg-widget);
}

.editable-cell select:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.inline-input {
  background: var(--bg-secondary);
  border: 1px solid transparent;
  border-radius: 3px;
  color: var(--text-bright);
  font-size: 0.75rem;
  padding: 2px 4px;
  width: 100%;
}

.inline-input.narrow {
  width: 60px;
  text-align: right;
}

.inline-input:hover:not(:disabled) {
  border-color: var(--color-accent);
}

.inline-input:focus {
  outline: none;
  border-color: var(--color-accent);
  background: var(--bg-widget);
}

.inline-input:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.inline-input[type="number"] {
  max-width: 70px;
}

.inline-select {
  background: var(--bg-secondary);
  border: 1px solid transparent;
  border-radius: 3px;
  color: var(--text-bright);
  font-size: 0.75rem;
  padding: 2px 4px;
  width: 100%;
  cursor: pointer;
}

.inline-select:hover:not(:disabled) {
  border-color: var(--color-accent);
}

.inline-select:focus {
  outline: none;
  border-color: var(--color-accent);
  background: var(--bg-widget);
}

.inline-select:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.inline-select option {
  background: var(--bg-widget);
  color: var(--text-bright);
}

.inline-select option:disabled,
.inline-select option.option-in-use {
  color: var(--text-dim);
  font-style: italic;
}

/* Channel select - monospace for cDAQ paths */
.col-channel .inline-select {
  font-family: 'JetBrains Mono', monospace;
  font-size: 0.7rem;
}

/* Invisible width-sizer for the CHANNEL column. Zero height + hidden so it never
   shows, but its (nowrap) text width sets the column's min-content, guaranteeing
   the full physical-channel path is always visible in the select. Must mirror the
   select's font exactly, and reserve room for the select's padding + dropdown
   arrow so the visible text isn't clipped by the control chrome. */
.channel-sizer {
  display: block;
  height: 0;
  overflow: hidden;
  visibility: hidden;
  white-space: nowrap;
  font-family: 'JetBrains Mono', monospace;
  font-size: 0.7rem;
  padding-right: 38px;
}

/* Same width-sizer trick for the TAG column (see .channel-sizer). Mirrors the
   tag input's font (monospace .75rem/600) and reserves the input's padding so
   the column can never shrink below the full tag name. */
.tag-sizer {
  display: block;
  height: 0;
  overflow: hidden;
  visibility: hidden;
  white-space: nowrap;
  font-family: 'JetBrains Mono', monospace;
  font-size: 0.75rem;
  font-weight: 600;
  padding-right: 16px;
}

/* Channel input - monospace for cDAQ paths */
.col-channel .inline-input {
  font-family: 'JetBrains Mono', monospace;
  font-size: 0.7rem;
}

/* Read-only derived Modbus path ([device]:[slave]:[FC]:[reg]) */
.modbus-channel-path {
  display: block;
  font-family: 'JetBrains Mono', monospace;
  font-size: 0.7rem;
  color: var(--text-secondary, #94a3b8);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

/* Description input - full width */
.col-description .inline-input {
  /* Description is the flex column: keep the input's own floor small so the
     column can shrink and absorb the window scrunch. The real floor (where
     horizontal scroll kicks in) lives on .table-min-wrap, not here. */
  min-width: 60px;
  width: 100%;
}

/* Tag input - monospace for tag names */
.col-tag .inline-input {
  font-family: 'JetBrains Mono', monospace;
  font-size: 0.7rem;
  font-weight: 600;
  color: var(--color-accent-light);
}

.col-tag .inline-input:focus {
  color: var(--color-accent-light);
}

.editable-cell input[type="checkbox"] {
  cursor: pointer;
}

.editable-cell input[type="checkbox"]:disabled {
  cursor: not-allowed;
}

.scaling-badge {
  display: inline-block;
  padding: 2px 6px;
  border-radius: 3px;
  font-size: 0.65rem;
  font-weight: 600;
  background: var(--color-accent-bg);
  color: var(--color-accent-light);
}

.scaling-badge.off {
  background: var(--btn-secondary-bg);
  color: var(--text-secondary);
}

/* Config Panel — always docked to the right edge of .main-content. The
 * margin-left:auto + flex-shrink:0 combo guarantees the panel claims a
 * 380px slot at the right regardless of any other siblings .main-content
 * may render conditionally (Modbus/REST/OPC-UA device configs, batch
 * action bar, etc.) on other type tabs. */
.config-panel {
  width: 0;
  flex-shrink: 0;
  /* NOTE: no `margin-left: auto` — an auto margin on a flex sibling eats the free
     space, stopping .table-container (flex:1) from growing to fill the width. The
     panel is the last child and flex-shrink:0, so it stays docked right anyway. */
  overflow: hidden;
  background: var(--bg-secondary);
  border-left: 1px solid var(--border-color);
  display: flex;
  flex-direction: column;
  transition: width 0.3s;
}

.config-panel.visible {
  width: 380px;
}

.panel-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 12px 16px;
  border-bottom: 1px solid var(--border-color);
}

.panel-header h3 {
  margin: 0;
  font-size: 0.9rem;
  color: var(--text-primary);
}

.close-btn {
  background: transparent;
  border: none;
  color: var(--text-muted);
  cursor: pointer;
  padding: 4px;
}

.close-btn:hover {
  color: var(--text-primary);
}

.panel-content {
  flex: 1;
  overflow-y: auto;
  padding: 16px;
}

.config-section {
  margin-bottom: 20px;
}

.config-section h4 {
  margin: 0 0 12px;
  padding-bottom: 8px;
  border-bottom: 1px solid var(--border-color);
  font-size: 0.8rem;
  color: var(--color-accent-light);
  text-transform: uppercase;
}

.form-row {
  margin-bottom: 12px;
}

.form-row label {
  display: block;
  font-size: 0.75rem;
  color: var(--text-secondary);
  margin-bottom: 4px;
}

.form-row input,
.form-row select {
  width: 100%;
  padding: 8px;
  background: var(--bg-widget);
  border: 1px solid var(--border-color);
  border-radius: 4px;
  color: var(--text-primary);
  font-size: 0.85rem;
}

.form-row input:focus,
.form-row select:focus {
  outline: none;
  border-color: var(--color-accent);
}

/* Read-only derived field (e.g. Modbus channel path) */
.form-row input.readonly-input {
  font-family: 'JetBrains Mono', monospace;
  color: var(--text-muted);
  background: var(--bg-primary);
  cursor: default;
}

.input-disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

.form-row-group {
  display: flex;
  gap: 12px;
}

.form-row.half {
  flex: 1;
}

.checkbox-row label {
  display: flex;
  align-items: center;
  gap: 8px;
  cursor: pointer;
}

.checkbox-row input[type="checkbox"] {
  width: auto;
  accent-color: var(--color-accent);
}

.scaling-info {
  font-size: 0.7rem;
  color: var(--text-muted);
  margin-bottom: 12px;
  padding: 8px;
  background: var(--bg-widget);
  border-radius: 4px;
}

.scaling-preview {
  margin-top: 12px;
  padding: 12px;
  background: var(--bg-secondary);
  border: 1px solid var(--border-color);
  border-radius: 6px;
}

.scaling-preview h5 {
  margin: 0 0 8px 0;
  font-size: 0.75rem;
  color: var(--color-accent);
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.preview-row {
  display: flex;
  justify-content: space-between;
  padding: 4px 0;
  font-size: 0.8rem;
  border-bottom: 1px dashed var(--border-color);
}

.preview-row:last-of-type {
  border-bottom: none;
}

.preview-label {
  color: var(--text-secondary);
  font-family: 'Fira Code', monospace;
}

.preview-value {
  color: var(--color-success);
  font-weight: 600;
  font-family: 'Fira Code', monospace;
}

.preview-formula {
  margin-top: 8px;
  padding-top: 8px;
  border-top: 1px solid var(--border-color);
  font-size: 0.7rem;
  color: var(--text-secondary);
  font-family: 'Fira Code', monospace;
}

.panel-footer {
  display: flex;
  gap: 8px;
  justify-content: flex-end;
  padding: 12px 16px;
  border-top: 1px solid var(--border-color);
}

.btn {
  padding: 8px 16px;
  border: none;
  border-radius: 4px;
  font-size: 0.85rem;
  font-weight: 500;
  cursor: pointer;
}

.btn-secondary {
  background: var(--btn-secondary-bg);
  color: var(--text-primary);
}

.btn-secondary:hover {
  background: var(--btn-secondary-hover);
}

.btn-primary {
  background: var(--color-accent);
  color: var(--text-primary);
}

.btn-primary:hover {
  background: var(--color-accent-dark);
}

/* Disabled buttons (e.g. panel Apply when not in Edit mode) */
.btn:disabled {
  opacity: 0.45;
  cursor: not-allowed;
}

.btn:disabled:hover {
  background: var(--color-accent);  /* cancel the hover brighten while disabled */
}

.btn-secondary:disabled:hover {
  background: var(--btn-secondary-bg);
}

/* Empty State */
.empty-row td {
  padding: 40px;
}

.empty-state {
  text-align: center;
  color: var(--text-dim);
}

/* Add Channel Row */
.add-channel-row {
  cursor: pointer;
  transition: background 0.15s;
}

.add-channel-row:hover {
  background: var(--bg-hover);
}

.add-channel-row td {
  border-bottom: none;
}

.add-channel-cell {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 10px 0;
  color: var(--color-accent-light);
  font-size: 0.8rem;
}

.add-channel-cell svg {
  opacity: 0.7;
}

.add-channel-row:hover .add-channel-cell {
  color: var(--color-accent-light);
}

.add-channel-row:hover .add-channel-cell svg {
  opacity: 1;
}

/* Add Channel Hint Row (ALL tab) */
.add-channel-hint-row td {
  border-bottom: none;
}

.add-channel-hint {
  padding: 10px 0;
  color: var(--text-dim);
  font-size: 0.8rem;
  font-style: italic;
  text-align: center;
}

/* Simulation Mode Banner */
.sim-banner {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  padding: 6px 16px;
  background: var(--indicator-sim-bg);
  color: var(--color-warning);
  font-size: 0.75rem;
  font-weight: 500;
}

.sim-icon {
  font-size: 0.85rem;
}

/* Checkbox styling */
input[type="checkbox"] {
  accent-color: var(--color-accent);
}

/* Actions Bar Enhanced */
.actions-bar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 8px 16px;
  background: var(--bg-secondary);
  border-bottom: 1px solid var(--border-color);
}

.left-actions {
  display: flex;
  align-items: center;
  gap: 8px;
  flex-wrap: wrap;
}

.right-info {
  display: flex;
  align-items: center;
  gap: 16px;
}

.action-btn {
  display: flex;
  align-items: center;
  gap: 5px;
  padding: 5px 10px;
  background: var(--bg-widget);
  border: 1px solid var(--border-color);
  border-radius: 4px;
  color: var(--text-secondary);
  font-size: 0.7rem;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.2s;
  white-space: nowrap;
}

.action-btn.icon-btn {
  padding: 5px 8px;
}

.action-btn svg {
  flex-shrink: 0;
}

.action-btn:hover:not(:disabled) {
  background: var(--border-color);
  color: var(--text-primary);
  border-color: var(--color-accent);
}

.action-btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

/* Primary buttons (green) - constructive actions: Add, Save */
.action-btn.primary {
  background: #166534;
  border-color: var(--color-success);
  /* These buttons have a dark fill in BOTH themes, so force light text.
     var(--text-primary) flips to near-black in light mode and was unreadable. */
  color: #fff;
}

.action-btn.primary:hover:not(:disabled) {
  background: #15803d;
  border-color: #4ade80;
}

.action-btn.primary.dirty,
.action-btn.dirty {
  animation: pulse-dirty 1.5s ease-in-out infinite;
}

@keyframes pulse-dirty {
  0%, 100% { box-shadow: 0 0 0 0 rgba(34, 197, 94, 0.4); }
  50% { box-shadow: 0 0 8px 2px rgba(34, 197, 94, 0.6); }
}

/* Accent buttons (blue) - send to hardware: Apply */
.action-btn.accent {
  background: #1e40af;
  border-color: var(--color-accent);
  color: #fff;  /* dark fill in both themes — keep text light for contrast */
}

.action-btn.accent:hover:not(:disabled) {
  background: #1d4ed8;
  border-color: var(--color-accent-light);
}

/* Out-of-sync indicator for Push button when cRIO config doesn't match */
.action-btn.out-of-sync {
  border-color: var(--color-warning-dark);
  animation: pulse-warning 2s infinite;
}

.action-btn.out-of-sync:hover:not(:disabled) {
  border-color: var(--color-warning);
}

.sync-badge {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  background: var(--color-warning-dark);
  color: #000;
  border-radius: 50%;
  width: 14px;
  height: 14px;
  font-size: 10px;
  font-weight: bold;
  margin-left: 4px;
}

@keyframes pulse-warning {
  0%, 100% { box-shadow: 0 0 0 0 rgba(245, 158, 11, 0.4); }
  50% { box-shadow: 0 0 0 4px rgba(245, 158, 11, 0); }
}

/* Warning buttons (orange) - safety/attention: Safety */
.action-btn.warning {
  background: var(--indicator-warning-bg);
  border-color: var(--color-warning-dark);
  color: var(--color-warning);
}

.action-btn.warning:hover:not(:disabled) {
  background: #92400e;
  border-color: var(--color-warning);
  color: #fef3c7;
}

/* Active state for toggle buttons */
.action-btn.active {
  background: var(--color-accent);
  color: #fff;  /* solid accent fill — light text reads in both themes */
  border-color: var(--color-accent-light);
}

.action-btn.active:hover:not(:disabled) {
  background: var(--color-accent-dark);
}

/* Limits toggle: fixed width so swapping "Limits ON" / "Limits OFF" doesn't
   resize the button (and shift the rest of the bar), and a dark-yellow fill
   when active to read as a distinct "limits live" state instead of the generic
   blue. The triple-class selector outranks .action-btn.active above. */
.action-btn.limits-btn {
  /* Must be >= the natural width of the WIDER label ("Limits OFF") so both
     states render at the same width and the toolbar doesn't shift on toggle. */
  min-width: 108px;
  justify-content: center;
}

/* Same fixed-width trick for Edit: sized for the wider "EDITING" label so
   toggling Edit -> EDITING doesn't push the rest of the toolbar right. */
.action-btn.edit-btn {
  min-width: 96px;
  justify-content: center;
}

.action-btn.limits-btn.active {
  background: #a16207;       /* amber-700 — dark yellow */
  border-color: #ca8a04;     /* amber-600 */
  color: #fff;
}

.action-btn.limits-btn.active:hover:not(:disabled) {
  background: #854d0e;       /* amber-800 */
  border-color: #eab308;     /* amber-500 */
}

/* No permission state */
.action-btn.no-permission {
  opacity: 0.6;
  border-color: var(--text-muted);
}

.action-btn.no-permission:hover {
  border-color: var(--color-warning-dark);
  color: var(--color-warning-dark);
}

.lock-badge {
  font-size: 0.7rem;
  margin-left: 4px;
}

.sim-mode-indicator {
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 0.7rem;
  font-weight: 600;
  padding: 4px 8px;
  border-radius: 3px;
  background: var(--indicator-warning-bg);
  color: var(--color-warning);
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.sim-mode-indicator svg {
  width: 14px;
  height: 14px;
  fill: currentColor;
}

.crio-status-indicator {
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 0.7rem;
  font-weight: 600;
  padding: 4px 8px;
  border-radius: 3px;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.crio-status-indicator.synced {
  background: #064e3b;
  color: #34d399;
}

.crio-status-indicator.out-of-sync {
  background: var(--indicator-warning-bg);
  color: var(--color-warning);
}

.crio-status-indicator.offline {
  background: var(--indicator-danger-bg);
  color: var(--color-error-light);
}

.crio-status-indicator svg {
  width: 12px;
  height: 12px;
  flex-shrink: 0;
}

/* Spinner */
.spinner {
  width: 14px;
  height: 14px;
  border: 2px solid var(--border-color);
  border-top-color: var(--color-accent);
  border-radius: 50%;
  animation: spin 0.8s linear infinite;
}

.spinner.large {
  width: 32px;
  height: 32px;
  border-width: 3px;
}

@keyframes spin {
  to { transform: rotate(360deg); }
}

/* Feedback Message */
.feedback-message {
  padding: 8px 16px;
  font-size: 0.8rem;
  font-weight: 500;
  text-align: center;
  /* Always reserve this row so showing/hiding a message never shifts the table.
     Idle = blank: transparent background + text. When a type class is applied
     the colored styles below win; removing it fades back to blank over 0.6s. */
  min-height: 1.2rem;
  line-height: 1.2rem;
  background: transparent;
  color: transparent;
  transition: background-color 0.6s ease, color 0.6s ease;
}

.feedback-message.success {
  background: var(--indicator-success-bg);
  color: var(--color-success);
}

.feedback-message.error {
  background: var(--indicator-danger-bg);
  color: var(--indicator-danger-text);
}

.feedback-message.info {
  background: var(--color-accent-bg);
  color: var(--color-accent-light);
}

.feedback-message.warning {
  background: var(--color-warning-bg);
  color: var(--color-warning);
}

.populating-banner {
  padding: 10px 16px;
  font-size: 0.85rem;
  font-weight: 500;
  text-align: center;
  background: var(--color-accent-bg);
  color: var(--color-accent-light);
  border-bottom: 1px solid var(--color-accent-border);
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
}

.populating-banner .spinner {
  width: 16px;
  height: 16px;
  border: 2px solid var(--color-accent-border);
  border-top-color: var(--color-accent-light);
  border-radius: 50%;
  animation: spin 0.8s linear infinite;
}

.fade-enter-active, .fade-leave-active {
  transition: opacity 0.3s;
}

.fade-enter-from, .fade-leave-to {
  opacity: 0;
}

/* Discovery Modal */
.discovery-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.7);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
}

.discovery-panel {
  width: 600px;
  max-height: 80vh;
  background: var(--bg-secondary);
  border: 1px solid var(--border-color);
  border-radius: 8px;
  display: flex;
  flex-direction: column;
}

.discovery-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 16px;
  border-bottom: 1px solid var(--border-color);
}

.discovery-header h3 {
  margin: 0;
  font-size: 1rem;
  color: var(--text-primary);
}

.discovery-content {
  flex: 1;
  overflow-y: auto;
  padding: 16px;
  min-height: 200px;
}

.discovery-toolbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 12px;
}

.discovery-count {
  font-size: 0.8rem;
  color: var(--text-secondary);
}

.discovery-actions {
  display: flex;
  gap: 12px;
}

.btn-link {
  background: none;
  border: none;
  color: var(--color-accent-light);
  font-size: 0.75rem;
  cursor: pointer;
}

.btn-link:hover {
  text-decoration: underline;
}

/* Quick Populate Banner */
.quick-populate-banner {
  display: flex;
  justify-content: space-between;
  align-items: center;
  background: linear-gradient(135deg, #1e3a5f 0%, #2d4a6f 100%);
  border: 1px solid var(--color-accent);
  border-radius: 8px;
  padding: 12px 16px;
  margin-bottom: 12px;
}

.quick-populate-banner .banner-text {
  color: var(--text-bright);
  font-size: 0.85rem;
}

.quick-populate-banner .banner-text strong {
  color: var(--color-accent-light);
}

.btn-success {
  display: flex;
  align-items: center;
  gap: 6px;
  background: #10b981;
  color: white;
  border: none;
  padding: 8px 16px;
  border-radius: 6px;
  font-size: 0.85rem;
  font-weight: 500;
  cursor: pointer;
  transition: background 0.2s;
}

.btn-success:hover {
  background: #059669;
}

.smart-name-preview {
  color: #10b981;
  font-size: 0.75rem;
  font-family: 'JetBrains Mono', monospace;
  margin-left: 8px;
}

.discovery-list {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.discovery-item {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 10px 12px;
  background: var(--bg-widget);
  border: 1px solid transparent;
  border-radius: 4px;
  cursor: pointer;
  transition: all 0.2s;
}

.discovery-item:hover {
  background: var(--border-color);
}

.discovery-item.selected {
  border-color: var(--color-accent);
  background: var(--color-accent-bg);
}

.discovery-item input[type="checkbox"] {
  width: 16px;
  height: 16px;
}

.channel-info {
  flex: 1;
}

.channel-physical {
  font-family: 'JetBrains Mono', monospace;
  font-size: 0.85rem;
  color: var(--text-primary);
  margin-bottom: 4px;
}

.channel-details {
  display: flex;
  align-items: center;
  gap: 8px;
}

.module-name {
  font-size: 0.7rem;
  color: var(--text-muted);
}

.discovery-footer {
  display: flex;
  gap: 8px;
  justify-content: flex-end;
  padding: 16px;
  border-top: 1px solid var(--border-color);
}

.scanning-state {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 40px;
  gap: 16px;
  color: var(--text-secondary);
}

.empty-discovery {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 40px;
  gap: 8px;
  color: var(--text-dim);
}

.empty-discovery .hint {
  font-size: 0.75rem;
  color: var(--text-dim);
}

/* Simulation Mode Banner */
.simulation-banner {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 8px 12px;
  background: rgba(251, 191, 36, 0.15);
  border: 1px solid rgba(251, 191, 36, 0.3);
  border-radius: 4px;
  color: var(--color-warning);
  font-size: 0.8rem;
  margin-bottom: 12px;
}

/* Tree View Styles */
.discovery-tree {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.tree-chassis {
  background: var(--bg-widget);
  border-radius: 6px;
  overflow: hidden;
}

.tree-module {
  background: var(--bg-elevated);
  border-radius: 4px;
  margin: 2px 0;
}

.tree-module.standalone {
  background: var(--bg-widget);
  border-radius: 6px;
}

.tree-header {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 10px 12px;
  cursor: pointer;
  transition: background 0.15s;
}

.tree-header:hover {
  background: rgba(255, 255, 255, 0.05);
}

.chassis-header {
  background: var(--bg-elevated);
}

/* cRIO node styling - distinct from cDAQ chassis */
.tree-crio {
  background: var(--bg-armed);
  border-radius: 6px;
  overflow: hidden;
  border: 1px solid #2a4a2a;
}

.crio-header {
  background: #253525;
}

.crio-header:hover {
  background: #2a402a;
}

.device-badge {
  font-size: 0.65rem;
  font-weight: 700;
  padding: 2px 6px;
  border-radius: 3px;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.device-badge.crio {
  background: #166534;
  color: var(--indicator-success-text);
}

.device-badge.cdaq {
  background: #1e40af;
  color: var(--color-accent-light);
}

.crio-status {
  font-size: 0.7rem;
  font-weight: 500;
  padding: 2px 8px;
  border-radius: 10px;
}

.crio-status.online {
  background: #166534;
  color: var(--indicator-success-text);
}

.crio-status.offline {
  background: #991b1b;
  color: var(--indicator-danger-text);
}

.crio-status.unknown {
  background: #854d0e;
  color: #fde047;
}

.crio-info-bar {
  display: flex;
  gap: 16px;
  padding: 6px 12px 6px 44px;
  background: #1a2a1a;
  font-size: 0.75rem;
  color: var(--text-secondary);
  border-top: 1px solid #2a4a2a;
}

.crio-ip {
  font-family: monospace;
  color: var(--color-accent-light);
}

.crio-serial {
  color: var(--text-secondary);
}

.crio-last-seen {
  color: var(--text-muted);
}

/* Opto22 node styling - distinct orange/amber theme */
.tree-opto22 {
  background: #2e2a1a;
  border-radius: 6px;
  overflow: hidden;
  border: 1px solid #4a3a2a;
}

.opto22-header {
  background: #352f25;
}

.opto22-header:hover {
  background: #403520;
}

.device-badge.opto22 {
  background: #92400e;
  color: #fcd34d;
}

.opto22-status {
  font-size: 0.7rem;
  font-weight: 500;
  padding: 2px 8px;
  border-radius: 10px;
}

.opto22-status.online {
  background: #166534;
  color: var(--indicator-success-text);
}

.opto22-status.offline {
  background: #991b1b;
  color: var(--indicator-danger-text);
}

.opto22-status.unknown {
  background: #854d0e;
  color: #fde047;
}

.opto22-info-bar {
  display: flex;
  gap: 16px;
  padding: 6px 12px 6px 44px;
  background: #2a261a;
  font-size: 0.75rem;
  color: var(--text-secondary);
  border-top: 1px solid #4a3a2a;
}

.opto22-ip {
  font-family: monospace;
  color: var(--color-warning);
}

.opto22-serial {
  color: var(--text-secondary);
}

.opto22-last-seen {
  color: var(--text-muted);
}

.btn-push-config {
  display: flex;
  align-items: center;
  gap: 4px;
  padding: 4px 10px;
  background: #166534;
  color: var(--text-primary);
  border: none;
  border-radius: 4px;
  font-size: 0.75rem;
  font-weight: 500;
  cursor: pointer;
  margin-left: auto;
  transition: background 0.2s;
}

.btn-push-config:hover:not(:disabled) {
  background: #15803d;
}

.btn-push-config:disabled {
  background: var(--btn-secondary-bg);
  color: var(--text-muted);
  cursor: not-allowed;
}

.module-header {
  padding-left: 24px;
}

.tree-arrow {
  color: var(--text-muted);
  transition: transform 0.2s;
  flex-shrink: 0;
}

.tree-arrow.expanded {
  transform: rotate(90deg);
}

.tree-icon {
  color: var(--color-accent-light);
  flex-shrink: 0;
}

.tree-name {
  font-weight: 600;
  color: var(--text-primary);
  font-size: 0.85rem;
}

.tree-type {
  font-size: 0.75rem;
  color: var(--text-secondary);
  padding: 2px 6px;
  background: var(--border-color);
  border-radius: 3px;
}

.tree-desc {
  font-size: 0.75rem;
  color: var(--text-muted);
  flex: 1;
}

.tree-count {
  font-size: 0.7rem;
  color: var(--text-secondary);
  background: var(--border-color);
  padding: 2px 6px;
  border-radius: 3px;
  margin-left: auto;
}

.tree-children {
  padding-left: 16px;
}

.tree-children.channel-list {
  padding: 4px 8px 8px 32px;
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.tree-channel {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 6px 10px;
  border-radius: 4px;
  cursor: pointer;
  transition: all 0.15s;
  background: rgba(255, 255, 255, 0.02);
}

.tree-channel:hover {
  background: rgba(255, 255, 255, 0.05);
}

.tree-channel.selected {
  background: rgba(59, 130, 246, 0.15);
  border-left: 2px solid var(--color-accent);
}

.tree-channel.in-use {
  opacity: 0.4;
  cursor: default;
  pointer-events: none;
}

.tree-channel .used-badge {
  font-size: 0.65rem;
  padding: 1px 5px;
  border-radius: 3px;
  background: rgba(234, 179, 8, 0.2);
  color: var(--color-warning-dark);
  border: 1px solid rgba(234, 179, 8, 0.3);
  white-space: nowrap;
}

.tree-channel input[type="checkbox"] {
  width: 14px;
  height: 14px;
  flex-shrink: 0;
}

.tree-channel .channel-name {
  font-family: 'JetBrains Mono', monospace;
  font-size: 0.75rem;
  color: var(--text-bright);
  min-width: 140px;
}

.tree-channel .channel-desc {
  font-size: 0.7rem;
  color: var(--text-muted);
  flex: 1;
}

.tree-header input[type="checkbox"] {
  width: 14px;
  height: 14px;
  flex-shrink: 0;
}

/* Toolbar separator */
.discovery-actions .separator {
  color: var(--text-dim);
  margin: 0 4px;
}

/* Modal transitions */
.modal-enter-active, .modal-leave-active {
  transition: opacity 0.3s;
}

.modal-enter-from, .modal-leave-to {
  opacity: 0;
}

.modal-enter-active .discovery-panel,
.modal-leave-active .discovery-panel {
  transition: transform 0.3s;
}

.modal-enter-from .discovery-panel,
.modal-leave-to .discovery-panel {
  transform: scale(0.95);
}

/* Load Button */
.load-btn:hover:not(:disabled) {
  border-color: var(--color-accent-light);
  color: var(--color-accent-light);
}

/* Load Dialog */
.load-dialog {
  width: 400px;
  max-height: 60vh;
  background: var(--bg-secondary);
  border: 1px solid var(--border-color);
  border-radius: 8px;
  display: flex;
  flex-direction: column;
}

.load-dialog-content {
  flex: 1;
  overflow-y: auto;
  padding: 16px;
  min-height: 150px;
}

.load-hint {
  margin: 0 0 12px;
  font-size: 0.8rem;
  color: var(--text-secondary);
}

.config-list {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.config-item {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 10px 12px;
  background: var(--bg-widget);
  border: 1px solid transparent;
  border-radius: 4px;
  cursor: pointer;
  color: var(--text-bright);
  font-size: 0.85rem;
  transition: all 0.2s;
}

.config-item:hover {
  background: var(--border-color);
}

.config-item.selected {
  border-color: var(--color-accent);
  background: var(--color-accent-bg);
  color: var(--text-primary);
}

.config-item svg {
  color: var(--text-muted);
}

.config-item.selected svg {
  color: var(--color-accent-light);
}

/* Delete Button in table - only for data cells, not header */
.channel-table td.col-actions {
  text-align: center;
  white-space: nowrap;
}

.delete-btn {
  background: transparent;
  border: none;
  color: var(--text-muted);
  cursor: pointer;
  padding: 4px;
  border-radius: 4px;
}

.delete-btn:hover {
  background: var(--indicator-danger-bg);
  color: var(--indicator-danger-text);
}

/* Alarm column styling — left-justified so the header lines up with the
   bell icon and matches the rest of the column layout. */
.col-alarm {
  text-align: center;
  width: 44px;
  min-width: 44px;
}

.channel-table th.col-alarm {
  background: var(--bg-secondary);
}

/* Inline error/warning status indicators */
.col-status-indicators {
  text-align: center;
  width: 40px;
  min-width: 40px;
  padding: 0 2px;
}

.channel-table th.col-status-indicators {
  background: var(--bg-secondary);
}

.status-indicator-icon {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  cursor: default;
  padding: 2px;
  border-radius: 3px;
  vertical-align: middle;
}

.status-indicator-icon.error-icon {
  color: var(--color-error);
}

.status-indicator-icon.error-icon:hover {
  background: rgba(239, 68, 68, 0.15);
}

.status-indicator-icon.warning-icon {
  color: var(--color-warning-dark);
}

.status-indicator-icon.warning-icon:hover {
  background: rgba(234, 179, 8, 0.15);
}

/* Dropdown error/warning states for missing required values */
select.select-error {
  border-color: var(--color-error) !important;
  background-color: rgba(239, 68, 68, 0.1) !important;
  color: var(--color-error) !important;
}

select.select-warning {
  border-color: #eab308 !important;
  background-color: rgba(234, 179, 8, 0.1) !important;
  color: #eab308 !important;
}

/* Limit cells with inverted ranges (low > high) */
td.limit-error {
  color: var(--color-error) !important;
  background-color: rgba(239, 68, 68, 0.1) !important;
}

/* Config panel inputs with invalid values */
input.input-error {
  border-color: var(--color-error) !important;
  background-color: rgba(239, 68, 68, 0.1) !important;
  color: var(--color-error) !important;
}

.alarm-btn {
  position: relative;
  background: transparent;
  border: 1px solid transparent;
  color: var(--text-dim);
  cursor: pointer;
  padding: 4px 6px;
  border-radius: 4px;
  transition: all 0.15s;
}

.alarm-btn:hover {
  background: var(--bg-widget);
  color: var(--text-secondary);
}

/* Alarm disabled state */
.alarm-btn.disabled {
  color: var(--text-dim);
}

.alarm-btn.disabled:hover {
  border-color: var(--text-muted);
  color: var(--text-secondary);
}

/* Alarm enabled state - green glow */
.alarm-btn.enabled {
  color: var(--color-success);
  border-color: var(--color-success-dark);
  background: rgba(22, 163, 74, 0.1);
}

.alarm-btn.enabled:hover {
  background: rgba(22, 163, 74, 0.2);
}

/* Active warning - yellow */
.alarm-btn.active-warning {
  color: var(--color-warning-dark);
  border-color: var(--color-warning-dark);
  background: rgba(234, 179, 8, 0.15);
  animation: pulse-warning 1.5s infinite;
}

/* Active alarm - red */
.alarm-btn.active-alarm {
  color: var(--color-error);
  border-color: var(--color-error-dark);
  background: rgba(239, 68, 68, 0.15);
  animation: pulse-alarm 1s infinite;
}

@keyframes pulse-warning {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.7; }
}

@keyframes pulse-alarm {
  0%, 100% { opacity: 1; box-shadow: 0 0 8px rgba(239, 68, 68, 0.5); }
  50% { opacity: 0.8; box-shadow: 0 0 12px rgba(239, 68, 68, 0.8); }
}

/* Small dot indicator for enabled alarms */
.alarm-indicator {
  position: absolute;
  top: 2px;
  right: 2px;
  width: 6px;
  height: 6px;
  background: var(--color-success);
  border-radius: 50%;
}

.alarm-btn.active-warning .alarm-indicator {
  background: var(--color-warning-dark);
}

.alarm-btn.active-alarm .alarm-indicator {
  background: var(--color-error);
}

/* Reset counter button */
.col-reset {
  text-align: center;
}

.reset-btn {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  background: var(--color-accent-bg);
  border: 1px solid var(--color-accent);
  color: var(--color-accent-light);
  cursor: pointer;
  padding: 3px 8px;
  border-radius: 4px;
  font-size: 0.7rem;
  font-weight: 600;
  transition: all 0.15s;
}

.reset-btn:hover:not(:disabled) {
  background: var(--color-accent);
  color: var(--text-primary);
}

.reset-btn:disabled {
  opacity: 0.4;
  cursor: not-allowed;
}

/* Disabled channel row */
.channel-row.disabled {
  opacity: 0.5;
}

.channel-row.disabled td {
  color: var(--text-dim);
}

/* Add Channel Dialog */
.add-channel-dialog {
  width: 500px;
  max-height: 80vh;
  background: var(--bg-secondary);
  border: 1px solid var(--border-color);
  border-radius: 8px;
  display: flex;
  flex-direction: column;
}

.add-channel-content {
  flex: 1;
  overflow-y: auto;
  padding: 16px;
}

.required {
  color: var(--color-error);
}

.form-hint {
  display: block;
  font-size: 0.7rem;
  color: var(--text-dim);
  margin-top: 4px;
}

.form-hint.alarm-hint {
  text-align: center;
  margin: 8px 0 12px 0;
  padding: 4px 8px;
  background: rgba(255, 255, 255, 0.05);
  border-radius: 4px;
  color: var(--text-secondary);
}

/* Physical Channel Select in Add Channel Modal */
.scanning-indicator {
  font-size: 0.75rem;
  color: var(--color-accent);
  font-weight: normal;
  margin-left: 6px;
}

.physical-channel-select {
  width: 100%;
  padding: 8px 10px;
  background: var(--bg-widget);
  border: 1px solid var(--border-color);
  border-radius: 4px;
  color: var(--text-bright);
  font-size: 0.85rem;
}

.physical-channel-select:focus {
  border-color: var(--color-accent);
  outline: none;
}

/* Grey out used/assigned channels in dropdowns */
option.option-in-use {
  color: var(--text-dim) !important;
  font-style: italic;
}

select option:disabled {
  color: var(--text-dim);
  font-style: italic;
}

.manual-channel-input {
  margin-top: 8px;
  width: 100%;
  padding: 8px 10px;
  background: var(--bg-widget);
  border: 1px solid var(--border-color);
  border-radius: 4px;
  color: var(--text-bright);
  font-size: 0.85rem;
}

.manual-channel-input:focus {
  border-color: var(--color-accent);
  outline: none;
}

.form-hint .btn-link {
  background: none;
  border: none;
  color: var(--color-accent);
  cursor: pointer;
  padding: 0;
  font-size: inherit;
  text-decoration: underline;
}

.form-hint .btn-link:hover {
  color: var(--color-accent-light);
}

/* Type hint banner in Add Channel modal */
.type-hint-banner {
  background: rgba(59, 130, 246, 0.15);
  border: 1px solid rgba(59, 130, 246, 0.3);
  border-radius: 4px;
  padding: 8px 12px;
  margin-bottom: 12px;
  font-size: 0.85rem;
  color: var(--text-secondary);
}

.type-hint-banner strong {
  color: var(--color-accent);
}

/* Settings Dialog */
.settings-dialog {
  width: 450px;
  max-height: 80vh;
  background: var(--bg-secondary);
  border: 1px solid var(--border-color);
  border-radius: 8px;
  display: flex;
  flex-direction: column;
}

.settings-content {
  flex: 1;
  overflow-y: auto;
  padding: 16px;
}

.settings-section {
  margin-bottom: 20px;
}

.settings-section h4 {
  margin: 0 0 12px;
  padding-bottom: 8px;
  border-bottom: 1px solid var(--border-color);
  font-size: 0.8rem;
  color: var(--color-accent-light);
  text-transform: uppercase;
}

/* Auto-Gen Widgets Modal */
.auto-gen-info {
  background: rgba(59, 130, 246, 0.1);
  border: 1px solid rgba(59, 130, 246, 0.2);
  border-radius: 6px;
  padding: 12px;
  margin-bottom: 16px;
  font-size: 0.85rem;
  color: var(--text-secondary, #94a3b8);
}

.auto-gen-info strong {
  color: var(--color-accent-light);
  font-size: 1.1em;
}

.type-checkbox-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 6px;
}

.type-checkbox-select-all {
  grid-column: 1 / -1;
  display: flex;
  gap: 8px;
  margin-bottom: 8px;
  padding-bottom: 8px;
  border-bottom: 1px solid var(--border, #334155);
}

.type-checkbox {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 6px 10px;
  background: var(--bg-surface);
  border-radius: 4px;
  cursor: pointer;
  font-size: 0.8rem;
  transition: background 0.15s;
}

.type-checkbox:hover {
  background: var(--bg-hover);
}

.type-checkbox input {
  margin: 0;
}

.type-checkbox .type-icon {
  font-size: 1em;
}

.settings-info {
  background: var(--bg-widget);
  border-radius: 4px;
  padding: 12px;
}

.info-row {
  display: flex;
  justify-content: space-between;
  margin-bottom: 8px;
  font-size: 0.8rem;
}

.info-row:last-child {
  margin-bottom: 0;
}

.info-row .info-label {
  color: var(--text-muted);
}

.info-row .info-value {
  color: var(--text-bright);
}

.info-row .info-value.online {
  color: var(--color-success);
}

.info-row .info-value.mono {
  font-family: 'JetBrains Mono', monospace;
  font-size: 0.7rem;
  max-width: 200px;
  overflow: hidden;
  text-overflow: ellipsis;
}

.info-row .info-value.mode-crio {
  color: var(--color-warning-dark);
  font-weight: 500;
}

.mode-select {
  width: 100%;
  padding: 8px 12px;
  background: var(--bg-widget);
  border: 1px solid var(--border-color);
  border-radius: 4px;
  color: var(--text-bright);
  font-size: 0.85rem;
}

.mode-select:focus {
  outline: none;
  border-color: var(--color-accent);
}

/* Source and Node selectors in Add Channel modal */
.source-select,
.node-select {
  width: 100%;
  padding: 8px 12px;
  background: var(--bg-widget);
  border: 1px solid var(--border-color);
  border-radius: 4px;
  color: var(--text-bright);
  font-size: 0.85rem;
}

.source-select:focus,
.node-select:focus {
  outline: none;
  border-color: var(--color-accent);
}

.node-select option.offline {
  color: var(--text-secondary);
  font-style: italic;
}

/* Safety Actions Dialog */
.safety-actions-dialog {
  width: 550px;
  max-height: 85vh;
  background: var(--bg-secondary);
  border: 1px solid var(--border-color);
  border-radius: 8px;
  display: flex;
  flex-direction: column;
}

.safety-actions-content {
  flex: 1;
  overflow-y: auto;
  padding: 16px;
}

.safety-auto-execute {
  background: var(--bg-widget);
  border: 1px solid var(--border-color);
  border-radius: 4px;
  padding: 12px;
  margin-bottom: 16px;
}

.safety-auto-execute label {
  display: flex;
  align-items: center;
  gap: 8px;
  color: var(--text-primary);
  font-size: 0.9rem;
}

.safety-actions-list {
  margin-top: 16px;
}

.safety-actions-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 12px;
}

.safety-actions-header h4 {
  margin: 0;
  color: var(--color-accent-light);
  font-size: 0.85rem;
  text-transform: uppercase;
}

.actions-table {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.action-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  background: var(--bg-widget);
  border: 1px solid var(--border-color);
  border-radius: 4px;
  padding: 12px;
}

.action-row.disabled {
  opacity: 0.5;
}

.action-info {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.action-name {
  color: var(--text-primary);
  font-weight: 500;
  font-size: 0.9rem;
}

.action-type {
  color: var(--color-accent-light);
  font-size: 0.75rem;
  font-family: 'JetBrains Mono', monospace;
}

.action-desc {
  color: var(--text-secondary);
  font-size: 0.8rem;
}

.action-controls {
  display: flex;
  gap: 8px;
}

.btn-icon {
  width: 32px;
  height: 32px;
  border-radius: 4px;
  border: 1px solid var(--border-color);
  background: transparent;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
}

.btn-icon:hover {
  background: var(--border-color);
}

.btn-icon.btn-danger:hover {
  background: var(--color-error-dark);
  border-color: var(--color-error-dark);
}

.safety-action-form {
  background: var(--bg-widget);
  border: 1px solid var(--border-color);
  border-radius: 4px;
  padding: 16px;
}

.safety-action-form h4 {
  margin: 0 0 16px;
  color: var(--color-accent-light);
  font-size: 0.85rem;
  text-transform: uppercase;
  padding-bottom: 8px;
  border-bottom: 1px solid var(--border-color);
}

.checkbox-list {
  display: flex;
  flex-direction: column;
  gap: 8px;
  max-height: 150px;
  overflow-y: auto;
  background: var(--bg-secondary);
  padding: 8px;
  border-radius: 4px;
}

.checkbox-item {
  display: flex;
  align-items: center;
  gap: 8px;
  color: var(--text-bright);
  font-size: 0.85rem;
}

.form-actions {
  display: flex;
  justify-content: flex-end;
  gap: 8px;
  margin-top: 16px;
  padding-top: 16px;
  border-top: 1px solid var(--border-color);
}

.empty-state {
  color: var(--text-secondary);
  font-size: 0.85rem;
  text-align: center;
  padding: 24px;
  background: var(--bg-widget);
  border-radius: 4px;
}

/* Color Picker */
.color-picker-row {
  display: flex;
  gap: 8px;
  align-items: center;
}

.color-input {
  width: 40px;
  height: 32px;
  padding: 2px;
  border: 1px solid var(--border-color);
  border-radius: 4px;
  background: var(--bg-widget);
  cursor: pointer;
}

.color-text {
  flex: 1;
  padding: 8px;
  background: var(--bg-widget);
  border: 1px solid var(--border-color);
  border-radius: 4px;
  color: var(--text-primary);
  font-family: 'JetBrains Mono', monospace;
  font-size: 0.85rem;
}

/* Dirty indicator */
.dirty-indicator {
  color: var(--color-warning-dark);
  font-weight: bold;
  margin-left: 2px;
}

/* Toolbar divider */
.toolbar-divider {
  width: 1px;
  height: 24px;
  background: var(--border-color);
  margin: 0 8px;
}

/* Save As Dialog */
.save-as-dialog {
  width: 400px;
  background: var(--bg-secondary);
  border: 1px solid var(--border-color);
  border-radius: 8px;
  display: flex;
  flex-direction: column;
}

.save-as-content {
  padding: 16px;
}

.dialog-message {
  color: var(--text-secondary);
  font-size: 0.85rem;
  margin-bottom: 16px;
  line-height: 1.5;
}

.filename-input {
  display: flex;
  align-items: center;
  background: var(--bg-widget);
  border: 1px solid var(--border-color);
  border-radius: 4px;
  overflow: hidden;
}

.filename-input input {
  flex: 1;
  padding: 8px 12px;
  background: transparent;
  border: none;
  color: var(--text-primary);
  font-size: 0.9rem;
}

.filename-input input:focus {
  outline: none;
}

.filename-input .extension {
  padding: 8px 12px;
  background: var(--border-color);
  color: var(--text-secondary);
  font-size: 0.9rem;
}

/* Unsaved Changes Dialog */
.unsaved-dialog {
  width: 400px;
  background: var(--bg-secondary);
  border: 1px solid var(--border-color);
  border-radius: 8px;
  display: flex;
  flex-direction: column;
}

.unsaved-content {
  padding: 24px;
  text-align: center;
}

.unsaved-content svg {
  margin-bottom: 16px;
}

.unsaved-content p {
  margin: 0 0 8px;
  color: var(--text-primary);
  font-size: 0.95rem;
}

.unsaved-content .hint {
  color: var(--text-secondary);
  font-size: 0.85rem;
}

.unsaved-footer {
  display: flex;
  gap: 8px;
  padding: 12px 16px;
  border-top: 1px solid var(--border-color);
  justify-content: flex-end;
}

/* Validation Report Modal */
.validation-dialog {
  width: 800px;
  max-width: 90vw;
  max-height: 85vh;
  background: var(--bg-secondary);
  border: 1px solid var(--border-color);
  border-radius: 8px;
  display: flex;
  flex-direction: column;
}

.validation-content {
  padding: 20px;
  overflow-y: auto;
  flex: 1;
}

.validation-summary {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
  gap: 12px;
  margin-bottom: 20px;
  padding: 16px;
  background: rgba(59, 130, 246, 0.05);
  border: 1px solid rgba(59, 130, 246, 0.2);
  border-radius: 6px;
}

.summary-stat {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.stat-label {
  font-size: 0.75rem;
  color: var(--text-secondary);
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.stat-value {
  font-size: 1.5rem;
  font-weight: 600;
  color: var(--text-primary);
}

.stat-value.success {
  color: var(--color-success);
}

.stat-value.warning {
  color: var(--color-warning-dark);
}

.issue-breakdown {
  display: flex;
  gap: 16px;
  margin-bottom: 20px;
  padding: 12px;
  background: rgba(0, 0, 0, 0.2);
  border-radius: 6px;
}

.breakdown-stat {
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 0.85rem;
  font-weight: 500;
}

.breakdown-stat.error {
  color: var(--color-error);
}

.breakdown-stat.warning {
  color: var(--color-warning-dark);
}

.breakdown-stat.info {
  color: var(--color-accent);
}

.no-issues {
  padding: 40px;
  text-align: center;
}

.no-issues svg {
  margin-bottom: 16px;
}

.no-issues p {
  margin: 0 0 8px;
  color: var(--text-primary);
  font-size: 1rem;
}

.no-issues .hint {
  color: var(--text-secondary);
  font-size: 0.85rem;
}

.issues-list {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.issue-item {
  display: flex;
  gap: 12px;
  padding: 12px;
  background: rgba(0, 0, 0, 0.2);
  border-left: 3px solid;
  border-radius: 4px;
}

.issue-item.error {
  border-left-color: var(--color-error);
  background: rgba(239, 68, 68, 0.05);
}

.issue-item.warning {
  border-left-color: var(--color-warning-dark);
  background: rgba(245, 158, 11, 0.05);
}

.issue-item.info {
  border-left-color: var(--color-accent);
  background: rgba(59, 130, 246, 0.05);
}

.issue-icon {
  flex-shrink: 0;
  padding-top: 2px;
}

.issue-item.error .issue-icon svg {
  stroke: var(--color-error);
}

.issue-item.warning .issue-icon svg {
  stroke: var(--color-warning-dark);
}

.issue-item.info .issue-icon svg {
  stroke: var(--color-accent);
}

.issue-details {
  flex: 1;
  min-width: 0;
}

.issue-header {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 4px;
}

.issue-channel {
  font-weight: 600;
  color: var(--text-primary);
  font-family: 'Courier New', monospace;
  font-size: 0.85rem;
}

.issue-category {
  font-size: 0.7rem;
  color: var(--text-secondary);
  text-transform: uppercase;
  letter-spacing: 0.5px;
  padding: 2px 6px;
  background: rgba(255, 255, 255, 0.05);
  border-radius: 3px;
}

.issue-message {
  color: var(--text-bright);
  font-size: 0.85rem;
  line-height: 1.4;
}

.issue-fix {
  color: #67e8f9;
  font-size: 0.8rem;
  line-height: 1.3;
  margin-top: 2px;
  font-style: italic;
}

.validation-footer {
  display: flex;
  gap: 8px;
  padding: 12px 16px;
  border-top: 1px solid var(--border-color);
  justify-content: flex-end;
}

/* Import Preview Modal */
.import-preview-dialog {
  width: 700px;
  max-width: 90vw;
  max-height: 85vh;
  background: var(--bg-secondary);
  border: 1px solid var(--border-color);
  border-radius: 8px;
  display: flex;
  flex-direction: column;
}

.import-preview-content {
  padding: 20px;
  overflow-y: auto;
  flex: 1;
}

.import-summary {
  background: rgba(59, 130, 246, 0.05);
  border: 1px solid rgba(59, 130, 246, 0.2);
  border-radius: 6px;
  padding: 16px;
  margin-bottom: 20px;
}

.summary-header {
  display: flex;
  align-items: flex-start;
  gap: 12px;
  margin-bottom: 16px;
}

.summary-header svg {
  flex-shrink: 0;
  margin-top: 2px;
}

.summary-header h4 {
  margin: 0 0 4px;
  font-size: 1.1rem;
  font-weight: 600;
  color: var(--text-primary);
}

.summary-hint {
  margin: 0;
  font-size: 0.85rem;
  color: var(--text-secondary);
}

.import-stats {
  display: flex;
  gap: 12px;
}

.import-stat {
  display: flex;
  align-items: center;
  gap: 6px;
  padding: 6px 12px;
  border-radius: 4px;
  font-size: 0.85rem;
  font-weight: 500;
}

.import-stat.new {
  background: rgba(34, 197, 94, 0.1);
  color: var(--color-success);
  border: 1px solid rgba(34, 197, 94, 0.2);
}

.import-stat.overwrite {
  background: rgba(245, 158, 11, 0.1);
  color: var(--color-warning-dark);
  border: 1px solid rgba(245, 158, 11, 0.2);
}

.import-stat.conflict {
  background: rgba(239, 68, 68, 0.1);
  color: var(--color-error);
  border: 1px solid rgba(239, 68, 68, 0.2);
}

.import-warnings {
  display: flex;
  flex-direction: column;
  gap: 16px;
  margin-bottom: 20px;
}

.warning-section {
  padding: 12px;
  background: rgba(245, 158, 11, 0.05);
  border: 1px solid rgba(245, 158, 11, 0.2);
  border-radius: 6px;
}

.warning-section.conflict {
  background: rgba(239, 68, 68, 0.05);
  border-color: rgba(239, 68, 68, 0.3);
}

.warning-header {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 12px;
  color: var(--color-warning-dark);
  font-size: 0.9rem;
}

.warning-section.conflict .warning-header {
  color: var(--color-error);
}

.channel-list {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
}

.channel-tag {
  padding: 4px 8px;
  background: rgba(0, 0, 0, 0.3);
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 3px;
  font-size: 0.75rem;
  font-family: 'Courier New', monospace;
  color: var(--text-bright);
}

.channel-tag.more {
  background: rgba(59, 130, 246, 0.1);
  border-color: rgba(59, 130, 246, 0.2);
  color: var(--color-accent);
  font-family: inherit;
}

.conflicts-list {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.conflict-item {
  font-size: 0.85rem;
  color: var(--text-bright);
  line-height: 1.5;
}

.conflict-channel {
  font-weight: 600;
  color: var(--text-primary);
  font-family: 'Courier New', monospace;
}

.conflict-physical {
  font-weight: 500;
  color: var(--color-warning);
  font-family: 'Courier New', monospace;
}

.conflict-existing {
  font-weight: 500;
  color: var(--color-error);
  font-family: 'Courier New', monospace;
}

.backup-notice {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 12px;
  background: rgba(59, 130, 246, 0.05);
  border: 1px solid rgba(59, 130, 246, 0.2);
  border-radius: 6px;
  font-size: 0.85rem;
  color: var(--color-accent);
}

.import-preview-footer {
  display: flex;
  gap: 8px;
  padding: 12px 16px;
  border-top: 1px solid var(--border-color);
  justify-content: flex-end;
}

.btn-danger {
  background: var(--indicator-danger-bg) !important;
  border-color: var(--color-error) !important;
  color: var(--color-error) !important;
}

.btn-danger:hover:not(:disabled) {
  background: #991b1b !important;
  border-color: #f87171 !important;
}

/* Project Manager Styles */
.current-project-banner {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 12px 16px;
  background: rgba(34, 197, 94, 0.1);
  border: 1px solid var(--color-success);
  border-radius: 6px;
  color: #4ade80;
  margin-bottom: 24px;
}

.current-project-banner.no-project {
  background: rgba(251, 191, 36, 0.1);
  border-color: var(--color-warning);
  color: #fcd34d;
}

.current-project-banner svg {
  flex-shrink: 0;
}

.no-projects-message {
  padding: 24px;
  text-align: center;
  color: var(--text-secondary);
  font-size: 0.9rem;
  background: rgba(75, 85, 99, 0.1);
  border-radius: 6px;
  border: 1px dashed #4b5563;
}

.projects-list {
  display: flex;
  flex-direction: column;
  gap: 8px;
  max-height: 300px;
  overflow-y: auto;
}

.project-item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 12px 16px;
  background: var(--bg-widget);
  border: 1px solid var(--border-color);
  border-radius: 6px;
  transition: all 0.2s;
}

.project-item:hover {
  background: var(--bg-hover);
  border-color: var(--border-light);
}

.project-item.active {
  background: rgba(59, 130, 246, 0.1);
  border-color: var(--color-accent);
}

.project-info {
  flex: 1;
  min-width: 0;
}

.project-name {
  font-weight: 600;
  color: var(--text-primary);
  font-size: 0.95rem;
  margin-bottom: 4px;
}

.project-meta {
  font-size: 0.8rem;
  color: var(--text-secondary);
}

.btn-sm {
  padding: 4px 12px;
  font-size: 0.8rem;
}

/* Notification settings */
.checkbox-group {
  display: flex;
  flex-wrap: wrap;
  gap: 4px 12px;
}

.checkbox-inline {
  display: flex;
  align-items: center;
  gap: 4px;
  cursor: pointer;
  font-size: 0.85rem;
}

.checkbox-inline input[type="checkbox"] {
  margin: 0;
}

.sev-critical { color: var(--color-error); font-weight: 600; }
.sev-high { color: #f97316; font-weight: 600; }
.sev-medium { color: #eab308; }
.sev-low { color: #22c55e; }

.alarm-select-list {
  max-height: 180px;
  overflow-y: auto;
  border: 1px solid var(--border-color, #333);
  border-radius: 4px;
  padding: 4px;
  margin-top: 4px;
}

.alarm-select-item {
  padding: 2px 4px;
  border-radius: 3px;
}

.alarm-select-item:hover {
  background: rgba(255,255,255,0.05);
}

.alarm-select-meta {
  margin-left: 8px;
  font-size: 0.75rem;
  color: var(--text-secondary);
}
</style>
