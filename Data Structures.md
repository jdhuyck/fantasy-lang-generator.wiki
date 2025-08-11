# Data Structures

## Table of Contents
- [API Response Types](#api-response-types)
- [Cultural Influences](#cultural-influences)
- [Derived Content](#derived-content)
- [Grammar](#grammar)
- [Language Object](#language-object)
- [Metadata](#metadata)
- [Phonology](#phonology)
- [Version History Types](#version-history-types)
- [Vocabulary](#vocabulary)

## API Response Types

## Purpose
Types used for responses to API

## Schema
```typescript
interface ForkResponse {
    new_language_id: string;
    source_version: number;
    forked_at: string;
    changes_applied: string[];  // Paths of modified fields
}

interface VersionDiff {
    base_version: number;
    target_version: number;
    changes: ChangeRecord[];
}

interface ChangeRecord {
    path: string;  // JSON path e.g. "phonology.consonants.stops
    op: "add" | "remove" | "replace";
    value?: any;
    old_value?: any;
    timestamp: string;
}

// GET /languages
interface LanguageListResponse {
    languages: Array<{
        id: string;
        name: string;
        creator: string;
        created_at: string;
        version: number;
        description?: string;
        tags: string[];
        is_template?: boolean;
    }>;
    pagination?: {
        total: number;
        limit: number;
        offset: number;
    }
}

// GET /templates
interface TemplateResponse {
    templates: Array<{
        id: string;
        name: string;
        description: string;
        creator: string;
        tags: string[];
        preview?: {
            sample_word: string;
            sample_sentence: string;
        };
    }>;
}

// GET /languages/{id}/diff/{version}
interface LanguageDiffResponse {
    base_version: number;
    target_version: number;
    changes: Array<{
        path: string;  // JSON Path e.g. "phonology.consonants.stops"
        operation: "added" | "removed" | "modified";
        old_value?: any;
        new_value?: any;
        changed_by: string;
        changed_at: string;
    }>;
    affected_components: Array<"phonology" | "vocabulary" | "grammar" | "culture">;
}

// POST /languages/{id}/fork
interface LanguageForkResponse {
    new_language_id: string;
    source_language: {
        id: string;
        version: number;
        name: string;
    };
    forked_at: string;
    inherited_components: Array<{
        component: string;
        version: string;
    }>;
    modified_components?: Array<{
        component: string;
        changes: number;
    }>;
}

// POST /generate/words
interface WordGenerationResponse {
    words: Array<{
        word: string;
        meaning: string;
        component: string[];
        phonetic_transcription?: string;
        confidence: number;
        source_rules?: {
            phonology?: string[];
            morphology?: string[];
        };
    }>;
    warnings?: Array<{
        code: string;
        message: string;
        context?: any;
    }>;
}

// POST /generate/sentences
interface SentenceGenerationResponse {
    sentences: Array<{
        sentence: string;
        translation: string;
        structure: {
            diagram?: string;
            analysis: string;
        }
        words: Array<{
            original: string;
            root_form: string;
            grammatical_tags: string[];
        }>;
    }>;
    complexity_metrics?: {
        avg_word_length: number;
        unique_words: number;
        sentence_structure;
    };
}

// POST /validate
interface ValidationResponse {
    valid: boolean;
    errors?: Array<{
        path: string;
        code: string;
        message: string;
        severity: "error" | "warning" | "info";
        suggested_fix?: string;
    }>;
    schema_version: string;
    validated_components: Array<{
        component: string;
        valid: boolean;
        error_count?: number;
    }>;
}

// PATCH /languages/{id}/phonology
interface PhonologyUpdateResponse {
    updated: {
        consonants: boolean;
        vowels: boolean;
        syllable: boolean;
        phonotactics: boolean;
    };
    generated_artifacts?: {
        sample_words?: string[];
        syllable_examples: string[];
    };
    version: number;
}

// PATCH /languages/{id}/vocabulary
interface VocabularyUpdateResponse {
    added: number;
    modified: number;
    removed: number;
    semantic_fields_updated: string[];
    generation_triggers?: {
        derived_words?: number;
        example_sentences?: number;
    };
    version: number;
}

// GET /languages/{id}/export
interface LanguageExportResponse {
    file_type: "json" | "yaml" | "csv";
    download_url: string;
    expires_at?: string;
    includes: Array<"metadata" | "phonology" | "vocabulary" | "grammar" | "culture" | "generated">;
    version: number;
}


// Utility types
interface Pagination {
    total: number;
    limit: number;
    offset: number;
}

interface ErrorResponse {
    error: {
        code: string;
        message: string;
        details?: any;
    };
    request_id?: string;
}

interface VersionInfo {
    current: number;
    latest: number;
    last_modified: string;
    modified_by: string;
}
```

## Cultural Influences

## Purpose
Documents how a culture shapes language development, affecting:
- Word connotations
- Taboo terms
- Specialized vocabulary
- Grammatical emphasis

## Schema

```typescript
interface CulturalInfluences {
    environment: EnvironmentType;
    technology_level: number;  // 1-10 scale
    social_structure: SocialStructureType;
    values: string[];
    taboos: string[];
    contact_languages: string[];
}

type EnvironmentType =
    | "mountainous"
    | "forest"
    | "desert"
    | "coastal"
    | "urban"
    | "underground";

type SocialStructureType = 
    | "clan_hierarchy"
    | "egalitarian"
    | "matriarchal"
    | "imperial"
    | "tribal";
```

## Derived Content

## Purpose
Stores ML-generated content that's derived from other language components.

## Schema

```typescript
interface DerivedContent {
    generated_words: Array<{
        word: string;
        meaning: string;
        components: string[];
        confidence: number;  // 0-1
    }>;
    sample_sentences: Array<{
        sentence: string;
        translation: string;
        structure_analysis: string;
    }>;
    generation_parameters: {
        model_version: string;
        temperature?: number;
        top_k?: number;
    };
}
```

## Grammar

## Core elements

```mermaid
graph TD
    A[Grammar] --> B[Word Order]
    A --> C[Nouns]
    A --> D[Verbs]
    A --> E[Adjectives]
```

## Schema

```typescript
interface Grammar {
    word_order: "SOV" | "SVO" | "VSO" | "VOS" | "OVS" | "OSV";
    noun: {
        cases: string[];
        genders: string[];
        plural_forms: Array<{
            pattern: string;
            suffix?: string;
            exceptions?: Record<string, string>;
        }>;
    };
    verb: {
        tenses: string[];
        conjugation_patterns: Record<string, Record<string, string>>;
    };
    adjectives: {
        position: "prenominal" | "postnominal";
        comparative?: string;
        superlative?: string;
    };
}
```

## Language Object

## Core Components

```mermaid
graph LR
    A[Language] --> B[Metadata]
    A --> C[Phonology]
    A --> D[Vocabulary]
    A --> E[Grammar]
    A --> F[Cultural Influences]
    A --> G[Derived Content]
```

## JSON Structure

```json
{
    "metadata": {},
    "phonology": {},
    "vocabulary": {},
    "grammar": {},
    "cultural_influences": {},
    "derived_content": {}
}
```

## Schema

```typescript
interface Language {
    metadata: Metadata;
    phonology: Phonology;
    vocabulary: Vocabulary;
    grammar: Grammar;
    cultural_influences: CulturalInfluences;
    derived_content: DerivedContent;
}
```

## Metadata

## Purpose
Contains administrative information about the language.

## Schema

```typescript
interface Metadata {
    language_name: string;
    creator: string;
    created_at: ISO8601String;
    last_modified: ISO8601String;
    version: number;
    description?: string;
    tags: string[];

    parent_id?: string;
    original_creator?: string;
    version_history: VersionHistoryEntry[];
}
```

## Phonology

## Components

```mermaid
graph TD
    A[Phonology] --> B[Consonants]
    A --> C[Vowels]
    A --> D[Syllable]
    A --> E[Phonotactics]
```

## Schema

```typescript
interface Phonology {
    consonants: {
        stops: string[];
        fricatives: string[];
        nasals: string[];
        liquids: string[];
        constraints: {
            initial_clusters: string[];
            forbidden_clusters: string[];
        };
    };
    vowels: {
        short: string[];
        long: string[];
        diphthongs: string[];
    };
    syllable: {
        structure: string;
        stress_pattern: string;
    };
    phonotactics: {
        max_initial_consonants: number;
        max_final_consonants: number;
        vowel_harmony: boolean;
    };
}
```

## Version History Types

## Purpose
Handling versioning and forking.

## Schema
```typescript
interface VersionHistoryEntry{
    version: number;
    modified_at: string;  // ISO8601
    modified_by: string;
    changeset?: string;  // Optional commit message
}

interface LanguageVersion {
    language_id: string;
    version: number;
    snapshot: Language;
    created_at: string;  // ISO8601
    created_by: string;
}

interface LanguageFork {
    fork_id: string;
    source_language_id: string;
    source_version: number;
    new_language_id: string;
    forked_at: string;  // ISO8601
    forked_by: string;
}
```

## Vocabulary

## Word Storage Approach

```mermaid
graph LR
    A[Vocabulary] --> B[Base Words]
    A --> C[Word Formation]
    A --> D[Semantic Fields]
```

## Schemas

```typescript
interface Vocabulary {
    base_words: Record<string, string>;
    word_formation_rules: {
        diminutive?: string;
        augmentative?: string;
        material?: string;
    };
    semantic_fields: Record<string, Record<string, string>>;
}
```

