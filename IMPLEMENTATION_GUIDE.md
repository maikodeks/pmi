# AI Lesson Plan Builder - Technical Implementation Guide

## 📋 Table of Contents

1. [Database Migrations](#database-migrations)
2. [Models & Relationships](#models--relationships)
3. [Service Layer](#service-layer)
4. [AI Integration](#ai-integration)
5. [Controllers](#controllers)
6. [Frontend Components](#frontend-components)
7. [Testing Examples](#testing-examples)

---

## Database Migrations

### Create Users Table Enhancement

```php
// database/migrations/2024_01_01_000001_create_users_table.php

Schema::create('users', function (Blueprint $table) {
    $table->id();
    $table->string('name');
    $table->string('email')->unique();
    $table->timestamp('email_verified_at')->nullable();
    $table->string('password');
    $table->enum('role', ['teacher', 'mentor', 'admin'])->default('teacher');
    $table->foreignId('school_id')->nullable()->constrained()->nullOnDelete();
    $table->string('grade_level_specialization')->nullable();
    $table->string('subject_specialization')->nullable();
    $table->json('preferences')->nullable();
    $table->rememberToken();
    $table->timestamps();
});
```

### Create Lesson Plans Table

```php
// database/migrations/2024_01_01_000002_create_lesson_plans_table.php

Schema::create('lesson_plans', function (Blueprint $table) {
    $table->id();
    $table->foreignId('user_id')->constrained()->cascadeOnDelete();
    $table->string('title');
    $table->text('description')->nullable();
    $table->foreignId('subject_id')->constrained();
    $table->foreignId('grade_level_id')->constrained();
    $table->integer('duration_minutes')->default(60);
    $table->json('objectives')->nullable(); // Array of learning objectives
    $table->json('materials_needed')->nullable();
    $table->json('standards_aligned')->nullable(); // Array of standard IDs
    $table->boolean('ai_generated')->default(false);
    $table->foreignId('ai_generation_id')->nullable()->constrained()->nullOnDelete();
    $table->enum('status', ['draft', 'published', 'archived'])->default('draft');
    $table->integer('version')->default(1);
    $table->foreignId('parent_id')->nullable()->constrained('lesson_plans')->nullOnDelete();
    $table->json('metadata')->nullable();
    $table->timestamps();
    $table->softDeletes();
    
    $table->index(['user_id', 'status']);
    $table->index(['subject_id', 'grade_level_id']);
});
```

### Create Lesson Sections Table

```php
// database/migrations/2024_01_01_000003_create_lesson_sections_table.php

Schema::create('lesson_sections', function (Blueprint $table) {
    $table->id();
    $table->foreignId('lesson_plan_id')->constrained()->cascadeOnDelete();
    $table->enum('section_type', [
        'introduction',
        'direct_instruction',
        'guided_practice',
        'independent_practice',
        'assessment',
        'closure',
        'differentiation',
        'homework',
        'custom'
    ]);
    $table->string('title');
    $table->longText('content');
    $table->integer('order')->default(0);
    $table->integer('duration_minutes')->nullable();
    $table->json('ai_suggestions')->nullable();
    $table->json('resources')->nullable(); // Links, attachments
    $table->timestamps();
    
    $table->index(['lesson_plan_id', 'order']);
});
```

### Create AI Generations Table

```php
// database/migrations/2024_01_01_000004_create_ai_generations_table.php

Schema::create('ai_generations', function (Blueprint $table) {
    $table->id();
    $table->foreignId('user_id')->constrained()->cascadeOnDelete();
    $table->text('prompt');
    $table->longText('response')->nullable();
    $table->string('model_used')->default('gpt-4');
    $table->integer('tokens_used')->default(0);
    $table->float('temperature')->default(0.7);
    $table->integer('max_tokens')->default(2000);
    $table->decimal('cost_estimate', 10, 6)->default(0);
    $table->enum('status', ['pending', 'completed', 'failed'])->default('pending');
    $table->json('metadata')->nullable(); // Additional parameters
    $table->timestamps();
    
    $table->index(['user_id', 'status']);
    $table->index('created_at');
});
```

### Create Lesson Templates Table

```php
// database/migrations/2024_01_01_000005_create_lesson_templates_table.php

Schema::create('lesson_templates', function (Blueprint $table) {
    $table->id();
    $table->string('name');
    $table->text('description')->nullable();
    $table->foreignId('user_id')->constrained()->cascadeOnDelete();
    $table->json('structure'); // Template structure with placeholders
    $table->boolean('is_public')->default(false);
    $table->integer('usage_count')->default(0);
    $table->json('tags')->nullable();
    $table->foreignId('subject_id')->nullable()->constrained()->nullOnDelete();
    $table->foreignId('grade_level_id')->nullable()->constrained()->nullOnDelete();
    $table->timestamps();
    
    $table->index(['is_public', 'usage_count']);
});
```

### Create Subjects, Grade Levels, and Standards Tables

```php
// database/migrations/2024_01_01_000006_create_reference_tables.php

Schema::create('subjects', function (Blueprint $table) {
    $table->id();
    $table->string('name');
    $table->string('code')->unique();
    $table->text('description')->nullable();
    $table->boolean('is_active')->default(true);
    $table->timestamps();
});

Schema::create('grade_levels', function (Blueprint $table) {
    $table->id();
    $table->string('name'); // e.g., "Grade 3", "9th Grade"
    $table->integer('min_age')->nullable();
    $table->integer('max_age')->nullable();
    $table->integer('sort_order')->default(0);
    $table->timestamps();
});

Schema::create('standards', function (Blueprint $table) {
    $table->id();
    $table->string('code'); // e.g., "CCSS.MATH.3.OA.A.1"
    $table->text('description');
    $table->foreignId('subject_id')->constrained();
    $table->foreignId('grade_level_id')->constrained();
    $table->string('source'); // CCSS, NGSS, State Standard, etc.
    $table->json('parent_codes')->nullable(); // For hierarchical standards
    $table->timestamps();
    
    $table->unique(['code', 'grade_level_id']);
    $table->index(['subject_id', 'grade_level_id']);
});
```

### Create Collaborations Table

```php
// database/migrations/2024_01_01_000007_create_collaborations_table.php

Schema::create('collaborations', function (Blueprint $table) {
    $table->id();
    $table->foreignId('lesson_plan_id')->constrained()->cascadeOnDelete();
    $table->foreignId('user_id')->constrained()->cascadeOnDelete();
    $table->enum('role', ['viewer', 'commenter', 'editor'])->default('viewer');
    $table->json('permissions')->nullable(); // Granular permissions
    $table->timestamp('accepted_at')->nullable();
    $table->timestamps();
    
    $table->unique(['lesson_plan_id', 'user_id']);
});
```

### Create Feedback Reviews Table

```php
// database/migrations/2024_01_01_000008_create_feedback_reviews_table.php

Schema::create('feedback_reviews', function (Blueprint $table) {
    $table->id();
    $table->foreignId('lesson_plan_id')->constrained()->cascadeOnDelete();
    $table->foreignId('reviewer_id')->constrained('users');
    $table->integer('rating')->nullable(); // 1-5 scale
    $table->text('comments')->nullable();
    $table->json('suggestions')->nullable();
    $table->boolean('is_anonymous')->default(false);
    $table->timestamps();
    
    $table->index(['lesson_plan_id', 'created_at']);
});
```

---

## Models & Relationships

### User Model

```php
// app/Models/User.php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;
use Laravel\Sanctum\HasApiTokens;

class User extends Authenticatable
{
    use HasApiTokens, HasFactory, Notifiable;

    protected $fillable = [
        'name',
        'email',
        'password',
        'role',
        'school_id',
        'grade_level_specialization',
        'subject_specialization',
        'preferences',
    ];

    protected $hidden = [
        'password',
        'remember_token',
    ];

    protected $casts = [
        'email_verified_at' => 'datetime',
        'password' => 'hashed',
        'preferences' => 'array',
    ];

    public function lessonPlans()
    {
        return $this->hasMany(LessonPlan::class);
    }

    public function aiGenerations()
    {
        return $this->hasMany(AIGeneration::class);
    }

    public function templates()
    {
        return $this->hasMany(LessonTemplate::class);
    }

    public function collaborations()
    {
        return $this->hasMany(Collaboration::class);
    }

    public function school()
    {
        return $this->belongsTo(School::class);
    }

    public function isTeacher(): bool
    {
        return $this->role === 'teacher';
    }

    public function isMentor(): bool
    {
        return $this->role === 'mentor';
    }

    public function isAdmin(): bool
    {
        return $this->role === 'admin';
    }
}
```

### LessonPlan Model

```php
// app/Models/LessonPlan.php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\SoftDeletes;

class LessonPlan extends Model
{
    use HasFactory, SoftDeletes;

    protected $fillable = [
        'user_id',
        'title',
        'description',
        'subject_id',
        'grade_level_id',
        'duration_minutes',
        'objectives',
        'materials_needed',
        'standards_aligned',
        'ai_generated',
        'ai_generation_id',
        'status',
        'version',
        'parent_id',
        'metadata',
    ];

    protected $casts = [
        'objectives' => 'array',
        'materials_needed' => 'array',
        'standards_aligned' => 'array',
        'ai_generated' => 'boolean',
        'metadata' => 'array',
        'duration_minutes' => 'integer',
        'version' => 'integer',
    ];

    const STATUS_DRAFT = 'draft';
    const STATUS_PUBLISHED = 'published';
    const STATUS_ARCHIVED = 'archived';

    public function user()
    {
        return $this->belongsTo(User::class);
    }

    public function sections()
    {
        return $this->hasMany(LessonSection::class)->orderBy('order');
    }

    public function subject()
    {
        return $this->belongsTo(Subject::class);
    }

    public function gradeLevel()
    {
        return $this->belongsTo(GradeLevel::class);
    }

    public function aiGeneration()
    {
        return $this->belongsTo(AIGeneration::class);
    }

    public function parent()
    {
        return $this->belongsTo(LessonPlan::class, 'parent_id');
    }

    public function children()
    {
        return $this->hasMany(LessonPlan::class, 'parent_id');
    }

    public function collaborations()
    {
        return $this->hasMany(Collaboration::class);
    }

    public function reviews()
    {
        return $this->hasMany(FeedbackReview::class, 'lesson_plan_id');
    }

    public function standards()
    {
        return $this->belongsToMany(Standard::class, 'lesson_plan_standards');
    }

    public function isDraft(): bool
    {
        return $this->status === self::STATUS_DRAFT;
    }

    public function isPublished(): bool
    {
        return $this->status === self::STATUS_PUBLISHED;
    }

    public function publish()
    {
        $this->update(['status' => self::STATUS_PUBLISHED]);
    }

    public function archive()
    {
        $this->update(['status' => self::STATUS_ARCHIVED]);
    }

    public function createNewVersion()
    {
        $newVersion = $this->replicate();
        $newVersion->version = $this->version + 1;
        $newVersion->parent_id = $this->id;
        $newVersion->status = self::STATUS_DRAFT;
        $newVersion->save();

        // Copy sections
        foreach ($this->sections as $section) {
            $newSection = $section->replicate();
            $newSection->lesson_plan_id = $newVersion->id;
            $newSection->save();
        }

        return $newVersion;
    }
}
```

### LessonSection Model

```php
// app/Models/LessonSection.php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;

class LessonSection extends Model
{
    use HasFactory;

    protected $fillable = [
        'lesson_plan_id',
        'section_type',
        'title',
        'content',
        'order',
        'duration_minutes',
        'ai_suggestions',
        'resources',
    ];

    protected $casts = [
        'ai_suggestions' => 'array',
        'resources' => 'array',
        'order' => 'integer',
        'duration_minutes' => 'integer',
    ];

    public function lessonPlan()
    {
        return $this->belongsTo(LessonPlan::class);
    }

    public function scopeOrdered($query)
    {
        return $query->orderBy('order');
    }
}
```

### AIGeneration Model

```php
// app/Models/AIGeneration.php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;

class AIGeneration extends Model
{
    use HasFactory;

    protected $fillable = [
        'user_id',
        'prompt',
        'response',
        'model_used',
        'tokens_used',
        'temperature',
        'max_tokens',
        'cost_estimate',
        'status',
        'metadata',
    ];

    protected $casts = [
        'tokens_used' => 'integer',
        'temperature' => 'float',
        'max_tokens' => 'integer',
        'cost_estimate' => 'decimal:6',
        'metadata' => 'array',
    ];

    const STATUS_PENDING = 'pending';
    const STATUS_COMPLETED = 'completed';
    const STATUS_FAILED = 'failed';

    public function user()
    {
        return $this->belongsTo(User::class);
    }

    public function lessonPlan()
    {
        return $this->hasOne(LessonPlan::class);
    }

    public function markCompleted(string $response, int $tokensUsed)
    {
        $this->update([
            'response' => $response,
            'tokens_used' => $tokensUsed,
            'status' => self::STATUS_COMPLETED,
        ]);
    }

    public function markFailed()
    {
        $this->update(['status' => self::STATUS_FAILED]);
    }
}
```

---

## Service Layer

### AI Service

```php
// app/Services/AIService.php

namespace App\Services;

use App\Models\AIGeneration;
use Illuminate\Support\Facades\Http;
use Illuminate\Support\Facades\Log;

class AIService
{
    protected string $apiKey;
    protected string $baseUrl;
    protected string $defaultModel;

    public function __construct()
    {
        $this->apiKey = config('services.openai.api_key');
        $this->baseUrl = 'https://api.openai.com/v1';
        $this->defaultModel = config('services.openai.model', 'gpt-4');
    }

    public function generateLessonPlan(array $context): AIGeneration
    {
        $generation = AIGeneration::create([
            'user_id' => $context['user_id'],
            'prompt' => $this->buildLessonPlanPrompt($context),
            'model_used' => $this->defaultModel,
            'temperature' => $context['temperature'] ?? 0.7,
            'max_tokens' => $context['max_tokens'] ?? 2000,
            'status' => AIGeneration::STATUS_PENDING,
        ]);

        try {
            $response = Http::withHeaders([
                'Authorization' => 'Bearer ' . $this->apiKey,
                'Content-Type' => 'application/json',
            ])->post($this->baseUrl . '/chat/completions', [
                'model' => $this->defaultModel,
                'messages' => [
                    [
                        'role' => 'system',
                        'content' => $this->getSystemPrompt(),
                    ],
                    [
                        'role' => 'user',
                        'content' => $generation->prompt,
                    ],
                ],
                'temperature' => $generation->temperature,
                'max_tokens' => $generation->max_tokens,
            ]);

            if ($response->successful()) {
                $data = $response->json();
                $content = $data['choices'][0]['message']['content'];
                $tokensUsed = $data['usage']['total_tokens'];

                $generation->markCompleted($content, $tokensUsed);

                return $generation;
            }

            throw new \Exception('AI API request failed');

        } catch (\Exception $e) {
            Log::error('AI Generation failed: ' . $e->getMessage());
            $generation->markFailed();
            throw $e;
        }
    }

    public function refineSection(string $existingContent, array $improvements): AIGeneration
    {
        $prompt = sprintf(
            "Please improve this lesson plan section based on these suggestions:\n\n" .
            "Original Content:\n%s\n\n" .
            "Improvement Suggestions:\n%s\n\n" .
            "Provide an improved version that maintains the original intent while addressing the suggestions.",
            $existingContent,
            implode("\n", $improvements)
        );

        // Similar implementation as generateLessonPlan
        // ...
    }

    public function suggestStandards(string $subject, int $gradeLevelId): array
    {
        // Implementation for suggesting educational standards
        // ...
    }

    public function evaluateLessonQuality(array $lessonData): array
    {
        // Implementation for evaluating lesson plan quality
        // Returns scores for different criteria
        // ...
    }

    protected function buildLessonPlanPrompt(array $context): string
    {
        return sprintf(
            "Create a comprehensive lesson plan with the following parameters:\n\n" .
            "Subject: %s\n" .
            "Grade Level: %s\n" .
            "Duration: %d minutes\n" .
            "Learning Objectives: %s\n" .
            "Special Requirements: %s\n\n" .
            "Please include:\n" .
            "1. Clear learning objectives\n" .
            "2. Engaging introduction\n" .
            "3. Direct instruction content\n" .
            "4. Guided practice activities\n" .
            "5. Independent practice\n" .
            "6. Assessment strategies\n" .
            "7. Differentiation suggestions\n" .
            "8. Required materials\n\n" .
            "Format the response in structured JSON.",
            $context['subject'],
            $context['grade_level'],
            $context['duration'],
            json_encode($context['objectives'] ?? []),
            json_encode($context['requirements'] ?? [])
        );
    }

    protected function getSystemPrompt(): string
    {
        return "You are an expert educational consultant specializing in creating effective, " .
               "engaging lesson plans for K-12 education. Your lesson plans follow best practices, " .
               "are aligned with educational standards, and include differentiation strategies for " .
               "diverse learners. Always provide clear, actionable content that teachers can implement immediately.";
    }
}
```

### LessonPlan Service

```php
// app/Services/LessonPlanService.php

namespace App\Services;

use App\Models\LessonPlan;
use App\Models\LessonSection;
use Illuminate\Support\Facades\DB;

class LessonPlanService
{
    public function create(array $data): LessonPlan
    {
        return DB::transaction(function () use ($data) {
            $lessonPlan = LessonPlan::create($data);

            if (isset($data['sections'])) {
                foreach ($data['sections'] as $index => $section) {
                    LessonSection::create([
                        'lesson_plan_id' => $lessonPlan->id,
                        'section_type' => $section['type'],
                        'title' => $section['title'],
                        'content' => $section['content'],
                        'order' => $index,
                        'duration_minutes' => $section['duration'] ?? null,
                    ]);
                }
            }

            return $lessonPlan->fresh(['sections']);
        });
    }

    public function update(LessonPlan $lessonPlan, array $data): LessonPlan
    {
        return DB::transaction(function () use ($lessonPlan, $data) {
            $lessonPlan->update($data);

            if (isset($data['sections'])) {
                // Update existing sections
                foreach ($data['sections'] as $sectionData) {
                    if (isset($sectionData['id'])) {
                        $section = LessonSection::findOrFail($sectionData['id']);
                        $section->update($sectionData);
                    } else {
                        LessonSection::create([
                            'lesson_plan_id' => $lessonPlan->id,
                            'section_type' => $sectionData['type'],
                            'title' => $sectionData['title'],
                            'content' => $sectionData['content'],
                            'order' => $sectionData['order'],
                            'duration_minutes' => $sectionData['duration'] ?? null,
                        ]);
                    }
                }
            }

            return $lessonPlan->fresh(['sections']);
        });
    }

    public function duplicate(LessonPlan $lessonPlan, ?int $userId = null): LessonPlan
    {
        return DB::transaction(function () use ($lessonPlan, $userId) {
            $newLesson = $lessonPlan->replicate();
            $newLesson->user_id = $userId ?? $lessonPlan->user_id;
            $newLesson->title = $lessonPlan->title . ' (Copy)';
            $newLesson->status = LessonPlan::STATUS_DRAFT;
            $newLesson->version = 1;
            $newLesson->parent_id = null;
            $newLesson->save();

            foreach ($lessonPlan->sections as $section) {
                $newSection = $section->replicate();
                $newSection->lesson_plan_id = $newLesson->id;
                $newSection->save();
            }

            return $newLesson->fresh(['sections']);
        });
    }

    public function getWithSections(int $id): LessonPlan
    {
        return LessonPlan::with(['sections', 'subject', 'gradeLevel', 'user'])
            ->findOrFail($id);
    }

    public function getUserLessons(int $userId, array $filters = []): \Illuminate\Contracts\Pagination\LengthAwarePaginator
    {
        $query = LessonPlan::where('user_id', $userId)
            ->with(['subject', 'gradeLevel']);

        if (isset($filters['status'])) {
            $query->where('status', $filters['status']);
        }

        if (isset($filters['subject_id'])) {
            $query->where('subject_id', $filters['subject_id']);
        }

        if (isset($filters['search'])) {
            $query->where(function ($q) use ($filters) {
                $q->where('title', 'like', '%' . $filters['search'] . '%')
                  ->orWhere('description', 'like', '%' . $filters['search'] . '%');
            });
        }

        return $query->latest()->paginate(20);
    }
}
```

---

## Controllers

### LessonPlan Controller

```php
// app/Http/Controllers/LessonPlanController.php

namespace App\Http\Controllers;

use App\Http\Requests\StoreLessonPlanRequest;
use App\Http\Requests\UpdateLessonPlanRequest;
use App\Models\LessonPlan;
use App\Models\Subject;
use App\Models\GradeLevel;
use App\Services\LessonPlanService;
use Illuminate\Http\Request;
use Illuminate\View\View;
use Illuminate\Http\RedirectResponse;

class LessonPlanController extends Controller
{
    public function __construct(
        private LessonPlanService $lessonPlanService
    ) {}

    public function index(Request $request): View
    {
        $filters = $request->only(['status', 'subject_id', 'search']);
        $lessons = $this->lessonPlanService->getUserLessons(
            auth()->id(),
            $filters
        );

        $subjects = Subject::active()->get();

        return view('lessons.index', compact('lessons', 'subjects', 'filters'));
    }

    public function create(): View
    {
        $subjects = Subject::active()->get();
        $gradeLevels = GradeLevel::orderBy('sort_order')->get();

        return view('lessons.create', compact('subjects', 'gradeLevels'));
    }

    public function store(StoreLessonPlanRequest $request): RedirectResponse
    {
        $lessonPlan = $this->lessonPlanService->create($request->validated());

        return redirect()
            ->route('lessons.show', $lessonPlan)
            ->with('success', 'Lesson plan created successfully!');
    }

    public function show(LessonPlan $lesson): View
    {
        $this->authorize('view', $lesson);

        $lesson->load(['sections', 'subject', 'gradeLevel', 'user']);

        return view('lessons.show', compact('lesson'));
    }

    public function edit(LessonPlan $lesson): View
    {
        $this->authorize('update', $lesson);

        $subjects = Subject::active()->get();
        $gradeLevels = GradeLevel::orderBy('sort_order')->get();

        $lesson->load(['sections']);

        return view('lessons.edit', compact('lesson', 'subjects', 'gradeLevels'));
    }

    public function update(UpdateLessonPlanRequest $request, LessonPlan $lesson): RedirectResponse
    {
        $this->authorize('update', $lesson);

        $updatedLesson = $this->lessonPlanService->update(
            $lesson,
            $request->validated()
        );

        return redirect()
            ->route('lessons.show', $updatedLesson)
            ->with('success', 'Lesson plan updated successfully!');
    }

    public function destroy(LessonPlan $lesson): RedirectResponse
    {
        $this->authorize('delete', $lesson);

        $lesson->delete();

        return redirect()
            ->route('lessons.index')
            ->with('success', 'Lesson plan deleted successfully!');
    }

    public function duplicate(LessonPlan $lesson): RedirectResponse
    {
        $this->authorize('create', LessonPlan::class);

        $newLesson = $this->lessonPlanService->duplicate($lesson);

        return redirect()
            ->route('lessons.edit', $newLesson)
            ->with('success', 'Lesson plan duplicated! You can now customize it.');
    }

    public function publish(LessonPlan $lesson): RedirectResponse
    {
        $this->authorize('publish', $lesson);

        $lesson->publish();

        return back()->with('success', 'Lesson plan published!');
    }

    public function archive(LessonPlan $lesson): RedirectResponse
    {
        $this->authorize('archive', $lesson);

        $lesson->archive();

        return back()->with('success', 'Lesson plan archived!');
    }
}
```

### AI Generation Controller

```php
// app/Http/Controllers/AIGenerationController.php

namespace App\Http\Controllers;

use App\Http\Requests\GenerateLessonRequest;
use App\Models\AIGeneration;
use App\Models\LessonPlan;
use App\Services\AIService;
use App\Services\LessonPlanService;
use Illuminate\Http\Request;
use Illuminate\Http\JsonResponse;
use Illuminate\View\View;

class AIGenerationController extends Controller
{
    public function __construct(
        private AIService $aiService,
        private LessonPlanService $lessonPlanService
    ) {}

    public function create(): View
    {
        return view('ai.generate');
    }

    public function generate(GenerateLessonRequest $request): JsonResponse
    {
        try {
            $context = $request->validated();
            $context['user_id'] = auth()->id();

            $generation = $this->aiService->generateLessonPlan($context);

            // Parse AI response and create lesson plan
            $lessonData = $this->parseAIResponse($generation->response);
            $lessonData['user_id'] = auth()->id();
            $lessonData['ai_generated'] = true;
            $lessonData['ai_generation_id'] = $generation->id;

            $lessonPlan = $this->lessonPlanService->create($lessonData);

            return response()->json([
                'success' => true,
                'lesson' => $lessonPlan,
                'generation' => $generation,
            ]);

        } catch (\Exception $e) {
            return response()->json([
                'success' => false,
                'message' => 'Failed to generate lesson plan. Please try again.',
                'error' => config('app.debug') ? $e->getMessage() : null,
            ], 500);
        }
    }

    public function stream(GenerateLessonRequest $request)
    {
        // Implementation for streaming AI responses
        // Uses Server-Sent Events or WebSockets
    }

    public function history(): View
    {
        $generations = AIGeneration::where('user_id', auth()->id())
            ->latest()
            ->paginate(20);

        return view('ai.history', compact('generations'));
    }

    public function show(AIGeneration $generation): View
    {
        $this->authorize('view', $generation);

        return view('ai.show', compact('generation'));
    }

    protected function parseAIResponse(string $response): array
    {
        // Parse JSON response from AI
        // Extract lesson plan structure, sections, etc.
        // Return formatted array for LessonPlanService::create()
        
        $decoded = json_decode($response, true);
        
        if (json_last_error() === JSON_ERROR_NONE) {
            return [
                'title' => $decoded['title'] ?? 'AI Generated Lesson',
                'description' => $decoded['description'] ?? '',
                'subject_id' => $decoded['subject_id'] ?? 1,
                'grade_level_id' => $decoded['grade_level_id'] ?? 1,
                'duration_minutes' => $decoded['duration'] ?? 60,
                'objectives' => $decoded['objectives'] ?? [],
                'sections' => $decoded['sections'] ?? [],
            ];
        }

        // Fallback parsing for non-JSON responses
        return [
            'title' => 'AI Generated Lesson',
            'description' => $response,
            'sections' => [],
        ];
    }
}
```

---

## Frontend Components

### Lesson Plan Editor Component (Livewire)

```php
// app/Livewire/LessonPlanEditor.php

namespace App\Livewire;

use App\Models\LessonPlan;
use App\Models\LessonSection;
use Livewire\Component;

class LessonPlanEditor extends Component
{
    public LessonPlan $lesson;
    public array $sections = [];
    public bool $saving = false;
    public bool $saved = false;

    public function mount(LessonPlan $lesson)
    {
        $this->lesson = $lesson;
        $this->sections = $lesson->sections->map(fn($s) => [
            'id' => $s->id,
            'type' => $s->section_type,
            'title' => $s->title,
            'content' => $s->content,
            'order' => $s->order,
            'duration' => $s->duration_minutes,
        ])->toArray();
    }

    public function addSection($type = 'custom')
    {
        $this->sections[] = [
            'type' => $type,
            'title' => ucfirst($type),
            'content' => '',
            'order' => count($this->sections),
            'duration' => null,
        ];

        $this->dispatch('section-added');
    }

    public function removeSection($index)
    {
        unset($this->sections[$index]);
        $this->sections = array_values($this->sections);

        // Reorder
        foreach ($this->sections as $i => &$section) {
            $section['order'] = $i;
        }
    }

    public function moveSection($index, $direction)
    {
        $targetIndex = $direction === 'up' ? $index - 1 : $index + 1;

        if ($targetIndex < 0 || $targetIndex >= count($this->sections)) {
            return;
        }

        $temp = $this->sections[$index];
        $this->sections[$index] = $this->sections[$targetIndex];
        $this->sections[$targetIndex] = $temp;

        // Reorder
        foreach ($this->sections as $i => &$section) {
            $section['order'] = $i;
        }
    }

    public function save()
    {
        $this->saving = true;

        $validated = $this->validate([
            'lesson.title' => 'required|string|max:255',
            'lesson.description' => 'nullable|string',
            'sections.*.type' => 'required|in:introduction,direct_instruction,guided_practice,independent_practice,assessment,closure,differentiation,homework,custom',
            'sections.*.title' => 'required|string|max:255',
            'sections.*.content' => 'required|string',
        ]);

        $this->lesson->update([
            'title' => $this->lesson->title,
            'description' => $this->lesson->description,
        ]);

        // Update sections
        foreach ($this->sections as $sectionData) {
            if (isset($sectionData['id'])) {
                LessonSection::find($sectionData['id'])->update($sectionData);
            } else {
                LessonSection::create([
                    'lesson_plan_id' => $this->lesson->id,
                    'section_type' => $sectionData['type'],
                    'title' => $sectionData['title'],
                    'content' => $sectionData['content'],
                    'order' => $sectionData['order'],
                    'duration_minutes' => $sectionData['duration'],
                ]);
            }
        }

        $this->saving = false;
        $this->saved = true;

        $this->dispatch('saved');

        session()->flash('message', 'Lesson plan saved successfully!');
    }

    public function render()
    {
        return view('livewire.lesson-plan-editor');
    }
}
```

---

## Testing Examples

### Feature Test for Lesson Plan Creation

```php
// tests/Feature/LessonPlanTest.php

namespace Tests\Feature;

use App\Models\User;
use App\Models\Subject;
use App\Models\GradeLevel;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class LessonPlanTest extends TestCase
{
    use RefreshDatabase;

    public function test_teacher_can_create_lesson_plan(): void
    {
        $user = User::factory()->teacher()->create();
        $subject = Subject::factory()->create();
        $gradeLevel = GradeLevel::factory()->create();

        $response = $this->actingAs($user)->post('/lessons', [
            'title' => 'Introduction to Fractions',
            'description' => 'Basic fraction concepts for 3rd grade',
            'subject_id' => $subject->id,
            'grade_level_id' => $gradeLevel->id,
            'duration_minutes' => 45,
            'objectives' => ['Understand numerator and denominator', 'Compare simple fractions'],
            'status' => 'draft',
        ]);

        $response->assertRedirect();
        $this->assertDatabaseHas('lesson_plans', [
            'title' => 'Introduction to Fractions',
            'user_id' => $user->id,
            'status' => 'draft',
        ]);
    }

    public function test_teacher_can_only_view_own_lessons(): void
    {
        $teacher1 = User::factory()->teacher()->create();
        $teacher2 = User::factory()->teacher()->create();

        $lesson = \App\Models\LessonPlan::factory()->create([
            'user_id' => $teacher2->id,
        ]);

        $response = $this->actingAs($teacher1)->get("/lessons/{$lesson->id}");

        $response->assertStatus(403);
    }

    public function test_mentor_can_view_all_lessons(): void
    {
        $mentor = User::factory()->mentor()->create();
        $teacher = User::factory()->teacher()->create();

        $lesson = \App\Models\LessonPlan::factory()->create([
            'user_id' => $teacher->id,
        ]);

        $response = $this->actingAs($mentor)->get("/lessons/{$lesson->id}");

        $response->assertStatus(200);
    }
}
```

### Unit Test for AI Service

```php
// tests/Unit/AIServiceTest.php

namespace Tests\Unit;

use App\Services\AIService;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class AIServiceTest extends TestCase
{
    use RefreshDatabase;

    public function test_build_lesson_plan_prompt(): void
    {
        $service = new AIService();

        $context = [
            'subject' => 'Mathematics',
            'grade_level' => 'Grade 3',
            'duration' => 60,
            'objectives' => ['Learn addition', 'Practice problems'],
        ];

        $prompt = $service->buildLessonPlanPrompt($context);

        $this->assertStringContainsString('Mathematics', $prompt);
        $this->assertStringContainsString('Grade 3', $prompt);
        $this->assertStringContainsString('60 minutes', $prompt);
    }
}
```

---

This technical guide provides a solid foundation for building your AI-powered lesson planning application. Each component is designed to be modular, testable, and scalable.
