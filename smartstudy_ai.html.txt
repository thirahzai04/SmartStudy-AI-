import React, { useState, useEffect, useMemo } from 'react';
import {
  BookOpen, Calendar, Timer, HelpCircle, Gamepad2, Settings, Home,
  Plus, Upload, FileText, Sparkles, Brain, Network, BarChart3,
  Lightbulb, CheckCircle2, XCircle, Trophy, Zap, Clock,
  Trash2, Play, Pause, RotateCcw, Award, Search, ArrowRight,
  ChevronRight, MessageSquare, Send, LogOut,
  Check, GripVertical, Shield, RefreshCw, FileUp,
  GraduationCap, School, Target, Edit3
} from 'lucide-react';

// ============================================================================
// SAFE FILE TEXT EXTRACTOR (PREVENTS BINARY PDF / JPEG STREAM CORRUPTION)
// ============================================================================
function isCorruptedBinarySnippet(str) {
  if (!str) return true;
  // Detect JPEG Huffman tables, PDF internal streams, or excessive non-word symbols
  if (/CDEFGHIJKLMNOPQRSTUVWXYZ|cdefghijklmnopqrstuvwxyz|endstream|endobj|xref|FlateDecode|JFIF|Adobe/i.test(str)) {
    return true;
  }
  const letters = (str.match(/[a-zA-Z]/g) || []).length;
  const words = (str.match(/\b[a-zA-Z]{3,}\b/g) || []).length;
  if (str.length > 25 && (letters / str.length < 0.55 || words < 3)) {
    return true;
  }
  return false;
}

function extractReadableFileText(file, callback) {
  if (!file) return;
  const fileName = file.name || 'Study_Material';
  const ext = fileName.split('.').pop()?.toLowerCase() || '';

  const reader = new FileReader();
  reader.onload = (ev) => {
    const raw = String(ev.target?.result || '');

    // For plain text / markdown files
    if (ext === 'txt' || ext === 'md' || ext === 'csv') {
      const cleanTxt = raw.replace(/\s+/g, ' ').trim();
      callback({
        text: cleanTxt.slice(0, 4500),
        isBinaryFallback: false,
        notice: `Extracted ${cleanTxt.length} characters from ${fileName}.`
      });
      return;
    }

    // For PDF / DOCX: attempt to extract human-readable text runs while stripping binary streams
    let extractedRuns = [];
    if (ext === 'pdf') {
      // Extract parenthesized PDF text literals (Tj / TJ operators) if uncompressed
      const parenMatches = raw.match(/\(([A-Za-z0-9 ,.;:?!'"\-/]{4,140})\)/g) || [];
      extractedRuns = parenMatches
        .map(m => m.slice(1, -1).trim())
        .filter(s => !isCorruptedBinarySnippet(s));
    }

    // Also scan for clean English/Malay multi-word sentences
    const sentenceMatches = raw.match(/[A-Z][a-z]{2,}(?:\s+[a-zA-Z0-9,.;:()\-]{2,}){4,}/g) || [];
    const cleanSentences = sentenceMatches.filter(s => !isCorruptedBinarySnippet(s));

    const combined = [...new Set([...extractedRuns, ...cleanSentences])]
      .join('. ')
      .replace(/\s+/g, ' ')
      .trim();

    if (combined.length >= 120 && !isCorruptedBinarySnippet(combined.slice(0, 200))) {
      callback({
        text: combined.slice(0, 4500),
        isBinaryFallback: false,
        notice: `Successfully extracted readable text from ${fileName}.`
      });
    } else {
      // Binary/Compressed PDF or Slide Deck -> Return clean empty string so domain-aware AI/fallback uses the filename & topic cleanly
      callback({
        text: '',
        isBinaryFallback: true,
        notice: `"${fileName}" uses compressed/image slide formatting. AI will generate clean study content & exam questions directly from your file title & topic (or you can paste slide notes below).`
      });
    }
  };
  reader.readAsText(file);
}

// ============================================================================
// GEMINI API & DOMAIN-AWARE FALLBACK ENGINE
// ============================================================================
const apiKey = ""; // Runtime-provided API key

async function callGeminiJSON(prompt, systemInstruction, responseSchema) {
  const url = `https://generativelanguage.googleapis.com/v1beta/models/gemini-3-flash-preview:generateContent?key=${apiKey}`;
  const payload = {
    contents: [{ parts: [{ text: prompt }] }],
    systemInstruction: { parts: [{ text: systemInstruction }] },
    generationConfig: {
      responseMimeType: "application/json",
      responseSchema: responseSchema
    }
  };

  let delay = 1000;
  for (let attempt = 0; attempt < 3; attempt++) {
    try {
      const response = await fetch(url, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(payload)
      });
      if (!response.ok) throw new Error(`HTTP ${response.status}`);
      const data = await response.json();
      const rawText = data?.candidates?.[0]?.content?.parts?.[0]?.text;
      if (!rawText) throw new Error("Empty response");
      return JSON.parse(rawText);
    } catch (err) {
      if (attempt === 2) throw err;
      await new Promise(r => setTimeout(r, delay));
      delay *= 2;
    }
  }
}

async function callGeminiText(prompt, systemInstruction) {
  const url = `https://generativelanguage.googleapis.com/v1beta/models/gemini-3-flash-preview:generateContent?key=${apiKey}`;
  const payload = {
    contents: [{ parts: [{ text: prompt }] }],
    systemInstruction: { parts: [{ text: systemInstruction }] }
  };
  const response = await fetch(url, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(payload)
  });
  if (!response.ok) throw new Error(`HTTP ${response.status}`);
  const data = await response.json();
  return data?.candidates?.[0]?.content?.parts?.[0]?.text || "Unable to answer right now.";
}

// Domain-Aware Study Pack Generator (Zero Binary Text Guaranteed)
function buildFallbackStudyPack(subject, topic, rawText, category) {
  const isUni = category === 'University Student (Ages 18+)';
  const combined = `${subject} ${topic}`.toLowerCase();
  const is3D = /3d|model|animat|blender|maya|mesh|rig|render|uv/.test(combined);
  const safeSnippet = rawText && !isCorruptedBinarySnippet(rawText)
    ? rawText.slice(0, 160).replace(/\s+/g, ' ').trim()
    : '';

  if (is3D) {
    return {
      summary: {
        overview: `A structured studio guide for ${topic} (${subject}), covering clean quad topology, non-destructive modifiers, UV unwrapping, and PBR shading workflows.`,
        keyPoints: [
          "Mesh Fundamentals: Every 3D polygon object is built from Vertices (points), Edges (segments), and Faces (polygons).",
          "Clean Topology: Prefer 4-sided quads and continuous edge loops so models subdivide and deform cleanly without pinching.",
          "Modifiers & Transforms: Use non-destructive modifiers (Mirror, Bevel, Subdivision) and always Apply Scale (1,1,1) before UV unwrapping.",
          safeSnippet ? `Lecture Note Highlight: "${safeSnippet}..."` : "UV & Lighting: Place UV seams along hidden edges and use 3-point lighting (Key, Fill, Rim) to showcase silhouette depth."
        ],
        formulasOrTerms: [
          { term: "Quad Topology", definition: "Four-sided polygon structure that ensures predictable edge flow and smooth subdivision." },
          { term: "UV Unwrapping", definition: "Projecting 3D mesh coordinates (X, Y, Z) onto a flat 2D texture plane (U, V)." },
          { term: "Surface Normals", definition: "Directional vectors perpendicular to each polygon face that control lighting and shading." }
        ]
      },
      mindMap: {
        center: topic,
        branches: [
          { title: "Mesh Components", children: ["Vertices (Points)", "Edges (Segments)", "Quad Faces (Polygons)"] },
          { title: "Modeling Tools", children: ["Extrude & Inset", "Edge Loops & Bevel", "Non-Destructive Modifiers"] },
          { title: "UV & Materials", children: ["Seam Placement", "UV Island Packing", "PBR Roughness & Metallic"] },
          { title: "Scene & Render", children: ["Apply Transforms", "Clean Non-Manifold", "3-Point Lighting"] }
        ]
      },
      infographic: {
        headline: `${topic}: 3D Production Pipeline`,
        stats: [
          { label: "Core Elements", value: "3", note: "Vertices, Edges & Faces" },
          { label: "Ideal Polygon", value: "Quad", note: "4-sided clean mesh flow" },
          { label: "Key Pre-Step", value: "1,1,1", note: "Apply Scale before UV/Bevel" }
        ],
        steps: [
          { step: "1. Blockout & Topology", desc: "Shape primary proportions using clean quad geometry and mirror modifiers." },
          { step: "2. Refine & Bevel", desc: "Add supporting edge loops and subtle bevels so edges catch realistic highlights." },
          { step: "3. UV Unwrap & Light", desc: "Mark hidden seams, unwrap evenly, apply PBR shaders, and render with 3-point lighting." }
        ],
        takeaway: "Clean quad topology and applied transforms prevent 90% of shading and texturing errors in 3D modeling."
      },
      easyExplanation: {
        analogyTitle: `Think of ${topic} like Tailoring a Suit`,
        analogyText: "A 3D mesh is like a 3D mannequin, and UV unwrapping is like cutting along the hidden seams of a suit so the fabric lies completely flat on a table. Once flat, you can paint patterns onto it cleanly without stretching!",
        hardConceptBreakdown: [
          {
            concept: "Why non-manifold geometry breaks models",
            simpleTruth: "Non-manifold edges (like 3 faces sharing 1 edge) cannot exist in the real world, so smoothing and 3D printing tools get confused."
          },
          {
            concept: "Why we Apply Scale before Beveling or Unwrapping",
            simpleTruth: "If an object is stretched in Object Mode, tools still measure its old unstretched size—applying scale resets its ruler to 1:1:1."
          }
        ]
      },
      quickQuiz: [
        {
          question: "What are the three fundamental elements that form a 3D polygon mesh?",
          options: ["Vertices, Edges, and Faces", "Pixels, Layers, and Brushes", "Keyframes, Bones, and Audio", "Lights, Cameras, and Renderers"],
          correctIndex: 0,
          explanation: "Vertices connect to form edges, and closed edges form polygon faces."
        },
        {
          question: "Why is quad-based topology preferred over N-gons in 3D modeling?",
          options: ["Quads subdivide predictably and deform smoothly", "Quads cannot hold textures", "Quads automatically create 3-point lights", "Quads delete surface normals"],
          correctIndex: 0,
          explanation: "Four-sided quads maintain clean edge loops during subdivision and animation."
        },
        {
          question: "What is the purpose of UV unwrapping?",
          options: ["Flattening a 3D surface onto a 2D coordinate map for texturing", "Increasing polygon count by 10x", "Simulating rigid body gravity", "Exporting keyframe graphs"],
          correctIndex: 0,
          explanation: "UV unwrapping maps 3D geometry onto 2D U/V coordinates so textures wrap accurately."
        }
      ]
    };
  }

  return {
    summary: {
      overview: isUni
        ? `An academic synthesis of ${topic} within ${subject}, emphasizing core theoretical frameworks, analytical models, and exam-critical mechanisms.`
        : `A clear, SPM-focused study guide for ${topic} in ${subject}, breaking down core definitions, key steps, and scoring tips.`,
      keyPoints: [
        `Core Foundation: ${topic} establishes the primary principles governing how components interact in ${subject}.`,
        `Key Mechanism: Understanding cause-and-effect relationships in ${topic} prevents common exam pitfalls.`,
        safeSnippet ? `Source Highlight: "${safeSnippet}..."` : `Practical Application: ${topic} directly connects theoretical rules to real-world problem solving.`,
        isUni
          ? `Critical Evaluation: Compare competing models and boundary conditions when analyzing ${topic} in exams.`
          : `Exam Technique: Always state the exact definition first before showing working or examples for ${topic}.`
      ],
      formulasOrTerms: [
        { term: `Primary Principle of ${topic}`, definition: `The foundational rule or definition that anchors all sub-concepts in ${topic}.` },
        { term: `${subject} Analytical Framework`, definition: `A structured method used to break down complex ${topic} problems step-by-step.` },
        { term: `Key Variable / Factor`, definition: `The critical element whose change directly alters the outcome in ${topic}.` }
      ]
    },
    mindMap: {
      center: topic,
      branches: [
        { title: "Core Definitions", children: [`Meaning of ${topic}`, "Key Terminology", "Scope & Boundaries"] },
        { title: "Key Mechanisms", children: ["Input / Triggers", "Core Process", "Primary Output"] },
        { title: "Applications", children: [isUni ? "Industry Case Studies" : "Daily Life Examples", "Problem Solving", "Lab / Practical Use"] },
        { title: "Exam Focus", children: ["Common Mistakes", "High-Yield Questions", "Quick Recall Cues"] }
      ]
    },
    infographic: {
      headline: `${topic}: Visual Cheat Sheet`,
      stats: [
        { label: "Core Pillars", value: "3", note: "Foundational concepts to master" },
        { label: "Exam Weightage", value: "High", note: isUni ? "Frequent midterm/final theme" : "Popular structured question" },
        { label: "Mastery Target", value: "85%+", note: "Recommended diagnostic score" }
      ],
      steps: [
        { step: "1. Grasp the Core", desc: `Define ${topic} clearly in your own words without looking at notes.` },
        { step: "2. Map Relationships", desc: `Connect how variables in ${topic} influence one another.` },
        { step: "3. Apply & Test", desc: `Solve targeted ${subject} problems under timed conditions.` }
      ],
      takeaway: `Mastering ${topic} unlocks higher-order questions across ${subject}.`
    },
    easyExplanation: {
      analogyTitle: `Think of ${topic} like a Smart City Traffic System`,
      analogyText: `Imagine a busy city trying to move cars smoothly without gridlock. In ${subject}, ${topic} acts just like the central traffic control system—it sets the rules, directs flow where it is needed most, and keeps everything balanced even when pressure increases.`,
      hardConceptBreakdown: [
        {
          concept: `Why ${topic} behaves differently under extreme conditions`,
          simpleTruth: `Just like a bridge has a weight limit, every system in ${topic} has a threshold where normal rules shift into a new state.`
        },
        {
          concept: `Connecting ${topic} to broader ${subject} themes`,
          simpleTruth: `Don't memorize isolated facts—ask "What happens next if I change one piece?" and the whole chain makes sense.`
        }
      ]
    },
    quickQuiz: [
      {
        question: `What is the primary purpose of studying ${topic} within ${subject}?`,
        options: [
          `To understand core mechanisms and apply them to solve ${subject} problems`,
          `To memorize unrelated historical dates`,
          `To replace all foundational concepts in ${subject}`,
          `It has no practical or theoretical relevance`
        ],
        correctIndex: 0,
        explanation: `${topic} provides essential principles and problem-solving frameworks used throughout ${subject}.`
      },
      {
        question: `Which study strategy is most effective for mastering ${topic}?`,
        options: [
          `Passive re-reading without testing recall`,
          `Mapping cause-and-effect links and practicing active recall questions`,
          `Skipping definitions and guessing formulas`,
          `Cramming five minutes before the exam`
        ],
        correctIndex: 1,
        explanation: `Active recall and structured concept mapping dramatically improve long-term retention for ${topic}.`
      },
      {
        question: `When answering an exam question on ${topic}, what should you establish first?`,
        options: [
          `Unrelated background trivia`,
          `Clear definition of key terms and identification of given variables`,
          `Only the final conclusion without reasoning`,
          `Personal opinion without evidence`
        ],
        correctIndex: 1,
        explanation: `Defining key concepts and identifying variables sets up a logical, full-mark answer.`
      }
    ]
  };
}

// 15-Question Diagnostic Generator (10 MCQ + 5 Subjective Short Answer)
function buildFallback15Diagnostic(subject, topic) {
  const combined = `${subject} ${topic}`.toLowerCase();
  const is3D = /3d|model|animat|blender|maya|mesh|rig|render|uv/.test(combined);
  const isITBiz = /entrepreneur|business|startup|lean|canvas|marketing/.test(combined);
  const isDB = /database|sql|normaliz|erd|table|query/.test(combined);

  let mcqBank = [];
  let shortBank = [];

  if (is3D) {
    mcqBank = [
      {
        subTopic: "Mesh & Polygon Topology",
        question: `In ${topic} (${subject}), what are the three fundamental building blocks of a 3D polygon mesh?`,
        options: ["Vertices, Edges, and Faces (Polygons)", "Pixels, Layers, and Vectors", "Keyframes, Bones, and Shaders", "Cameras, Lights, and Viewports"],
        correctIndex: 0,
        explanation: "Every 3D polygon mesh is constructed from vertices (3D points), edges (lines connecting two vertices), and faces (closed surfaces formed by 3 or more edges)."
      },
      {
        subTopic: "Mesh & Polygon Topology",
        question: "Why is quad-based topology (4-sided polygons) generally preferred over triangles or N-gons during 3D modeling?",
        options: ["Quads subdivide cleanly and deform smoothly during animation", "Quads cannot be rendered in modern game engines", "Quads eliminate the need for UV coordinates", "Quads automatically apply photorealistic textures"],
        correctIndex: 0,
        explanation: "Quad topology produces predictable edge loops, clean subdivision surfaces, and smooth deformation when rigged and animated."
      },
      {
        subTopic: "3D Modeling Tools & Modifiers",
        question: "Which modeling operation creates new geometry by pulling out a face, edge, or vertex along a normal or axis?",
        options: ["Extrude", "Decimate", "Bake", "Rigging"],
        correctIndex: 0,
        explanation: "Extrusion extends existing geometry outward or inward to create new faces and volume while maintaining connected topology."
      },
      {
        subTopic: "3D Modeling Tools & Modifiers",
        question: "What is the primary purpose of applying a Bevel operation to sharp edges on a 3D model?",
        options: ["To catch realistic specular highlights and soften hard edges", "To delete hidden interior faces", "To convert NURBS curves into audio tracks", "To reduce texture file size"],
        correctIndex: 0,
        explanation: "Real-world objects rarely have infinitely sharp 90-degree edges; beveling creates chamfers that catch light naturally."
      },
      {
        subTopic: "Surface Normals & Shading",
        question: "What happens visually in a 3D viewport or render when a face's surface normal is flipped inward?",
        options: ["The face may appear inside-out, dark, or invisible with backface culling", "The model doubles its polygon count", "The timeline playback speed increases", "The UV map automatically unwraps"],
        correctIndex: 0,
        explanation: "Surface normals define which direction a polygon faces; inverted normals cause shading artifacts and backface culling issues."
      },
      {
        subTopic: "UV Mapping & Texturing",
        question: "What is UV unwrapping in the 3D production pipeline?",
        options: ["Flattening a 3D mesh surface onto a 2D coordinate plane for texturing", "Adding virtual skeletons to a character", "Calculating global illumination bounce light", "Exporting keyframe animation curves"],
        correctIndex: 0,
        explanation: "UV unwrapping maps 3D mesh coordinates (X, Y, Z) onto a 2D texture space (U, V) so 2D images wrap accurately around the model."
      },
      {
        subTopic: "Materials & PBR Workflow",
        question: "In Physically Based Rendering (PBR), which map controls how shiny or matte a surface appears?",
        options: ["Roughness Map", "Displacement Map", "Opacity Map", "Wireframe Map"],
        correctIndex: 0,
        explanation: "The Roughness map determines micro-surface scattering: low roughness yields mirror-like reflections, while high roughness produces matte surfaces."
      },
      {
        subTopic: "Transformations & Pivot Points",
        question: "Why is setting an accurate Origin / Pivot Point essential before assembling or animating a 3D object?",
        options: ["All rotation, scaling, and mirror operations occur relative to the pivot point", "It automatically fixes non-manifold geometry", "It increases render resolution to 4K", "It locks the camera focal length"],
        correctIndex: 0,
        explanation: "Transformations such as rotation (e.g., a door hinge) and symmetry modifiers rely directly on the object's pivot location."
      },
      {
        subTopic: "Scene Optimization & Clean Geometry",
        question: "What is non-manifold geometry in 3D modeling?",
        options: ["Impossible geometry in the real world, such as internal faces or edges shared by 3+ faces", "Any model built using symmetry modifiers", "A high-resolution sculpted mesh", "A mesh textured with procedural shaders"],
        correctIndex: 0,
        explanation: "Non-manifold geometry breaks 3D printing, subdivision smoothing, and boolean operations and must be cleaned up."
      },
      {
        subTopic: "Lighting & Rendering Pipeline",
        question: "In a classic three-point lighting setup for showcasing a 3D model, what is the role of the Rim (Back) Light?",
        options: ["To separate the subject's silhouette from the background", "To cast the primary dominant shadow", "To eliminate all shadows completely", "To generate UV seams automatically"],
        correctIndex: 0,
        explanation: "A rim light illuminates the edges of the 3D model from behind, creating depth and separating it cleanly from the background."
      }
    ];

    shortBank = [
      {
        subTopic: "Mesh & Polygon Topology",
        question: `Explain the difference between a Vertex, an Edge, and a Face in ${topic}.`,
        modelAnswer: "A vertex is a single point in 3D space, an edge is a straight line connecting two vertices, and a face (polygon) is a flat surface enclosed by three or more edges.",
        keywords: ["vertex", "edge", "face", "point", "line", "surface", "polygon"],
        explanation: "Understanding vertices, edges, and faces is the foundation of polygon modeling."
      },
      {
        subTopic: "3D Modeling Tools & Modifiers",
        question: "Why do 3D artists use non-destructive modifiers (such as Mirror or Subdivision Surface) during modeling?",
        modelAnswer: "Non-destructive modifiers allow artists to preview symmetry or smoothness in real time and adjust parameters freely without permanently altering the underlying base mesh.",
        keywords: ["non-destructive", "symmetry", "smooth", "base", "edit", "preview", "adjust"],
        explanation: "Non-destructive workflows save time and make iterative design adjustments easy."
      },
      {
        subTopic: "UV Mapping & Texturing",
        question: "Briefly describe what UV seams are and why placement matters when unwrapping a 3D model.",
        modelAnswer: "UV seams are edges marked where the 3D mesh is cut open to flatten into 2D space. Placing them in less visible areas hides texture stretching or visible texture borders.",
        keywords: ["seam", "cut", "flatten", "2d", "hidden", "stretch", "texture"],
        explanation: "Smart seam placement minimizes distortion and keeps texture transitions invisible."
      },
      {
        subTopic: "Scene Optimization & Clean Geometry",
        question: "What problems can occur if you forget to apply Scale transformations before UV unwrapping or beveling?",
        modelAnswer: "Unapplied non-uniform scale causes uneven bevel widths and stretched UV islands because operations calculate using unscaled local object dimensions.",
        keywords: ["scale", "stretch", "uneven", "bevel", "uv", "transform", "dimension"],
        explanation: "Applying scale resets object scale to (1,1,1) so modeling tools behave uniformly."
      },
      {
        subTopic: "Lighting & Rendering Pipeline",
        question: "Compare real-time viewport rendering with path-traced final rendering in 3D production.",
        modelAnswer: "Real-time rendering prioritizes fast frame rates using approximations for immediate feedback, whereas path-traced rendering simulates physical light bounces for photorealism at higher render times.",
        keywords: ["real-time", "fast", "light", "bounce", "photorealistic", "approximation", "time"],
        explanation: "Artists model in real-time shading and switch to path tracing for final presentation renders."
      }
    ];
  } else if (isITBiz) {
    mcqBank = Array.from({ length: 10 }, (_, i) => {
      const subs = ["Value Proposition & Lean Canvas", "Customer Segmentation", "Revenue Streams & Pricing", "MVP Validation", "Go-To-Market Strategy"];
      const st = subs[i % subs.length];
      return {
        subTopic: st,
        question: `[Q${i + 1} • ${st}] Which action best strengthens an early-stage tech venture in ${topic}?`,
        options: [
          `Validating real customer pain points through interviews and a Minimum Viable Product (MVP)`,
          `Building full-scale infrastructure before talking to any target users`,
          `Ignoring competitor analysis and unit economics`,
          `Focusing solely on vanity metrics rather than user retention`
        ],
        correctIndex: 0,
        explanation: `In ${st}, validated learning from real users minimizes risk before heavy engineering investment.`
      };
    });
    shortBank = Array.from({ length: 5 }, (_, i) => {
      const subs = ["Value Proposition & Lean Canvas", "Customer Segmentation", "Revenue Streams & Pricing", "MVP Validation", "Go-To-Market Strategy"];
      const st = subs[i % subs.length];
      return {
        subTopic: st,
        question: `[Q${i + 11}] Explain how ${st} helps an IT startup reduce market risk in ${topic}.`,
        modelAnswer: `${st} forces founders to test core assumptions with target users early, ensuring the product solves a genuine problem with a sustainable business model.`,
        keywords: ["customer", "problem", "validate", "mvp", "value", "market", "assumption"],
        explanation: "Evidence-based entrepreneurship aligns product features with proven user demand."
      };
    });
  } else if (isDB) {
    mcqBank = Array.from({ length: 10 }, (_, i) => {
      const subs = ["Entity-Relationship Modeling", "Database Normalization (1NF–3NF)", "SQL Queries & Joins", "Primary & Foreign Keys", "ACID Transactions"];
      const st = subs[i % subs.length];
      return {
        subTopic: st,
        question: `[Q${i + 1} • ${st}] What is a core objective of ${st} in ${topic}?`,
        options: [
          `Eliminating data redundancy while preserving referential integrity across relational tables`,
          `Storing all application attributes inside a single unindexed text file`,
          `Allowing duplicate primary keys to speed up insertion`,
          `Disabling foreign key constraints in production databases`
        ],
        correctIndex: 0,
        explanation: `${st} ensures clean relational structure, accurate queries, and anomaly-free updates.`
      };
    });
    shortBank = Array.from({ length: 5 }, (_, i) => {
      const subs = ["Entity-Relationship Modeling", "Database Normalization (1NF–3NF)", "SQL Queries & Joins", "Primary & Foreign Keys", "ACID Transactions"];
      const st = subs[i % subs.length];
      return {
        subTopic: st,
        question: `[Q${i + 11}] Briefly explain the role of ${st} when designing a reliable relational database.`,
        modelAnswer: `${st} structures tables and constraints so data remains consistent, avoids update/delete anomalies, and supports efficient relational queries.`,
        keywords: ["table", "key", "redundancy", "integrity", "anomaly", "relation", "data"],
        explanation: "Sound database design prevents anomalies and enforces integrity."
      };
    });
  } else {
    const subTopics = [
      `${topic} Core Definitions`,
      `${topic} Key Mechanisms`,
      `${topic} Practical Applications`,
      `${topic} Problem-Solving Steps`,
      `${topic} Critical Evaluation`
    ];
    mcqBank = Array.from({ length: 10 }, (_, i) => {
      const st = subTopics[i % subTopics.length];
      return {
        subTopic: st,
        question: `[${st}] Which statement accurately describes a foundational principle of ${topic} in ${subject}?`,
        options: [
          `It defines how core variables and rules interact systematically within ${topic}`,
          `It operates without any connection to ${subject} fundamentals`,
          `It only applies when all system parameters remain undefined`,
          `It contradicts standard analytical methods used in ${subject}`
        ],
        correctIndex: 0,
        explanation: `In ${st}, mastering how core principles and variables interact is essential for solving ${subject} exam questions.`
      };
    });
    shortBank = Array.from({ length: 5 }, (_, i) => {
      const st = subTopics[i % subTopics.length];
      return {
        subTopic: st,
        question: `Briefly explain the significance of ${st} and provide one concrete example in ${subject}.`,
        modelAnswer: `${st} is essential because it explains how core principles of ${topic} work in practice. For example, applying ${st} lets students analyze and solve real ${subject} problems step-by-step.`,
        keywords: [topic.toLowerCase().split(' ')[0], 'principle', 'example', 'system', 'process', 'important', 'because', 'used'],
        explanation: `A complete short answer defines ${st} clearly and connects it to an application in ${subject}.`
      };
    });
  }

  return [
    ...mcqBank.map((q, i) => ({ id: i + 1, type: 'mcq', ...q })),
    ...shortBank.map((q, i) => ({ id: i + 11, type: 'short', ...q }))
  ];
}

// Exam Hero Battle Question Generator (Clean Domain-Aware & Safe Notes Parsing)
function buildFallbackBattleQuestions(subject, topic, rawNotes = '') {
  const combined = `${subject} ${topic}`.toLowerCase();
  const is3D = /3d|model|animat|blender|maya|mesh|rig|render|uv/.test(combined);
  const cleanNotes = !isCorruptedBinarySnippet(rawNotes) ? (rawNotes || '').trim() : '';

  // 1. If clean human-readable text notes were pasted/extracted, build questions from clean sentences
  if (cleanNotes.length > 60) {
    const sentences = cleanNotes
      .split(/[.!?\n]+/)
      .map(s => s.trim())
      .filter(s => s.length >= 28 && s.length <= 160 && !isCorruptedBinarySnippet(s));

    if (sentences.length >= 3) {
      return Array.from({ length: 8 }, (_, i) => {
        const fact = sentences[i % sentences.length];
        return {
          id: i + 1,
          question: `Notes Battle Q${i + 1} (${topic}): According to your uploaded study notes, which statement is true?`,
          options: [
            fact,
            `${topic} has no practical rules or definitions in ${subject}`,
            `None of the principles in ${subject} apply to exam problems`,
            `All variables in ${topic} should be ignored during evaluation`
          ],
          correctIndex: 0,
          explanation: `Verified directly from your notes: "${fact}"`
        };
      });
    }
  }

  // 2. Domain-specific exam battle questions (e.g., 3D Modeling / 3D Animation)
  if (is3D) {
    const bank3D = [
      {
        question: `Speed Round 1 (${topic}): Which three elements make up every 3D polygon mesh?`,
        options: ["Vertices, Edges, and Faces", "Pixels, Vectors, and Layers", "Keyframes, Audio, and Cameras", "Shaders, Lights, and Viewports"],
        correctIndex: 0,
        explanation: "Vertices (points), edges (lines), and faces (closed surfaces) are the core building blocks of 3D meshes."
      },
      {
        question: `Speed Round 2 (${topic}): Why do 3D modelers prefer 4-sided quads over N-gons?`,
        options: ["Quads subdivide cleanly and maintain predictable edge loops", "Quads cannot be UV unwrapped", "Quads eliminate the need for lighting", "Quads automatically rig characters"],
        correctIndex: 0,
        explanation: "Quad topology ensures smooth subdivision surfaces and clean deformation during animation."
      },
      {
        question: `Speed Round 3 (${topic}): What does the Extrude tool do in polygon modeling?`,
        options: ["Pulls out new connected geometry from selected faces, edges, or vertices", "Deletes all hidden backfaces", "Converts textures into wireframe", "Resets camera focal length"],
        correctIndex: 0,
        explanation: "Extrusion extends geometry along a normal or axis to create new volume."
      },
      {
        question: `Speed Round 4 (${topic}): Why should you Apply Scale (1,1,1) before UV unwrapping or beveling?`,
        options: ["To prevent stretched UV islands and uneven bevel widths", "To double the render resolution", "To flip all surface normals inward", "To lock viewport navigation"],
        correctIndex: 0,
        explanation: "Unapplied non-uniform scale distorts bevel proportions and UV projections."
      },
      {
        question: `Speed Round 5 (${topic}): What is the purpose of UV unwrapping a 3D model?`,
        options: ["Mapping 3D mesh surfaces onto a flat 2D coordinate plane for textures", "Adding inverse kinematics to bones", "Baking global illumination shadows", "Reducing polygon count automatically"],
        correctIndex: 0,
        explanation: "UV unwrapping projects 3D coordinates (X,Y,Z) onto 2D texture space (U,V)."
      },
      {
        question: `Speed Round 6 (${topic}): What happens when a polygon's surface normal is inverted?`,
        options: ["The face shades incorrectly or appears invisible with backface culling", "The model exports twice as fast", "The rough roughness map turns metallic", "Edge loops automatically bevel"],
        correctIndex: 0,
        explanation: "Surface normals indicate the front-facing direction of a polygon for lighting."
      },
      {
        question: `Speed Round 7 (${topic}): Which PBR texture map controls whether a surface looks glossy or matte?`,
        options: ["Roughness Map", "Alpha Opacity Map", "Wireframe Map", "Camera Depth Map"],
        correctIndex: 0,
        explanation: "Roughness controls micro-surface light scattering: low = shiny, high = matte."
      },
      {
        question: `Speed Round 8 (${topic}): In 3-point lighting, which light separates the 3D model's silhouette from the background?`,
        options: ["Rim (Back) Light", "Fill Light", "Ambient Occlusion", "Environment Fog"],
        correctIndex: 0,
        explanation: "The rim light highlights the edges from behind to create depth and separation."
      }
    ];
    return bank3D.map((item, idx) => ({ id: idx + 1, ...item }));
  }

  // 3. General clean domain-tailored exam questions
  const templates = [
    {
      q: `Speed Round 1 (${topic}): Which approach yields the highest accuracy when solving ${subject} exam questions?`,
      opts: [
        `Applying the core principles of ${topic} step-by-step while checking constraints`,
        `Skipping definitions and guessing the final answer`,
        `Ignoring given parameters and boundary conditions`,
        `Using unrelated formulas from another topic`
      ],
      exp: `Systematic step-by-step application of ${topic} rules prevents careless exam errors.`
    },
    {
      q: `Speed Round 2 (${topic}): What should you identify first before analyzing a problem in ${topic}?`,
      opts: [
        `The key given variables, definitions, and target outcome`,
        `Unrelated historical trivia about ${subject}`,
        `Only the longest sentence in the question`,
        `Random assumptions not stated in the problem`
      ],
      exp: `Identifying given variables and core definitions frames the exact method needed.`
    },
    {
      q: `Speed Round 3 (${topic}): Why is understanding cause-and-effect relationships crucial in ${topic}?`,
      opts: [
        `It predicts how changing one variable impacts the entire ${subject} system`,
        `It eliminates the need to revise past exam papers`,
        `It guarantees full marks without showing any reasoning`,
        `It only matters for multiple-choice guesses`
      ],
      exp: `Cause-and-effect mastery lets you solve higher-order application questions in ${subject}.`
    },
    {
      q: `Speed Round 4 (${topic}): Which revision technique builds the strongest exam recall for ${topic}?`,
      opts: [
        `Active recall testing combined with visual concept mapping`,
        `Passively skimming notes once without testing yourself`,
        `Memorizing isolated words without understanding meaning`,
        `Leaving all revision until 10 minutes before the exam`
      ],
      exp: `Active recall and concept mapping strengthen neural pathways for fast exam retrieval.`
    },
    {
      q: `Speed Round 5 (${topic}): When comparing two models or methods in ${topic}, what earns full marks?`,
      opts: [
        `Stating clear criteria, similarities, differences, and a justified conclusion`,
        `Listing only one vague word without explanation`,
        `Writing unrelated definitions from another chapter`,
        `Leaving the comparison blank`
      ],
      exp: `Structured criteria-based comparisons demonstrate deep mastery in ${subject}.`
    },
    {
      q: `Speed Round 6 (${topic}): What is a common mistake students make under exam time pressure in ${topic}?`,
      opts: [
        `Overlooking boundary conditions or misreading key command words`,
        `Double-checking units and core definitions`,
        `Structuring answers clearly with supporting evidence`,
        `Managing time evenly across all sections`
      ],
      exp: `Always underline command words (e.g., Explain, Compare, Evaluate) and verify conditions.`
    },
    {
      q: `Speed Round 7 (${topic}): How does ${topic} connect to real-world applications in ${subject}?`,
      opts: [
        `It provides practical frameworks used to design, analyze, and optimize real systems`,
        `It has zero connection to practical problem solving`,
        `It only exists as an abstract vocabulary list`,
        `It contradicts all modern practices in ${subject}`
      ],
      exp: `Connecting theory in ${topic} to real-world use cases deepens conceptual understanding.`
    },
    {
      q: `Speed Round 8 (${topic}): Final Boss Check — What is the golden rule for mastering ${topic}?`,
      opts: [
        `Master foundational concepts first, then practice timed exam-style problems`,
        `Skip foundational definitions and jump straight to guessing`,
        `Avoid reviewing mistakes made on practice quizzes`,
        `Study without clear goals or time management`
      ],
      exp: `Strong foundations + timed active practice = top exam performance!`
    }
  ];

  return templates.map((t, i) => ({
    id: i + 1,
    question: t.q,
    options: t.opts,
    correctIndex: 0,
    explanation: t.exp
  }));
}

// ============================================================================
// CUTE AI STUDY ROBOT MASCOT (INSPIRED BY SMARTSTUDY AI CONCEPT MOCKUP)
// ============================================================================
function CuteStudyRobot({ studentName, onInteract }) {
  const tips = [
    `Hi ${studentName}! Ready to turn lecture slides into visual mind maps?`,
    "Tip: Use Study Time Challenge for 25-minute focus sprints!",
    "Test weak topics in Know Your Subject before your exam!",
    "Upload your notes in Exam Hero to battle custom questions!"
  ];
  const [tipIdx, setTipIdx] = useState(0);

  const handleClick = () => {
    setTipIdx((prev) => (prev + 1) % tips.length);
    if (onInteract) onInteract();
  };

  return (
    <div
      onClick={handleClick}
      title="Click StudyBot for a new study tip!"
      className="flex flex-col sm:flex-row items-center gap-3 cursor-pointer select-none group"
    >
      <div className="bg-white/95 backdrop-blur-md text-indigo-950 px-4 py-3 rounded-2xl rounded-br-sm shadow-xl border border-white/70 max-w-[240px] text-xs font-bold leading-snug relative transition-all duration-300 group-hover:-translate-y-1">
        <div className="flex items-center justify-between gap-2 text-[10px] font-extrabold uppercase tracking-wider text-indigo-600 mb-1">
          <span className="flex items-center gap-1">
            <Sparkles className="w-3 h-3 text-amber-500 animate-pulse" /> StudyBot AI
          </span>
          <span className="text-[9px] text-slate-400 font-semibold">Tap me</span>
        </div>
        <p>{tips[tipIdx]}</p>
      </div>

      <div className="relative w-32 h-32 sm:w-36 sm:h-36 shrink-0 transition-transform duration-300 group-hover:scale-105 animate-[bounce_4s_ease-in-out_infinite]">
        <div className="absolute inset-2 rounded-full bg-cyan-300/25 blur-xl group-hover:bg-amber-300/30 transition-colors" />
        <svg viewBox="0 0 180 180" className="w-full h-full drop-shadow-2xl relative z-10">
          <defs>
            <linearGradient id="botBody" x1="0%" y1="0%" x2="100%" y2="100%">
              <stop offset="0%" stopColor="#FFFFFF" />
              <stop offset="100%" stopColor="#E0E7FF" />
            </linearGradient>
            <linearGradient id="visorGrad" x1="0%" y1="0%" x2="100%" y2="100%">
              <stop offset="0%" stopColor="#1E1B4B" />
              <stop offset="100%" stopColor="#312E81" />
            </linearGradient>
            <linearGradient id="bookCover" x1="0%" y1="0%" x2="100%" y2="100%">
              <stop offset="0%" stopColor="#7C3AED" />
              <stop offset="100%" stopColor="#4F46E5" />
            </linearGradient>
          </defs>

          <circle cx="90" cy="96" r="68" fill="rgba(255,255,255,0.16)" stroke="rgba(255,255,255,0.28)" strokeWidth="1.5" />

          {/* Floating Sparkle Stars */}
          <circle cx="30" cy="48" r="2.5" fill="#FDE047" />
          <circle cx="152" cy="64" r="2" fill="#38BDF8" />
          <circle cx="146" cy="128" r="2.5" fill="#F472B6" />

          {/* Graduation Mortarboard Cap */}
          <polygon points="90,12 142,29 90,45 38,29" fill="#1E1B4B" stroke="#818CF8" strokeWidth="2" />
          <path d="M62,36 L62,48 C62,54 118,54 118,48 L118,36" fill="#312E81" />
          <line x1="132" y1="31" x2="144" y2="50" stroke="#FBBF24" strokeWidth="3" strokeLinecap="round" />
          <circle cx="144" cy="52" r="3.5" fill="#F59E0B" />

          {/* Ear Pods */}
          <rect x="33" y="72" width="11" height="26" rx="5.5" fill="#818CF8" />
          <rect x="136" y="72" width="11" height="26" rx="5.5" fill="#818CF8" />

          {/* Head */}
          <rect x="42" y="48" width="96" height="68" rx="32" fill="url(#botBody)" stroke="#C7D2FE" strokeWidth="2.5" />
          <rect x="52" y="60" width="76" height="44" rx="20" fill="url(#visorGrad)" />

          {/* Happy Glowing Cyan Eyes */}
          <path d="M66,81 Q73,71 80,81" fill="none" stroke="#38BDF8" strokeWidth="4.5" strokeLinecap="round" />
          <path d="M100,81 Q107,71 114,81" fill="none" stroke="#38BDF8" strokeWidth="4.5" strokeLinecap="round" />

          {/* Rosy Cheeks & Smile */}
          <ellipse cx="64" cy="90" rx="5" ry="3" fill="#F472B6" opacity="0.75" />
          <ellipse cx="116" cy="90" rx="5" ry="3" fill="#F472B6" opacity="0.75" />
          <path d="M83,90 Q90,97 97,90" fill="none" stroke="#38BDF8" strokeWidth="3.2" strokeLinecap="round" />

          {/* Waving Hand */}
          <g>
            <path d="M44,126 Q24,114 22,96" fill="none" stroke="#E0E7FF" strokeWidth="10" strokeLinecap="round" />
            <circle cx="22" cy="93" r="8" fill="#FFFFFF" stroke="#A5B4FC" strokeWidth="2" />
            <path d="M13,86 Q10,80 15,76" fill="none" stroke="#FBBF24" strokeWidth="2.5" strokeLinecap="round" />
          </g>

          {/* Torso & Open Study Book */}
          <rect x="56" y="118" width="68" height="44" rx="20" fill="url(#botBody)" stroke="#C7D2FE" strokeWidth="2" />
          <g transform="translate(52, 124)">
            <path d="M4,6 L38,12 L38,42 L4,36 Z" fill="url(#bookCover)" />
            <path d="M72,6 L38,12 L38,42 L72,36 Z" fill="url(#bookCover)" />
            <path d="M8,9 L36,14 L36,38 L8,33 Z" fill="#F8FAFC" />
            <path d="M68,9 L40,14 L40,38 L68,33 Z" fill="#F8FAFC" />
            <line x1="13" y1="17" x2="31" y2="20" stroke="#818CF8" strokeWidth="2" strokeLinecap="round" />
            <line x1="13" y1="23" x2="29" y2="26" stroke="#818CF8" strokeWidth="2" strokeLinecap="round" />
            <line x1="45" y1="20" x2="63" y2="17" stroke="#818CF8" strokeWidth="2" strokeLinecap="round" />
            <line x1="47" y1="26" x2="63" y2="23" stroke="#818CF8" strokeWidth="2" strokeLinecap="round" />
          </g>
        </svg>
      </div>
    </div>
  );
}

// ============================================================================
// HOME DASHBOARD (BEAUTIFUL BENTO HERO + EMPTY-STATE STUDIO + DYNAMIC WORKSPACE)
// ============================================================================
function HomeDashboard({ student, sources, tasks, timetableSlots, focusHistory, quizHistory, gameHighScore, onOpenAdd, onNavigate }) {
  const isSecondary = student.category.includes('Secondary');
  const goalMins = student.dailyGoalMins || 60;
  const goalPct = Math.min(100, Math.round((student.studiedTodayMins / goalMins) * 100));
  const uniqueSubjects = [...new Set(sources.map(s => s.subject))];

  // Student XP Level Calculation
  const xp = student.xp || 0;
  const level = Math.floor(xp / 150) + 1;
  const levelProgressPct = Math.round(((xp % 150) / 150) * 100);

  // Average Quiz Mastery Calculation
  const avgQuizScore = quizHistory.length > 0
    ? Math.round(quizHistory.reduce((acc, q) => acc + (q.scorePct || 0), 0) / quizHistory.length)
    : null;

  return (
    <div className="space-y-6 pb-6">
      {/* 1. AURORA MESH HERO BANNER WITH FLOATING ORBS & STUDYBOT AI */}
      <div className="relative rounded-[2rem] p-6 sm:p-8 lg:p-10 text-white shadow-2xl shadow-indigo-200/70 overflow-hidden bg-gradient-to-br from-indigo-950 via-indigo-800 to-violet-800 border border-indigo-400/20">
        {/* Decorative Aurora Orbs */}
        <div className="pointer-events-none absolute -top-24 -left-24 w-72 h-72 rounded-full bg-fuchsia-500/25 blur-3xl" />
        <div className="pointer-events-none absolute top-1/2 -right-20 w-80 h-80 rounded-full bg-cyan-400/20 blur-3xl" />
        <div className="pointer-events-none absolute -bottom-24 left-1/3 w-72 h-72 rounded-full bg-amber-400/15 blur-3xl" />

        <div className="relative z-10 flex flex-col xl:flex-row xl:items-center justify-between gap-8">
          <div className="flex-1 space-y-4">
            <div className="flex flex-wrap items-center gap-2.5">
              <span className="inline-flex items-center gap-1.5 px-3.5 py-1.5 rounded-full bg-white/15 backdrop-blur-md border border-white/20 text-xs font-extrabold tracking-wide">
                {isSecondary ? <School className="w-3.5 h-3.5 text-amber-300" /> : <GraduationCap className="w-3.5 h-3.5 text-cyan-300" />}
                {isSecondary ? 'Secondary School Edition (SPM / Ages 13–17)' : 'University Edition (Ages 18+)'}
              </span>
              <span className="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-full bg-amber-400/20 border border-amber-300/30 text-amber-200 text-xs font-extrabold">
                <Trophy className="w-3.5 h-3.5 text-amber-300" /> Level {level} Scholar
              </span>
            </div>

            <div>
              <h1 className="text-3xl sm:text-4xl font-black tracking-tight leading-tight">
                Welcome back, <span className="text-transparent bg-clip-text bg-gradient-to-r from-amber-200 via-white to-cyan-200">{student.name}</span>! 👋
              </h1>
              <p className="text-indigo-100/90 text-sm sm:text-base mt-2 max-w-2xl leading-relaxed">
                {sources.length === 0
                  ? "Your personal AI study studio starts completely clean—just like NotebookLM. Add your first subject or upload lecture slides to generate mind maps, schedules, and exam battles."
                  : `You're actively mastering ${sources.length} study topic${sources.length > 1 ? 's' : ''} across ${uniqueSubjects.length} subject${uniqueSubjects.length > 1 ? 's' : ''}. Keep building your streak!`}
              </p>
            </div>

            {/* Hero Quick Action Buttons */}
            <div className="flex flex-wrap items-center gap-3 pt-1">
              <button
                onClick={() => onOpenAdd('topic')}
                className="px-5 py-3 rounded-2xl bg-white text-indigo-950 hover:bg-indigo-50 font-extrabold text-xs sm:text-sm shadow-lg shadow-indigo-950/30 flex items-center gap-2 transition transform hover:-translate-y-0.5"
              >
                <Plus className="w-4 h-4 text-indigo-600" /> Add Subject / Topic
              </button>
              <button
                onClick={() => onOpenAdd('upload')}
                className="px-5 py-3 rounded-2xl bg-indigo-500/35 hover:bg-indigo-500/50 text-white border border-white/25 backdrop-blur-md font-extrabold text-xs sm:text-sm flex items-center gap-2 transition transform hover:-translate-y-0.5"
              >
                <Upload className="w-4 h-4 text-cyan-300" /> Upload Lecture Slides / PDF
              </button>
            </div>
          </div>

          {/* Right Side: Cute StudyBot AI Mascot */}
          <div className="flex justify-center xl:justify-end shrink-0">
            <CuteStudyRobot studentName={student.name} />
          </div>
        </div>
      </div>

      {/* 2. BENTO-STYLE 4-CARD KPI OVERVIEW ROW */}
      <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
        {/* KPI 1: XP & Scholar Level */}
        <div className="bg-white rounded-3xl p-5 border border-slate-200/80 shadow-sm hover:shadow-md transition">
          <div className="flex items-center justify-between mb-3">
            <div className="w-10 h-10 rounded-2xl bg-amber-50 text-amber-600 flex items-center justify-center">
              <Zap className="w-5 h-5" />
            </div>
            <span className="px-2.5 py-1 rounded-full bg-amber-50 text-amber-700 text-[11px] font-extrabold">
              Level {level}
            </span>
          </div>
          <div className="text-2xl font-black text-slate-900">{xp} XP</div>
          <div className="text-xs text-slate-500 font-semibold mt-0.5 mb-3">
            {150 - (xp % 150)} XP to Level {level + 1}
          </div>
          <div className="w-full h-2 bg-slate-100 rounded-full overflow-hidden">
            <div
              className="h-full bg-gradient-to-r from-amber-400 to-orange-500 rounded-full transition-all duration-500"
              style={{ width: `${levelProgressPct}%` }}
            />
          </div>
        </div>

        {/* KPI 2: Active Subjects & Sources */}
        <div className="bg-white rounded-3xl p-5 border border-slate-200/80 shadow-sm hover:shadow-md transition">
          <div className="flex items-center justify-between mb-3">
            <div className="w-10 h-10 rounded-2xl bg-indigo-50 text-indigo-600 flex items-center justify-center">
              <BookOpen className="w-5 h-5" />
            </div>
            <span className="px-2.5 py-1 rounded-full bg-indigo-50 text-indigo-700 text-[11px] font-extrabold">
              Notebook
            </span>
          </div>
          <div className="text-2xl font-black text-slate-900">
            {uniqueSubjects.length} <span className="text-sm font-bold text-slate-400">Subjects</span>
          </div>
          <div className="text-xs text-slate-500 font-semibold mt-0.5 mb-3">
            {sources.length} AI Study Pack{sources.length === 1 ? '' : 's'} generated
          </div>
          <button
            onClick={() => onOpenAdd('topic')}
            className="text-xs font-extrabold text-indigo-600 hover:text-indigo-700 flex items-center gap-1"
          >
            + Add new topic <ArrowRight className="w-3.5 h-3.5" />
          </button>
        </div>

        {/* KPI 3: Focus Minutes Today */}
        <div className="bg-white rounded-3xl p-5 border border-slate-200/80 shadow-sm hover:shadow-md transition">
          <div className="flex items-center justify-between mb-3">
            <div className="w-10 h-10 rounded-2xl bg-emerald-50 text-emerald-600 flex items-center justify-center">
              <Timer className="w-5 h-5" />
            </div>
            <span className="px-2.5 py-1 rounded-full bg-emerald-50 text-emerald-700 text-[11px] font-extrabold">
              {goalPct}% Goal
            </span>
          </div>
          <div className="text-2xl font-black text-slate-900">
            {student.studiedTodayMins}m <span className="text-sm font-bold text-slate-400">/ {goalMins}m</span>
          </div>
          <div className="text-xs text-slate-500 font-semibold mt-0.5 mb-3">
            {focusHistory.length} focus session{focusHistory.length === 1 ? '' : 's'} logged
          </div>
          <div className="w-full h-2 bg-slate-100 rounded-full overflow-hidden">
            <div
              className="h-full bg-gradient-to-r from-emerald-400 to-teal-500 rounded-full transition-all duration-500"
              style={{ width: `${goalPct}%` }}
            />
          </div>
        </div>

        {/* KPI 4: Diagnostic & Exam Hero Mastery */}
        <div className="bg-white rounded-3xl p-5 border border-slate-200/80 shadow-sm hover:shadow-md transition">
          <div className="flex items-center justify-between mb-3">
            <div className="w-10 h-10 rounded-2xl bg-violet-50 text-violet-600 flex items-center justify-center">
              <Award className="w-5 h-5" />
            </div>
            <span className="px-2.5 py-1 rounded-full bg-violet-50 text-violet-700 text-[11px] font-extrabold">
              Mastery
            </span>
          </div>
          <div className="text-2xl font-black text-slate-900">
            {avgQuizScore !== null ? `${avgQuizScore}%` : gameHighScore > 0 ? `${gameHighScore} pts` : 'Ready'}
          </div>
          <div className="text-xs text-slate-500 font-semibold mt-0.5 mb-3">
            {quizHistory.length > 0
              ? `Avg across ${quizHistory.length} diagnostic quiz${quizHistory.length > 1 ? 'zes' : ''}`
              : `Exam Hero Best: ${gameHighScore} pts`}
          </div>
          <button
            onClick={() => onNavigate('quiz')}
            className="text-xs font-extrabold text-violet-600 hover:text-violet-700 flex items-center gap-1"
          >
            Take 15-Q Diagnostic <ArrowRight className="w-3.5 h-3.5" />
          </button>
        </div>
      </div>

      {/* 3. STRICT EMPTY STATE ONBOARDING STUDIO (WHEN 0 SUBJECTS/SOURCES ADDED) */}
      {sources.length === 0 ? (
        <div className="bg-white rounded-[2rem] border border-slate-200/90 p-6 sm:p-10 shadow-sm space-y-8">
          <div className="text-center max-w-2xl mx-auto">
            <div className="inline-flex items-center gap-2 px-3.5 py-1 rounded-full bg-indigo-50 text-indigo-700 text-xs font-extrabold mb-3">
              <Sparkles className="w-3.5 h-3.5" /> Clean NotebookLM-Style Workspace
            </div>
            <h2 className="text-2xl sm:text-3xl font-black text-slate-900 tracking-tight">
              Build Your Personal Study Studio
            </h2>
            <p className="text-sm text-slate-500 mt-2 leading-relaxed">
              We kept your dashboard 100% clutter-free with zero pre-filled subjects. Add your first topic or upload lecture slides below to automatically unlock your AI learning tools.
            </p>
          </div>

          {/* Two Elevated Gradient-Border Onboarding Cards */}
          <div className="grid grid-cols-1 md:grid-cols-2 gap-5 max-w-4xl mx-auto">
            <button
              onClick={() => onOpenAdd('topic')}
              className="group relative rounded-3xl p-[2px] bg-gradient-to-br from-indigo-500 via-violet-500 to-purple-500 text-left shadow-lg shadow-indigo-100 hover:shadow-xl transition-all duration-300 hover:-translate-y-1"
            >
              <div className="bg-white group-hover:bg-indigo-50/40 rounded-[22px] p-6 sm:p-7 h-full flex flex-col justify-between transition">
                <div>
                  <div className="flex items-center justify-between mb-4">
                    <div className="w-12 h-12 rounded-2xl bg-gradient-to-br from-indigo-600 to-violet-600 text-white flex items-center justify-center shadow-md group-hover:scale-105 transition">
                      <Plus className="w-6 h-6" />
                    </div>
                    <span className="px-3 py-1 rounded-full bg-indigo-50 text-indigo-700 text-[11px] font-extrabold">
                      Step 1 • Fast Start
                    </span>
                  </div>
                  <h3 className="text-lg font-black text-slate-900 mb-1.5">
                    Add First Subject or Topic
                  </h3>
                  <p className="text-xs sm:text-sm text-slate-600 leading-relaxed">
                    {isSecondary
                      ? 'Type any SPM / Secondary subject like Additional Mathematics, Biology, or Sejarah along with a chapter topic.'
                      : 'Enter any university course like Database Systems, 3D Animation, or IT Entrepreneurship and your lecture topic.'}
                  </p>
                </div>
                <div className="mt-5 pt-4 border-t border-slate-100 flex items-center justify-between text-xs font-extrabold text-indigo-600">
                  <span>Create Topic Notebook</span>
                  <ArrowRight className="w-4 h-4 group-hover:translate-x-1 transition" />
                </div>
              </div>
            </button>

            <button
              onClick={() => onOpenAdd('upload')}
              className="group relative rounded-3xl p-[2px] bg-gradient-to-br from-violet-500 via-fuchsia-500 to-amber-500 text-left shadow-lg shadow-violet-100 hover:shadow-xl transition-all duration-300 hover:-translate-y-1"
            >
              <div className="bg-white group-hover:bg-violet-50/40 rounded-[22px] p-6 sm:p-7 h-full flex flex-col justify-between transition">
                <div>
                  <div className="flex items-center justify-between mb-4">
                    <div className="w-12 h-12 rounded-2xl bg-gradient-to-br from-violet-600 to-fuchsia-600 text-white flex items-center justify-center shadow-md group-hover:scale-105 transition">
                      <Upload className="w-6 h-6" />
                    </div>
                    <span className="px-3 py-1 rounded-full bg-violet-50 text-violet-700 text-[11px] font-extrabold">
                      PDF / Slides / Notes
                    </span>
                  </div>
                  <h3 className="text-lg font-black text-slate-900 mb-1.5">
                    Upload Lecture Slides / PDF Notes
                  </h3>
                  <p className="text-xs sm:text-sm text-slate-600 leading-relaxed">
                    Upload PDF lecture slides, TXT/Markdown study notes, or paste text—SmartStudy AI instantly converts them into structured study aids.
                  </p>
                </div>
                <div className="mt-5 pt-4 border-t border-slate-100 flex items-center justify-between text-xs font-extrabold text-violet-600">
                  <span>Upload & Auto-Generate</span>
                  <ArrowRight className="w-4 h-4 group-hover:translate-x-1 transition" />
                </div>
              </div>
            </button>
          </div>

          {/* 3-Step Visual Workflow Preview */}
          <div className="max-w-4xl mx-auto pt-4 border-t border-slate-100">
            <div className="text-center text-xs font-extrabold uppercase tracking-wider text-slate-400 mb-4">
              How SmartStudy AI Powers Your Revision
            </div>
            <div className="grid grid-cols-1 sm:grid-cols-3 gap-4">
              {[
                {
                  step: '01',
                  title: 'AI Visual Study Packs',
                  desc: 'Auto-generates Simplified Notes, Mind Maps, Infographics & ELI5 analogies.',
                  icon: Network,
                  color: 'text-indigo-600 bg-indigo-50'
                },
                {
                  step: '02',
                  title: 'Smart Timetable & Focus',
                  desc: 'Plan weekly slots with drag-and-drop games and earn XP via focus timers.',
                  icon: Calendar,
                  color: 'text-sky-600 bg-sky-50'
                },
                {
                  step: '03',
                  title: '15-Q Quiz & Exam Hero',
                  desc: 'Diagnose weak sub-topics (10 MCQ + 5 Short) and battle on the leaderboard.',
                  icon: Gamepad2,
                  color: 'text-violet-600 bg-violet-50'
                }
              ].map((item) => {
                const Icon = item.icon;
                return (
                  <div key={item.step} className="p-4 rounded-2xl bg-slate-50/80 border border-slate-200/70 flex items-start gap-3.5">
                    <div className={`w-10 h-10 rounded-xl flex items-center justify-center shrink-0 ${item.color}`}>
                      <Icon className="w-5 h-5" />
                    </div>
                    <div>
                      <div className="text-[10px] font-black text-slate-400">STEP {item.step}</div>
                      <div className="text-xs font-extrabold text-slate-900 mt-0.5">{item.title}</div>
                      <p className="text-[11px] text-slate-500 mt-1 leading-relaxed">{item.desc}</p>
                    </div>
                  </div>
                );
              })}
            </div>
          </div>
        </div>
      ) : (
        /* 4. POPULATED BENTO WORKSPACE (WHEN SUBJECTS/SOURCES ARE ADDED) */
        <div className="space-y-6">
          <div className="grid grid-cols-1 xl:grid-cols-3 gap-6">
            {/* Left 2 Cols: Your Active Study Notebooks */}
            <div className="xl:col-span-2 bg-white rounded-[2rem] p-6 border border-slate-200/80 shadow-sm">
              <div className="flex flex-wrap items-center justify-between gap-2 mb-5">
                <div>
                  <h2 className="text-lg font-black text-slate-900 flex items-center gap-2">
                    <BookOpen className="w-5 h-5 text-indigo-600" /> Your Study Notebooks
                  </h2>
                  <p className="text-xs text-slate-500">Jump straight into AI Notes, 15-Q Diagnostics, or Exam Hero battles</p>
                </div>
                <button
                  onClick={() => onOpenAdd('topic')}
                  className="px-4 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white font-bold text-xs flex items-center gap-1.5 shadow-sm transition"
                >
                  <Plus className="w-3.5 h-3.5" /> New Topic
                </button>
              </div>

              <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
                {sources.map((src) => (
                  <div
                    key={src.id}
                    className="p-5 rounded-2xl border border-slate-200 hover:border-indigo-400 bg-gradient-to-br from-white to-slate-50/80 hover:shadow-md transition flex flex-col justify-between group"
                  >
                    <div>
                      <div className="flex items-center justify-between gap-2 mb-2.5">
                        <span className="px-3 py-1 rounded-full bg-indigo-50 text-indigo-700 text-[11px] font-extrabold">
                          {src.subject}
                        </span>
                        {src.deadline && (
                          <span className="px-2.5 py-0.5 rounded-full bg-rose-50 text-rose-600 text-[11px] font-bold flex items-center gap-1">
                            <Clock className="w-3 h-3" /> {src.deadline}
                          </span>
                        )}
                      </div>
                      <h3
                        onClick={() => onNavigate('notes', src.id)}
                        className="font-black text-slate-900 text-base group-hover:text-indigo-600 cursor-pointer transition mb-1.5"
                      >
                        {src.topic}
                      </h3>
                      <p className="text-xs text-slate-500 line-clamp-2 leading-relaxed mb-4">
                        {src.pack?.summary?.overview}
                      </p>
                    </div>

                    {/* Quick Launch Action Pills */}
                    <div className="pt-3 border-t border-slate-100 flex flex-wrap items-center gap-2">
                      <button
                        onClick={() => onNavigate('notes', src.id)}
                        className="flex-1 py-2 px-3 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-[11px] font-extrabold text-center transition"
                      >
                        Open Notes
                      </button>
                      <button
                        onClick={() => onNavigate('quiz')}
                        className="py-2 px-2.5 rounded-xl bg-amber-50 hover:bg-amber-100 text-amber-800 text-[11px] font-extrabold transition"
                      >
                        15-Q Quiz
                      </button>
                      <button
                        onClick={() => onNavigate('game')}
                        className="py-2 px-2.5 rounded-xl bg-violet-50 hover:bg-violet-100 text-violet-800 text-[11px] font-extrabold transition"
                      >
                        Battle
                      </button>
                    </div>
                  </div>
                ))}
              </div>
            </div>

            {/* Right Col: Synced Schedule & Study Focus Card */}
            <div className="bg-white rounded-[2rem] p-6 border border-slate-200/80 shadow-sm flex flex-col justify-between">
              <div>
                <div className="flex items-center justify-between mb-4">
                  <h2 className="text-base font-black text-slate-900 flex items-center gap-2">
                    <Calendar className="w-5 h-5 text-sky-600" /> Study Plan & Deadlines
                  </h2>
                  <button
                    onClick={() => onNavigate('timetable')}
                    className="text-xs font-extrabold text-indigo-600 hover:underline"
                  >
                    Open Grid
                  </button>
                </div>

                {tasks.length === 0 && Object.keys(timetableSlots).length === 0 ? (
                  <div className="p-5 rounded-2xl bg-slate-50 border border-dashed border-slate-200 text-center space-y-2.5 my-2">
                    <Calendar className="w-8 h-8 text-sky-500 mx-auto" />
                    <div className="text-xs font-extrabold text-slate-800">No Study Slots Scheduled Yet</div>
                    <p className="text-[11px] text-slate-500 leading-relaxed">
                      Auto-generate a balanced weekly study timetable from your {sources.length} added subject{sources.length > 1 ? 's' : ''}!
                    </p>
                    <button
                      onClick={() => onNavigate('timetable')}
                      className="px-4 py-2 rounded-xl bg-sky-600 hover:bg-sky-700 text-white text-xs font-extrabold transition"
                    >
                      Build Timetable Now
                    </button>
                  </div>
                ) : (
                  <div className="space-y-2.5">
                    {tasks.slice(0, 3).map((t) => (
                      <div key={t.id} className="p-3 rounded-2xl bg-slate-50 border border-slate-200/70 flex items-center justify-between text-xs">
                        <div>
                          <div className="font-extrabold text-slate-900">{t.title}</div>
                          <div className="text-[11px] text-slate-500">{t.subject} • {t.type}</div>
                        </div>
                        <span className={`px-2 py-0.5 rounded-full text-[10px] font-extrabold ${
                          t.priority === 'High' ? 'bg-rose-50 text-rose-600' : 'bg-indigo-50 text-indigo-600'
                        }`}>
                          {t.priority}
                        </span>
                      </div>
                    ))}
                    <div className="p-3 rounded-2xl bg-sky-50/70 border border-sky-100 text-xs font-bold text-sky-900 flex items-center justify-between">
                      <span>Weekly Grid Blocks Active</span>
                      <span className="px-2.5 py-0.5 rounded-full bg-sky-600 text-white text-[11px] font-extrabold">
                        {Object.keys(timetableSlots).length} Slots
                      </span>
                    </div>
                  </div>
                )}
              </div>

              <div className="mt-5 pt-4 border-t border-slate-100">
                <button
                  onClick={() => onNavigate('challenge')}
                  className="w-full py-3 rounded-2xl bg-gradient-to-r from-emerald-600 to-teal-600 hover:from-emerald-700 hover:to-teal-700 text-white text-xs font-extrabold shadow-md flex items-center justify-center gap-2 transition"
                >
                  <Timer className="w-4 h-4" /> Start 25-Min Focus Sprint (+100 XP)
                </button>
              </div>
            </div>
          </div>

          {/* 5-Module Interactive Showcase Launcher */}
          <div>
            <div className="flex items-center justify-between mb-3 px-1">
              <h2 className="text-sm font-black uppercase tracking-wider text-slate-500">
                All 5 SmartStudy AI Learning Modules
              </h2>
            </div>
            <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-5 gap-4">
              {[
                {
                  id: 'notes',
                  num: '01',
                  title: 'Notes & Mind Maps',
                  desc: 'Summary, Mind Map, Infographic & ELI5',
                  badge: `${sources.length} Active`,
                  icon: BookOpen,
                  grad: 'from-indigo-600 to-blue-600'
                },
                {
                  id: 'timetable',
                  num: '02',
                  title: 'Build Timetable',
                  desc: 'AI Scheduler & Drag-and-Drop Game',
                  badge: `${Object.keys(timetableSlots).length} Slots`,
                  icon: Calendar,
                  grad: 'from-sky-500 to-cyan-600'
                },
                {
                  id: 'challenge',
                  num: '03',
                  title: 'Study Challenge',
                  desc: 'Countdown Timer, Goals & Badges',
                  badge: `${goalPct}% Goal`,
                  icon: Timer,
                  grad: 'from-emerald-500 to-teal-600'
                },
                {
                  id: 'quiz',
                  num: '04',
                  title: 'Know Your Subject',
                  desc: '15-Q Diagnostic (10 MCQ + 5 Short)',
                  badge: 'AI Diagnostic',
                  icon: HelpCircle,
                  grad: 'from-amber-500 to-orange-600'
                },
                {
                  id: 'game',
                  num: '05',
                  title: 'Exam Hero Battle',
                  desc: 'Upload Notes Battle & Leaderboard',
                  badge: `Best: ${gameHighScore}`,
                  icon: Gamepad2,
                  grad: 'from-violet-600 to-fuchsia-600'
                },
              ].map((mod) => {
                const Icon = mod.icon;
                return (
                  <button
                    key={mod.id}
                    onClick={() => onNavigate(mod.id)}
                    className="group bg-white p-5 rounded-3xl border border-slate-200/80 hover:border-indigo-400 shadow-sm hover:shadow-lg text-left transition-all duration-300 hover:-translate-y-1 flex flex-col justify-between"
                  >
                    <div>
                      <div className="flex items-center justify-between mb-4">
                        <div className={`w-11 h-11 rounded-2xl bg-gradient-to-br ${mod.grad} text-white flex items-center justify-center shadow-md group-hover:scale-105 transition`}>
                          <Icon className="w-5 h-5" />
                        </div>
                        <span className="px-2.5 py-0.5 rounded-full bg-slate-100 text-slate-600 text-[10px] font-extrabold">
                          {mod.badge}
                        </span>
                      </div>
                      <div className="text-[10px] font-black text-indigo-500">MODULE {mod.num}</div>
                      <div className="font-black text-slate-900 text-sm mt-0.5">{mod.title}</div>
                      <div className="text-xs text-slate-500 mt-1 leading-relaxed">{mod.desc}</div>
                    </div>
                    <div className="mt-4 pt-3 border-t border-slate-100 flex items-center justify-between text-[11px] font-extrabold text-indigo-600">
                      <span>Launch</span>
                      <ChevronRight className="w-4 h-4 group-hover:translate-x-1 transition" />
                    </div>
                  </button>
                );
              })}
            </div>
          </div>
        </div>
      )}
    </div>
  );
}

// ============================================================================
// MODULE 1: NOTES AND INTERACTIVE LEARNING MODULE
// ============================================================================
function NotesModule({ student, sources, selectedSourceId, setSelectedSourceId, onOpenAdd, awardXP }) {
  const [subTab, setSubTab] = useState('summary');
  const [quizAnswers, setQuizAnswers] = useState({});
  const [quizSubmitted, setQuizSubmitted] = useState(false);

  const [doubtInput, setDoubtInput] = useState('');
  const [doubtMessages, setDoubtMessages] = useState([]);
  const [askingDoubt, setAskingDoubt] = useState(false);

  const activeSource = useMemo(
    () => sources.find(s => s.id === selectedSourceId) || sources[0] || null,
    [sources, selectedSourceId]
  );

  useEffect(() => {
    setQuizAnswers({});
    setQuizSubmitted(false);
    setDoubtMessages([]);
  }, [activeSource?.id]);

  if (!activeSource) {
    return (
      <div className="bg-white rounded-3xl border-2 border-dashed border-indigo-200 p-10 text-center">
        <BookOpen className="w-12 h-12 text-indigo-500 mx-auto mb-3" />
        <h2 className="text-xl font-extrabold text-slate-900 mb-2">No Study Notes Yet</h2>
        <p className="text-sm text-slate-500 max-w-md mx-auto mb-6">
          Upload lecture slides/PDFs or add a topic you want to learn. AI will immediately generate simplified notes, a visual mind map, an infographic, easy analogies, and a quick quiz.
        </p>
        <div className="flex flex-wrap justify-center gap-3">
          <button
            onClick={() => onOpenAdd('topic')}
            className="px-5 py-2.5 rounded-xl bg-indigo-600 text-white text-sm font-bold flex items-center gap-2"
          >
            <Plus className="w-4 h-4" /> Enter Topic to Learn
          </button>
          <button
            onClick={() => onOpenAdd('upload')}
            className="px-5 py-2.5 rounded-xl bg-violet-50 text-violet-700 border border-violet-200 text-sm font-bold flex items-center gap-2"
          >
            <Upload className="w-4 h-4" /> Upload Lecture Slides / PDF
          </button>
        </div>
      </div>
    );
  }

  const pack = activeSource.pack;

  const handleAskDoubt = async (e) => {
    e.preventDefault();
    if (!doubtInput.trim() || askingDoubt) return;
    const question = doubtInput.trim();
    setDoubtInput('');
    setDoubtMessages(prev => [...prev, { role: 'user', text: question }]);
    setAskingDoubt(true);

    try {
      const reply = await callGeminiText(
        `Student (${student.category}) is studying Subject: "${activeSource.subject}", Topic: "${activeSource.topic}".
Student asks: "${question}"
Explain clearly in 3-4 friendly, easy-to-understand sentences using a helpful example.`,
        "You are a friendly, encouraging AI tutor."
      );
      setDoubtMessages(prev => [...prev, { role: 'ai', text: reply }]);
    } catch (err) {
      setDoubtMessages(prev => [
        ...prev,
        {
          role: 'ai',
          text: `Great question about ${activeSource.topic}! In ${activeSource.subject}, "${question}" comes down to understanding how the core rule applies step-by-step. Focus on identifying what is given first, then apply the main principle from your summary notes.`
        }
      ]);
    }
    setAskingDoubt(false);
  };

  const handleQuickQuizSubmit = () => {
    setQuizSubmitted(true);
    const qs = pack.quickQuiz || [];
    let correct = 0;
    qs.forEach((q, idx) => {
      if (quizAnswers[idx] === q.correctIndex) correct++;
    });
    awardXP(correct * 15 + 10, `Completed Quick Check (${correct}/${qs.length})`);
  };

  return (
    <div className="space-y-5">
      <div className="bg-white rounded-2xl p-4 border border-slate-200/80 shadow-sm flex flex-col sm:flex-row sm:items-center justify-between gap-3">
        <div className="flex items-center gap-2 overflow-x-auto pb-1 sm:pb-0">
          <span className="text-xs font-bold uppercase tracking-wider text-slate-400 shrink-0 mr-1">Sources:</span>
          {sources.map((src) => (
            <button
              key={src.id}
              onClick={() => setSelectedSourceId(src.id)}
              className={`px-3.5 py-2 rounded-xl text-xs font-bold whitespace-nowrap transition flex items-center gap-1.5 ${
                src.id === activeSource.id
                  ? 'bg-indigo-600 text-white shadow-sm'
                  : 'bg-slate-100 text-slate-700 hover:bg-slate-200'
              }`}
            >
              <FileText className="w-3.5 h-3.5" />
              <span>{src.subject}: {src.topic}</span>
            </button>
          ))}
        </div>
        <button
          onClick={() => onOpenAdd('upload')}
          className="px-3 py-2 rounded-xl bg-indigo-50 text-indigo-700 text-xs font-bold flex items-center gap-1.5 shrink-0 hover:bg-indigo-100"
        >
          <Plus className="w-3.5 h-3.5" /> Add Material
        </button>
      </div>

      <div className="bg-white rounded-3xl border border-slate-200/80 shadow-sm overflow-hidden">
        <div className="p-6 border-b border-slate-100 bg-gradient-to-r from-indigo-50/70 to-violet-50/50">
          <div className="flex flex-wrap items-center gap-2 mb-1">
            <span className="px-2.5 py-0.5 rounded-full bg-indigo-600 text-white text-xs font-bold">
              {activeSource.subject}
            </span>
            <span className="text-xs text-slate-500">• Tailored for {student.category}</span>
          </div>
          <h1 className="text-2xl font-extrabold text-slate-900">{activeSource.topic}</h1>

          <div className="flex flex-wrap gap-2 mt-5">
            {[
              { id: 'summary', label: 'Simplified Summary', icon: FileText },
              { id: 'mindmap', label: 'Visual Mind Map', icon: Network },
              { id: 'infographic', label: 'Infographic Overview', icon: BarChart3 },
              { id: 'easy', label: 'Easy Explanations (ELI5)', icon: Lightbulb },
              { id: 'quiz', label: 'Quick Comprehension Quiz', icon: CheckCircle2 },
            ].map((t) => {
              const Icon = t.icon;
              return (
                <button
                  key={t.id}
                  onClick={() => setSubTab(t.id)}
                  className={`px-4 py-2 rounded-xl text-xs font-bold flex items-center gap-2 transition ${
                    subTab === t.id
                      ? 'bg-indigo-600 text-white shadow-md shadow-indigo-200'
                      : 'bg-white text-slate-600 hover:bg-indigo-50 border border-slate-200'
                  }`}
                >
                  <Icon className="w-3.5 h-3.5" />
                  {t.label}
                </button>
              );
            })}
          </div>
        </div>

        <div className="p-6">
          {subTab === 'summary' && (
            <div className="space-y-6">
              <div className="p-4 rounded-2xl bg-indigo-50/70 border border-indigo-100">
                <h3 className="text-xs font-extrabold uppercase tracking-wider text-indigo-700 mb-1">Executive Overview</h3>
                <p className="text-sm text-slate-800 leading-relaxed">{pack.summary?.overview}</p>
              </div>

              <div>
                <h3 className="text-sm font-extrabold text-slate-900 mb-3 flex items-center gap-2">
                  <Sparkles className="w-4 h-4 text-indigo-600" /> Key Takeaways & Exam Notes
                </h3>
                <ul className="space-y-2.5">
                  {(pack.summary?.keyPoints || []).map((pt, i) => (
                    <li key={i} className="flex items-start gap-3 p-3.5 rounded-2xl bg-slate-50 border border-slate-100 text-sm text-slate-700">
                      <span className="w-6 h-6 rounded-full bg-indigo-600 text-white text-xs font-bold flex items-center justify-center shrink-0 mt-0.5">
                        {i + 1}
                      </span>
                      <span>{pt}</span>
                    </li>
                  ))}
                </ul>
              </div>

              <div>
                <h3 className="text-sm font-extrabold text-slate-900 mb-3">Core Definitions & Formulas</h3>
                <div className="grid grid-cols-1 md:grid-cols-3 gap-3">
                  {(pack.summary?.formulasOrTerms || []).map((item, i) => (
                    <div key={i} className="p-4 rounded-2xl border border-violet-100 bg-violet-50/40">
                      <div className="font-extrabold text-violet-900 text-sm mb-1">{item.term}</div>
                      <p className="text-xs text-slate-600 leading-relaxed">{item.definition}</p>
                    </div>
                  ))}
                </div>
              </div>
            </div>
          )}

          {subTab === 'mindmap' && (
            <div className="py-4">
              <div className="text-center mb-8">
                <div className="inline-block px-6 py-4 rounded-3xl bg-gradient-to-r from-indigo-600 to-violet-600 text-white font-extrabold text-lg shadow-lg shadow-indigo-200">
                  {pack.mindMap?.center || activeSource.topic}
                </div>
                <div className="w-0.5 h-6 bg-indigo-300 mx-auto"></div>
                <div className="h-0.5 bg-indigo-300 max-w-3xl mx-auto"></div>
              </div>

              <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-5">
                {(pack.mindMap?.branches || []).map((branch, idx) => {
                  const colors = [
                    'border-indigo-300 bg-indigo-50/60 text-indigo-900',
                    'border-violet-300 bg-violet-50/60 text-violet-900',
                    'border-sky-300 bg-sky-50/60 text-sky-900',
                    'border-emerald-300 bg-emerald-50/60 text-emerald-900'
                  ];
                  return (
                    <div key={idx} className={`rounded-2xl border-2 p-4 ${colors[idx % colors.length]} relative`}>
                      <div className="font-extrabold text-sm mb-3 pb-2 border-b border-current/15 flex items-center gap-2">
                        <Network className="w-4 h-4 shrink-0" />
                        {branch.title}
                      </div>
                      <ul className="space-y-2">
                        {(branch.children || []).map((child, cIdx) => (
                          <li key={cIdx} className="bg-white/90 px-3 py-2 rounded-xl text-xs font-semibold text-slate-700 shadow-xs flex items-center gap-2">
                            <span className="w-2 h-2 rounded-full bg-indigo-500 shrink-0" />
                            {child}
                          </li>
                        ))}
                      </ul>
                    </div>
                  );
                })}
              </div>
            </div>
          )}

          {subTab === 'infographic' && (
            <div className="bg-gradient-to-br from-slate-900 via-indigo-950 to-violet-950 text-white rounded-3xl p-6 sm:p-8 space-y-6">
              <div className="text-center border-b border-white/15 pb-5">
                <span className="px-3 py-1 rounded-full bg-amber-400/20 text-amber-300 text-xs font-extrabold uppercase tracking-wider">
                  Visual Study Infographic
                </span>
                <h2 className="text-2xl sm:text-3xl font-extrabold mt-2">
                  {pack.infographic?.headline || activeSource.topic}
                </h2>
              </div>

              <div className="grid grid-cols-1 sm:grid-cols-3 gap-4">
                {(pack.infographic?.stats || []).map((st, i) => (
                  <div key={i} className="bg-white/10 backdrop-blur-md rounded-2xl p-4 border border-white/15 text-center">
                    <div className="text-3xl font-extrabold text-amber-300">{st.value}</div>
                    <div className="text-sm font-bold text-white mt-1">{st.label}</div>
                    <div className="text-xs text-indigo-200 mt-0.5">{st.note}</div>
                  </div>
                ))}
              </div>

              <div className="space-y-3">
                <div className="text-xs font-extrabold uppercase tracking-wider text-indigo-300">Step-by-Step Mastery Flow</div>
                <div className="grid grid-cols-1 md:grid-cols-3 gap-4">
                  {(pack.infographic?.steps || []).map((s, i) => (
                    <div key={i} className="bg-indigo-900/60 rounded-2xl p-4 border border-indigo-400/30">
                      <div className="font-extrabold text-sm text-amber-300 mb-1">{s.step}</div>
                      <p className="text-xs text-indigo-100 leading-relaxed">{s.desc}</p>
                    </div>
                  ))}
                </div>
              </div>

              <div className="bg-gradient-to-r from-amber-500/20 to-orange-500/20 border border-amber-400/40 rounded-2xl p-4 flex items-center gap-3">
                <Trophy className="w-6 h-6 text-amber-300 shrink-0" />
                <div className="text-xs sm:text-sm font-semibold text-amber-100">
                  <span className="font-extrabold text-amber-300">Golden Takeaway: </span>
                  {pack.infographic?.takeaway}
                </div>
              </div>
            </div>
          )}

          {subTab === 'easy' && (
            <div className="space-y-6">
              <div className="p-5 rounded-2xl bg-amber-50/80 border border-amber-200">
                <div className="flex items-center gap-2 text-amber-800 font-extrabold text-base mb-2">
                  <Lightbulb className="w-5 h-5 text-amber-500" />
                  {pack.easyExplanation?.analogyTitle}
                </div>
                <p className="text-sm text-slate-700 leading-relaxed">
                  {pack.easyExplanation?.analogyText}
                </p>
              </div>

              <div>
                <h3 className="text-sm font-extrabold text-slate-900 mb-3">Difficult Concepts Made Simple</h3>
                <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
                  {(pack.easyExplanation?.hardConceptBreakdown || []).map((item, idx) => (
                    <div key={idx} className="p-4 rounded-2xl border border-slate-200 bg-slate-50/70">
                      <div className="text-xs font-bold uppercase text-rose-600 mb-1">Tricky Part:</div>
                      <div className="font-bold text-slate-900 text-sm mb-2">{item.concept}</div>
                      <div className="text-xs font-bold uppercase text-emerald-600 mb-1">Simple Truth:</div>
                      <p className="text-xs text-slate-700 leading-relaxed">{item.simpleTruth}</p>
                    </div>
                  ))}
                </div>
              </div>

              <div className="border border-indigo-200 rounded-2xl p-4 bg-indigo-50/40">
                <div className="flex items-center gap-2 text-sm font-extrabold text-indigo-900 mb-3">
                  <MessageSquare className="w-4 h-4 text-indigo-600" />
                  Ask AI a Doubt about "{activeSource.topic}"
                </div>
                {doubtMessages.length > 0 && (
                  <div className="space-y-2.5 mb-3 max-h-56 overflow-y-auto pr-1">
                    {doubtMessages.map((m, i) => (
                      <div
                        key={i}
                        className={`p-3 rounded-2xl text-xs leading-relaxed ${
                          m.role === 'user'
                            ? 'bg-indigo-600 text-white ml-8'
                            : 'bg-white border border-indigo-100 text-slate-700 mr-8'
                        }`}
                      >
                        {m.text}
                      </div>
                    ))}
                  </div>
                )}
                <form onSubmit={handleAskDoubt} className="flex gap-2">
                  <input
                    type="text"
                    placeholder="e.g., Explain this concept like I'm 12, or give an exam example..."
                    value={doubtInput}
                    onChange={(e) => setDoubtInput(e.target.value)}
                    className="flex-1 px-3.5 py-2.5 rounded-xl border border-slate-200 bg-white text-xs focus:outline-none focus:ring-2 focus:ring-indigo-500"
                  />
                  <button
                    type="submit"
                    disabled={askingDoubt}
                    className="px-4 py-2.5 rounded-xl bg-indigo-600 text-white text-xs font-bold flex items-center gap-1.5 hover:bg-indigo-700"
                  >
                    <Send className="w-3.5 h-3.5" />
                    {askingDoubt ? 'Thinking...' : 'Ask'}
                  </button>
                </form>
              </div>
            </div>
          )}

          {subTab === 'quiz' && (
            <div className="space-y-5">
              {(pack.quickQuiz || []).map((q, qIdx) => (
                <div key={qIdx} className="p-4 rounded-2xl border border-slate-200 bg-slate-50/50">
                  <div className="font-bold text-sm text-slate-900 mb-3">
                    {qIdx + 1}. {q.question}
                  </div>
                  <div className="grid grid-cols-1 sm:grid-cols-2 gap-2">
                    {(q.options || []).map((opt, oIdx) => {
                      const picked = quizAnswers[qIdx] === oIdx;
                      const isCorrect = q.correctIndex === oIdx;
                      let style = 'bg-white border-slate-200 hover:border-indigo-400 text-slate-700';
                      if (quizSubmitted) {
                        if (isCorrect) style = 'bg-emerald-50 border-emerald-500 text-emerald-900 font-bold';
                        else if (picked && !isCorrect) style = 'bg-rose-50 border-rose-500 text-rose-900';
                      } else if (picked) {
                        style = 'bg-indigo-50 border-indigo-600 text-indigo-900 font-bold';
                      }
                      return (
                        <button
                          key={oIdx}
                          type="button"
                          disabled={quizSubmitted}
                          onClick={() => setQuizAnswers(prev => ({ ...prev, [qIdx]: oIdx }))}
                          className={`p-3 rounded-xl border text-left text-xs transition ${style}`}
                        >
                          {opt}
                        </button>
                      );
                    })}
                  </div>
                  {quizSubmitted && (
                    <div className="mt-3 p-3 rounded-xl bg-indigo-50 text-indigo-900 text-xs">
                      <span className="font-extrabold">Explanation: </span>{q.explanation}
                    </div>
                  )}
                </div>
              ))}

              {!quizSubmitted ? (
                <button
                  onClick={handleQuickQuizSubmit}
                  className="px-6 py-3 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white font-bold text-sm shadow-md"
                >
                  Check My Answers
                </button>
              ) : (
                <button
                  onClick={() => { setQuizAnswers({}); setQuizSubmitted(false); }}
                  className="px-5 py-2.5 rounded-xl bg-slate-200 hover:bg-slate-300 text-slate-800 font-bold text-xs"
                >
                  Retake Quick Check
                </button>
              )}
            </div>
          )}
        </div>
      </div>
    </div>
  );
}

// ============================================================================
// MODULE 2: BUILD YOUR TIMETABLE (EMPTY GRID + AI GENERATOR + DRAG & DROP GAME)
// ============================================================================
function TimetableModule({ sources, tasks, setTasks, slots, setSlots, awardXP, notify }) {
  const days = ['Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat', 'Sun'];
  const blocks = [
    { id: 'Morning', label: 'Morning (9am–12pm)' },
    { id: 'Afternoon', label: 'Afternoon (2pm–5pm)' },
    { id: 'Evening', label: 'Evening (7pm–9pm)' },
    { id: 'Night', label: 'Night (9pm–11pm)' }
  ];

  const [taskTitle, setTaskTitle] = useState('');
  const [taskSubject, setTaskSubject] = useState('');
  const [taskType, setTaskType] = useState('Study Session');
  const [taskDue, setTaskDue] = useState('');
  const [taskPriority, setTaskPriority] = useState('High');

  const [gameMode, setGameMode] = useState(false);
  const [draggedCard, setDraggedCard] = useState(null);
  const [selectedMobileCard, setSelectedMobileCard] = useState(null);
  const [gameFeedback, setGameFeedback] = useState(null);

  const handleAddTask = (e) => {
    e.preventDefault();
    if (!taskTitle.trim()) return;
    const newItem = {
      id: 't-' + Date.now(),
      title: taskTitle.trim(),
      subject: taskSubject.trim() || sources[0]?.subject || 'General Study',
      type: taskType,
      dueDate: taskDue || 'Upcoming',
      priority: taskPriority
    };
    setTasks(prev => [...prev, newItem]);
    setTaskTitle('');
    setTaskSubject('');
    setTaskDue('');
    notify(`Added "${newItem.title}" to schedule queue.`);
  };

  const handleAIGenerateTimetable = () => {
    const pool = tasks.length > 0
      ? tasks
      : sources.map(s => ({
          id: s.id,
          title: `Revise ${s.topic}`,
          subject: s.subject,
          type: s.deadline ? 'Exam Prep' : 'Revision',
          priority: s.deadline ? 'High' : 'Medium'
        }));

    if (pool.length === 0) {
      notify("Add at least one subject, deadline, or task first so AI knows what to schedule!");
      return;
    }

    const nextSlots = {};
    const sorted = [...pool].sort((a, b) => (a.priority === 'High' ? -1 : 1));
    let idx = 0;
    days.forEach((day, dIdx) => {
      blocks.forEach((blk, bIdx) => {
        if (day === 'Sun' && blk.id === 'Night') {
          nextSlots[`${day}-${blk.id}`] = {
            title: 'Rest & Weekly Recharge',
            subject: 'Wellness Break',
            type: 'Break',
            priority: 'Low'
          };
        } else if ((dIdx + bIdx) % 3 === 0) {
          const item = sorted[idx % sorted.length];
          idx++;
          nextSlots[`${day}-${blk.id}`] = {
            title: item.title,
            subject: item.subject,
            type: item.type,
            priority: item.priority
          };
        } else if (blk.id === 'Evening' && dIdx % 2 === 1) {
          nextSlots[`${day}-${blk.id}`] = {
            title: 'Active Recall / Practice Quiz',
            subject: sorted[idx % sorted.length].subject,
            type: 'Revision',
            priority: 'Medium'
          };
        }
      });
    });

    setSlots(nextSlots);
    setGameFeedback(null);
    awardXP(35, "AI Generated Balanced Weekly Timetable");
  };

  const draggableCards = useMemo(() => {
    const userCards = tasks.map(t => ({
      id: t.id,
      title: t.title,
      subject: t.subject,
      type: t.type,
      priority: t.priority
    }));
    const sourceCards = sources
      .filter(s => !userCards.some(u => u.title.includes(s.topic)))
      .map(s => ({
        id: 'src-' + s.id,
        title: `Study: ${s.topic}`,
        subject: s.subject,
        type: 'Study Session',
        priority: s.deadline ? 'High' : 'Medium'
      }));
    return [
      ...userCards,
      ...sourceCards,
      { id: 'break-1', title: 'Healthy Rest & Exercise Break', subject: 'Wellness', type: 'Break', priority: 'Low' }
    ];
  }, [tasks, sources]);

  const placeCardInSlot = (day, blockId, card) => {
    if (!card) return;
    setSlots(prev => ({
      ...prev,
      [`${day}-${blockId}`]: card
    }));
    setGameFeedback(null);
  };

  const evaluateScheduleGame = () => {
    const entries = Object.entries(slots);
    if (entries.length === 0) {
      notify("Drag some subjects or tasks into the timetable grid first!");
      return;
    }

    let score = 50;
    const tips = [];
    let highInPrime = 0;
    let lateNightHeavy = 0;
    let hasBreak = false;

    entries.forEach(([key, val]) => {
      const [, block] = key.split('-');
      if (val.type === 'Break') hasBreak = true;
      if (val.priority === 'High' && (block === 'Morning' || block === 'Afternoon')) {
        highInPrime++;
      }
      if (val.priority === 'High' && block === 'Night') {
        lateNightHeavy++;
      }
    });

    if (highInPrime > 0) {
      score += Math.min(25, highInPrime * 10);
      tips.push(`Great job placing ${highInPrime} high-priority subject(s) during high-focus Morning/Afternoon hours!`);
    } else {
      tips.push("Tip: Schedule high-priority exams or hard subjects in Morning or Afternoon slots when your brain is freshest.");
    }

    if (hasBreak) {
      score += 15;
      tips.push("Smart move including a Wellness Break to prevent study burnout.");
    } else {
      tips.push("Tip: Add at least one Rest/Wellness Break block to keep your weekly schedule sustainable.");
    }

    if (entries.length >= 4) {
      score += 10;
      tips.push("Good weekly distribution across multiple study blocks.");
    } else {
      tips.push("Tip: Fill at least 4–6 time blocks across the week for consistent revision.");
    }

    if (lateNightHeavy > 0) {
      score -= lateNightHeavy * 8;
      tips.push("Watch out: Avoid cramming heavy high-priority topics late at night before sleep.");
    }

    score = Math.max(20, Math.min(100, score));
    setGameFeedback({ score, tips });
    awardXP(Math.round(score / 2), `Schedule Master Accuracy: ${score}%`);
  };

  return (
    <div className="space-y-6">
      <div className="bg-white rounded-3xl p-6 border border-slate-200/80 shadow-sm flex flex-col lg:flex-row lg:items-center justify-between gap-4">
        <div>
          <h1 className="text-2xl font-extrabold text-slate-900 flex items-center gap-2.5">
            <Calendar className="w-6 h-6 text-indigo-600" />
            Build Your Timetable
          </h1>
          <p className="text-xs sm:text-sm text-slate-500 mt-1">
            Add your subjects, assignment deadlines & exams, let AI auto-generate your week, or play the Drag-and-Drop Schedule Master game!
          </p>
        </div>

        <div className="flex flex-wrap items-center gap-2.5">
          <button
            onClick={handleAIGenerateTimetable}
            className="px-4 py-2.5 rounded-xl bg-gradient-to-r from-indigo-600 to-violet-600 hover:from-indigo-700 hover:to-violet-700 text-white text-xs font-bold shadow-md flex items-center gap-1.5"
          >
            <Sparkles className="w-4 h-4" /> AI Auto-Generate Schedule
          </button>
          <button
            onClick={() => { setGameMode(!gameMode); setGameFeedback(null); }}
            className={`px-4 py-2.5 rounded-xl text-xs font-bold flex items-center gap-1.5 border transition ${
              gameMode
                ? 'bg-amber-500 text-white border-amber-500 shadow-md'
                : 'bg-amber-50 text-amber-800 border-amber-200 hover:bg-amber-100'
            }`}
          >
            <Gamepad2 className="w-4 h-4" />
            {gameMode ? 'Exit Drag & Drop Game' : 'Play Drag & Drop Game'}
          </button>
          {Object.keys(slots).length > 0 && (
            <button
              onClick={() => { setSlots({}); setGameFeedback(null); }}
              className="px-3 py-2.5 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-600 text-xs font-bold"
            >
              Clear Grid
            </button>
          )}
        </div>
      </div>

      <form onSubmit={handleAddTask} className="bg-white rounded-2xl p-4 border border-slate-200/80 shadow-sm grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-6 gap-3">
        <input
          type="text"
          required
          placeholder="Task / Exam (e.g., SPM Bio Paper 2)"
          value={taskTitle}
          onChange={(e) => setTaskTitle(e.target.value)}
          className="lg:col-span-2 px-3.5 py-2 rounded-xl border border-slate-200 text-xs focus:outline-none focus:ring-2 focus:ring-indigo-500"
        />
        <input
          type="text"
          placeholder="Subject (e.g., Biology)"
          value={taskSubject}
          onChange={(e) => setTaskSubject(e.target.value)}
          className="px-3.5 py-2 rounded-xl border border-slate-200 text-xs focus:outline-none focus:ring-2 focus:ring-indigo-500"
        />
        <select
          value={taskType}
          onChange={(e) => setTaskType(e.target.value)}
          className="px-3 py-2 rounded-xl border border-slate-200 text-xs bg-white"
        >
          <option>Study Session</option>
          <option>Assignment Deadline</option>
          <option>Test / Quiz</option>
          <option>Final / SPM Exam</option>
        </select>
        <select
          value={taskPriority}
          onChange={(e) => setTaskPriority(e.target.value)}
          className="px-3 py-2 rounded-xl border border-slate-200 text-xs bg-white"
        >
          <option value="High">High Priority</option>
          <option value="Medium">Medium Priority</option>
          <option value="Low">Low Priority</option>
        </select>
        <button
          type="submit"
          className="px-4 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-xs font-bold flex items-center justify-center gap-1.5"
        >
          <Plus className="w-4 h-4" /> Add Task
        </button>
      </form>

      {(gameMode || tasks.length > 0 || sources.length > 0) && (
        <div className={`rounded-2xl p-4 border ${gameMode ? 'bg-amber-50/80 border-amber-300' : 'bg-white border-slate-200/80'}`}>
          <div className="flex flex-wrap items-center justify-between gap-2 mb-3">
            <div className="text-xs font-extrabold text-slate-800 flex items-center gap-2">
              <GripVertical className="w-4 h-4 text-indigo-600" />
              {gameMode
                ? 'Schedule Master Game: Drag cards (or tap a card then tap a grid cell) into ideal time slots!'
                : 'Your Study Tasks & Draggable Cards (Drag onto the weekly grid below):'}
            </div>
            {gameMode && (
              <button
                onClick={evaluateScheduleGame}
                className="px-4 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-extrabold shadow-sm flex items-center gap-1.5"
              >
                <CheckCircle2 className="w-4 h-4" /> Check My Schedule & Score
              </button>
            )}
          </div>

          <div className="flex flex-wrap gap-2">
            {draggableCards.map((card) => {
              const isSelected = selectedMobileCard?.id === card.id;
              return (
                <div
                  key={card.id}
                  draggable
                  onDragStart={() => setDraggedCard(card)}
                  onClick={() => setSelectedMobileCard(isSelected ? null : card)}
                  className={`px-3 py-2 rounded-xl border text-xs font-bold cursor-grab active:cursor-grabbing flex items-center gap-2 transition select-none ${
                    isSelected
                      ? 'ring-2 ring-indigo-600 bg-indigo-50 border-indigo-400'
                      : card.type === 'Break'
                      ? 'bg-emerald-50 border-emerald-200 text-emerald-800'
                      : card.priority === 'High'
                      ? 'bg-rose-50 border-rose-200 text-rose-800'
                      : 'bg-indigo-50/70 border-indigo-200 text-indigo-900'
                  }`}
                >
                  <GripVertical className="w-3.5 h-3.5 opacity-60" />
                  <span>{card.title}</span>
                  <span className="px-1.5 py-0.5 rounded bg-white/80 text-[10px]">{card.priority}</span>
                </div>
              );
            })}
          </div>

          {gameFeedback && (
            <div className="mt-4 p-4 rounded-2xl bg-white border border-emerald-200 shadow-sm">
              <div className="flex items-center justify-between mb-2">
                <span className="text-sm font-extrabold text-slate-900">Schedule Accuracy Score</span>
                <span className="px-3 py-1 rounded-full bg-emerald-600 text-white font-extrabold text-sm">
                  {gameFeedback.score}%
                </span>
              </div>
              <ul className="space-y-1 text-xs text-slate-700">
                {gameFeedback.tips.map((t, i) => (
                  <li key={i} className="flex items-start gap-2">
                    <Check className="w-4 h-4 text-emerald-600 shrink-0 mt-0.5" />
                    <span>{t}</span>
                  </li>
                ))}
              </ul>
            </div>
          )}
        </div>
      )}

      <div className="bg-white rounded-3xl border border-slate-200/80 shadow-sm overflow-x-auto">
        <table className="w-full min-w-[760px] border-collapse">
          <thead>
            <tr className="bg-slate-50 border-b border-slate-200">
              <th className="p-3.5 text-left text-xs font-extrabold text-slate-500 uppercase w-40">Time Block</th>
              {days.map(d => (
                <th key={d} className="p-3.5 text-center text-xs font-extrabold text-slate-700 uppercase">
                  {d}
                </th>
              ))}
            </tr>
          </thead>
          <tbody>
            {blocks.map((blk) => (
              <tr key={blk.id} className="border-b border-slate-100 last:border-none">
                <td className="p-3.5 text-xs font-bold text-slate-600 bg-slate-50/50 align-top">
                  {blk.label}
                </td>
                {days.map((day) => {
                  const key = `${day}-${blk.id}`;
                  const item = slots[key];
                  return (
                    <td
                      key={key}
                      onDragOver={(e) => e.preventDefault()}
                      onDrop={() => {
                        if (draggedCard) {
                          placeCardInSlot(day, blk.id, draggedCard);
                          setDraggedCard(null);
                        }
                      }}
                      onClick={() => {
                        if (selectedMobileCard) {
                          placeCardInSlot(day, blk.id, selectedMobileCard);
                          setSelectedMobileCard(null);
                        }
                      }}
                      className="p-2 border-l border-slate-100 align-top h-24 hover:bg-indigo-50/30 transition cursor-pointer"
                    >
                      {item ? (
                        <div
                          className={`p-2.5 rounded-xl border text-xs h-full flex flex-col justify-between group relative ${
                            item.type === 'Break'
                              ? 'bg-emerald-50 border-emerald-200 text-emerald-900'
                              : item.priority === 'High'
                              ? 'bg-indigo-50 border-indigo-200 text-indigo-950'
                              : 'bg-violet-50 border-violet-200 text-violet-950'
                          }`}
                        >
                          <div className="font-bold leading-snug pr-4">{item.title}</div>
                          <div className="text-[10px] opacity-75 font-semibold mt-1">{item.subject}</div>
                          <button
                            onClick={(e) => {
                              e.stopPropagation();
                              setSlots(prev => {
                                const copy = { ...prev };
                                delete copy[key];
                                return copy;
                              });
                            }}
                            className="absolute top-1.5 right-1.5 opacity-0 group-hover:opacity-100 text-slate-400 hover:text-rose-600"
                          >
                            <XCircle className="w-3.5 h-3.5" />
                          </button>
                        </div>
                      ) : (
                        <div className="h-full rounded-xl border border-dashed border-slate-200/80 flex items-center justify-center text-[10px] text-slate-400">
                          {selectedMobileCard ? 'Tap to place' : 'Empty'}
                        </div>
                      )}
                    </td>
                  );
                })}
              </tr>
            ))}
          </tbody>
        </table>
      </div>
    </div>
  );
}

// ============================================================================
// MODULE 3: STUDY TIME CHALLENGE (GAMIFIED FOCUS TIMER + BADGES)
// ============================================================================
function StudyChallengeModule({ student, setStudent, sources, focusHistory, setFocusHistory, awardXP, onOpenAdd }) {
  const [presetMins, setPresetMins] = useState(25);
  const [customMins, setCustomMins] = useState('');
  const [secondsLeft, setSecondsLeft] = useState(25 * 60);
  const [isRunning, setIsRunning] = useState(false);
  const [selectedSubject, setSelectedSubject] = useState(sources[0]?.subject || '');

  useEffect(() => {
    if (!selectedSubject && sources.length > 0) {
      setSelectedSubject(sources[0].subject);
    }
  }, [sources, selectedSubject]);

  useEffect(() => {
    if (!isRunning) return;
    const interval = setInterval(() => {
      setSecondsLeft((prev) => {
        if (prev <= 1) {
          clearInterval(interval);
          setIsRunning(false);
          completeFocusSession(presetMins);
          return 0;
        }
        return prev - 1;
      });
    }, 1000);
    return () => clearInterval(interval);
  }, [isRunning, presetMins]);

  const completeFocusSession = (minsCompleted) => {
    const earned = minsCompleted * 4;
    const subj = selectedSubject || sources[0]?.subject || 'Focused Revision';
    setFocusHistory(prev => [
      {
        id: Date.now().toString(),
        subject: subj,
        minutes: minsCompleted,
        xpEarned: earned,
        timestamp: new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' })
      },
      ...prev
    ]);
    setStudent(prev => prev ? {
      ...prev,
      studiedTodayMins: prev.studiedTodayMins + minsCompleted,
      xp: prev.xp + earned
    } : prev);
    awardXP(0, `Focus Session Complete! +${earned} XP (${minsCompleted} mins)`);
  };

  const selectDuration = (mins) => {
    setIsRunning(false);
    setPresetMins(mins);
    setSecondsLeft(mins * 60);
  };

  const formatTime = (secs) => {
    const m = Math.floor(secs / 60).toString().padStart(2, '0');
    const s = (secs % 60).toString().padStart(2, '0');
    return `${m}:${s}`;
  };

  const goalMins = student.dailyGoalMins || 60;
  const progressPct = Math.min(100, Math.round((student.studiedTodayMins / goalMins) * 100));

  const badges = [
    { id: 'b1', name: 'First Focus', desc: 'Complete your 1st study session', unlocked: focusHistory.length >= 1, icon: Zap },
    { id: 'b2', name: 'Deep Diver', desc: 'Complete a 45+ min session', unlocked: focusHistory.some(h => h.minutes >= 45), icon: Brain },
    { id: 'b3', name: 'Daily Target Hit', desc: 'Reach 100% of your daily goal', unlocked: progressPct >= 100, icon: Target },
    { id: 'b4', name: 'Discipline Master', desc: 'Log 3+ focus sessions', unlocked: focusHistory.length >= 3, icon: Trophy }
  ];

  return (
    <div className="space-y-6">
      <div className="grid grid-cols-1 lg:grid-cols-3 gap-6">
        <div className="lg:col-span-2 bg-white rounded-3xl p-6 sm:p-8 border border-slate-200/80 shadow-sm flex flex-col items-center text-center">
          <div className="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-indigo-50 text-indigo-700 text-xs font-extrabold mb-4">
            <Timer className="w-3.5 h-3.5" /> Study Time Challenge
          </div>

          <div className="w-full max-w-sm mb-6">
            {sources.length > 0 ? (
              <select
                value={selectedSubject}
                onChange={(e) => setSelectedSubject(e.target.value)}
                className="w-full px-4 py-2.5 rounded-xl border border-slate-200 bg-slate-50 text-xs font-bold text-slate-800 focus:outline-none focus:ring-2 focus:ring-indigo-500"
              >
                {[...new Set(sources.map(s => s.subject))].map((subj) => (
                  <option key={subj} value={subj}>Focusing on: {subj}</option>
                ))}
              </select>
            ) : (
              <button
                onClick={onOpenAdd}
                className="w-full py-2 px-3 rounded-xl border border-dashed border-indigo-300 text-xs font-bold text-indigo-600 hover:bg-indigo-50"
              >
                + Link a Subject to Your Focus Session
              </button>
            )}
          </div>

          <div className="w-56 h-56 sm:w-64 sm:h-64 rounded-full bg-gradient-to-br from-indigo-50 via-white to-violet-50 border-8 border-indigo-600 shadow-xl shadow-indigo-100 flex flex-col items-center justify-center mb-6">
            <div className="text-5xl sm:text-6xl font-black tracking-tight text-slate-900 font-mono">
              {formatTime(secondsLeft)}
            </div>
            <div className="text-xs font-bold text-indigo-600 mt-2">
              Reward: +{presetMins * 4} XP
            </div>
          </div>

          <div className="flex flex-wrap items-center justify-center gap-2 mb-6">
            {[
              { label: '15m Sprint', mins: 15 },
              { label: '25m Pomodoro', mins: 25 },
              { label: '45m Deep Focus', mins: 45 },
            ].map((p) => (
              <button
                key={p.mins}
                onClick={() => selectDuration(p.mins)}
                className={`px-3.5 py-2 rounded-xl text-xs font-bold transition ${
                  presetMins === p.mins
                    ? 'bg-indigo-600 text-white'
                    : 'bg-slate-100 text-slate-700 hover:bg-slate-200'
                }`}
              >
                {p.label}
              </button>
            ))}
            <div className="flex items-center gap-1">
              <input
                type="number"
                min="1"
                max="180"
                placeholder="Min"
                value={customMins}
                onChange={(e) => setCustomMins(e.target.value)}
                className="w-16 px-2.5 py-2 rounded-xl border border-slate-200 text-xs text-center"
              />
              <button
                type="button"
                onClick={() => {
                  const m = parseInt(customMins, 10);
                  if (m > 0) selectDuration(m);
                }}
                className="px-2.5 py-2 rounded-xl bg-slate-800 text-white text-xs font-bold"
              >
                Set
              </button>
            </div>
          </div>

          <div className="flex flex-wrap items-center justify-center gap-3">
            <button
              onClick={() => setIsRunning(!isRunning)}
              className="px-7 py-3.5 rounded-2xl bg-indigo-600 hover:bg-indigo-700 text-white font-extrabold text-sm shadow-lg shadow-indigo-200 flex items-center gap-2 transition"
            >
              {isRunning ? <Pause className="w-4 h-4" /> : <Play className="w-4 h-4" />}
              {isRunning ? 'Pause Timer' : 'Start Focus'}
            </button>
            <button
              onClick={() => {
                setIsRunning(false);
                setSecondsLeft(presetMins * 60);
              }}
              className="px-4 py-3.5 rounded-2xl bg-slate-100 hover:bg-slate-200 text-slate-700 font-bold text-sm flex items-center gap-1.5"
            >
              <RotateCcw className="w-4 h-4" /> Reset
            </button>
            <button
              onClick={() => {
                setIsRunning(false);
                setSecondsLeft(presetMins * 60);
                completeFocusSession(presetMins);
              }}
              className="px-4 py-3.5 rounded-2xl bg-emerald-50 hover:bg-emerald-100 text-emerald-700 border border-emerald-200 font-bold text-xs flex items-center gap-1.5"
            >
              <CheckCircle2 className="w-4 h-4" /> Complete Session Now
            </button>
          </div>
        </div>

        <div className="space-y-6">
          <div className="bg-white rounded-3xl p-6 border border-slate-200/80 shadow-sm">
            <h3 className="text-sm font-extrabold text-slate-900 mb-4 flex items-center gap-2">
              <Target className="w-4 h-4 text-emerald-600" /> Daily Study Target
            </h3>
            <div className="flex items-center justify-between text-xs font-bold mb-2">
              <span className="text-slate-600">{student.studiedTodayMins} / {goalMins} mins completed</span>
              <span className="text-emerald-600">{progressPct}%</span>
            </div>
            <div className="w-full h-3.5 bg-slate-100 rounded-full overflow-hidden mb-3">
              <div
                className="h-full bg-gradient-to-r from-emerald-500 to-teal-500 rounded-full transition-all duration-500"
                style={{ width: `${progressPct}%` }}
              />
            </div>
            <p className="text-xs text-slate-500">
              {progressPct >= 100
                ? "Amazing discipline! You hit your daily study target!"
                : `${goalMins - student.studiedTodayMins} mins left to unlock your Daily Target badge.`}
            </p>
          </div>

          <div className="bg-white rounded-3xl p-6 border border-slate-200/80 shadow-sm">
            <h3 className="text-sm font-extrabold text-slate-900 mb-4 flex items-center gap-2">
              <Award className="w-4 h-4 text-amber-500" /> Reward Badges
            </h3>
            <div className="grid grid-cols-2 gap-3">
              {badges.map((b) => {
                const Icon = b.icon;
                return (
                  <div
                    key={b.id}
                    className={`p-3 rounded-2xl border text-center transition ${
                      b.unlocked
                        ? 'bg-amber-50/80 border-amber-300 shadow-xs'
                        : 'bg-slate-50 border-slate-200 opacity-50 grayscale'
                    }`}
                  >
                    <div className={`w-9 h-9 rounded-xl mx-auto mb-2 flex items-center justify-center ${
                      b.unlocked ? 'bg-amber-500 text-white' : 'bg-slate-200 text-slate-500'
                    }`}>
                      <Icon className="w-5 h-5" />
                    </div>
                    <div className="text-xs font-extrabold text-slate-900">{b.name}</div>
                    <div className="text-[10px] text-slate-500 mt-0.5 leading-tight">{b.desc}</div>
                  </div>
                );
              })}
            </div>
          </div>
        </div>
      </div>

      <div className="bg-white rounded-3xl p-6 border border-slate-200/80 shadow-sm">
        <h3 className="text-sm font-extrabold text-slate-900 mb-3">Completed Focus Records</h3>
        {focusHistory.length === 0 ? (
          <p className="text-xs text-slate-500">No focus sessions recorded yet. Start your timer above to earn XP!</p>
        ) : (
          <div className="divide-y divide-slate-100">
            {focusHistory.map((item) => (
              <div key={item.id} className="py-2.5 flex items-center justify-between text-xs">
                <div>
                  <span className="font-bold text-slate-900">{item.subject}</span>
                  <span className="text-slate-400 ml-2">• {item.timestamp}</span>
                </div>
                <div className="flex items-center gap-3">
                  <span className="font-semibold text-slate-600">{item.minutes} mins</span>
                  <span className="px-2 py-0.5 rounded-full bg-emerald-50 text-emerald-700 font-bold">
                    +{item.xpEarned} XP
                  </span>
                </div>
              </div>
            ))}
          </div>
        )}
      </div>
    </div>
  );
}

// ============================================================================
// MODULE 4: KNOW YOUR SUBJECT — 15-QUESTION DIAGNOSTIC QUIZ (10 MCQ + 5 SHORT)
// ============================================================================
function DiagnosticQuizModule({ student, sources, setQuizHistory, awardXP, onGoToNotes }) {
  const [entryMode, setEntryMode] = useState('search');
  const [searchQuery, setSearchQuery] = useState('');
  const [customSubject, setCustomSubject] = useState('');
  const [customTopic, setCustomTopic] = useState('');
  const [uploadedNotes, setUploadedNotes] = useState('');
  const [uploadedName, setUploadedName] = useState('');
  const [uploadNotice, setUploadNotice] = useState('');

  const [isGenerating, setIsGenerating] = useState(false);
  const [quizMeta, setQuizMeta] = useState(null);
  const [questions, setQuestions] = useState([]);
  const [mcqAnswers, setMcqAnswers] = useState({});
  const [shortAnswers, setShortAnswers] = useState({});
  const [isGrading, setIsGrading] = useState(false);
  const [results, setResults] = useState(null);

  const isSecondary = student.category.includes('Secondary');

  const catalogSubjects = useMemo(() => {
    const userSubs = sources.map(s => ({ subject: s.subject, topic: s.topic, sourceId: s.id }));
    const defaults = isSecondary
      ? [
          { subject: 'Mathematics (SPM)', topic: 'Quadratic Functions & Equations' },
          { subject: 'Science (SPM)', topic: 'Cell Division & Genetics' },
          { subject: 'Sejarah (SPM)', topic: 'Kemerdekaan Tanah Melayu' },
          { subject: 'Biology', topic: 'Photosynthesis & Cellular Respiration' }
        ]
      : [
          { subject: 'Database Systems', topic: 'Relational Algebra & Normalization (1NF–3NF)' },
          { subject: 'Information Technology Entrepreneurship', topic: 'Lean Startup & Business Model Canvas' },
          { subject: '3D Animation', topic: 'Keyframing, Rigging & Rendering Pipelines' },
          { subject: 'Software Engineering', topic: 'Agile Scrum & Requirements Analysis' }
        ];
    return [...userSubs, ...defaults];
  }, [sources, isSecondary]);

  const filteredCatalog = catalogSubjects.filter(
    item =>
      item.subject.toLowerCase().includes(searchQuery.toLowerCase()) ||
      item.topic.toLowerCase().includes(searchQuery.toLowerCase())
  );

  const handleMaterialUpload = (e) => {
    const file = e.target.files?.[0];
    if (!file) return;
    setUploadedName(file.name);
    extractReadableFileText(file, ({ text, notice }) => {
      setUploadedNotes(text);
      setUploadNotice(notice);
    });
  };

  const startDiagnosticQuiz = async (subj, top, rawContent = '') => {
    if (!subj.trim()) return;
    const finalTopic = top.trim() || 'Core Syllabus & Concepts';
    const safeNotes = !isCorruptedBinarySnippet(rawContent) ? rawContent : '';

    setIsGenerating(true);
    setResults(null);
    setMcqAnswers({});
    setShortAnswers({});
    setQuizMeta({ subject: subj.trim(), topic: finalTopic });

    try {
      const schema = {
        type: "OBJECT",
        properties: {
          questions: {
            type: "ARRAY",
            items: {
              type: "OBJECT",
              properties: {
                id: { type: "INTEGER" },
                type: { type: "STRING" },
                subTopic: { type: "STRING" },
                question: { type: "STRING" },
                options: { type: "ARRAY", items: { type: "STRING" } },
                correctIndex: { type: "INTEGER" },
                modelAnswer: { type: "STRING" },
                keywords: { type: "ARRAY", items: { type: "STRING" } },
                explanation: { type: "STRING" }
              }
            }
          }
        }
      };

      const prompt = `Generate a 15-question diagnostic assessment for Subject: "${subj}", Topic: "${finalTopic}" tailored to a ${student.category}.
${safeNotes ? `Base questions directly on these study notes:\n"""${safeNotes.slice(0, 2800)}"""` : ''}
CRITICAL REQUIREMENTS:
- Exactly 15 questions total.
- Questions 1 to 10 MUST have type: "mcq" with 4 distinct options and correctIndex (0-3).
- Questions 11 to 15 MUST have type: "short" (subjective short-answer questions) with options: [], correctIndex: 0, a concise modelAnswer, and 4-5 lowercase keywords for grading.
- Tag each question with a specific subTopic (across 3-5 sub-topics) so we can diagnose weak areas, and include a clear explanation for every question.`;

      const data = await callGeminiJSON(
        prompt,
        "You are an expert academic examiner creating 15-question diagnostic tests (10 MCQs + 5 Short-Answer questions).",
        schema
      );

      if (data?.questions?.length >= 10) {
        const fallbackSet = buildFallback15Diagnostic(subj.trim(), finalTopic);
        const normalized = Array.from({ length: 15 }, (_, idx) => {
          const rawQ = data.questions[idx] || {};
          const fb = fallbackSet[idx];
          const isMcq = idx < 10;
          const cleanQuestion = (rawQ.question || rawQ.q || rawQ.text || rawQ.prompt || '').trim();
          const cleanSubTopic = (rawQ.subTopic || rawQ.subtopic || rawQ.topic || rawQ.category || '').trim();
          const rawOpts = Array.isArray(rawQ.options) ? rawQ.options : Array.isArray(rawQ.choices) ? rawQ.choices : [];
          const validOpts = rawOpts.filter(o => typeof o === 'string' && o.trim().length > 0 && !isCorruptedBinarySnippet(o));

          if (!cleanQuestion || isCorruptedBinarySnippet(cleanQuestion) || (isMcq && validOpts.length < 4)) {
            return fb;
          }

          return {
            id: idx + 1,
            type: isMcq ? 'mcq' : 'short',
            subTopic: cleanSubTopic || fb.subTopic,
            question: cleanQuestion,
            options: isMcq ? validOpts.slice(0, 4) : [],
            correctIndex: typeof rawQ.correctIndex === 'number' ? rawQ.correctIndex : 0,
            modelAnswer: (rawQ.modelAnswer || rawQ.answer || fb.modelAnswer || '').trim(),
            keywords: Array.isArray(rawQ.keywords) && rawQ.keywords.length > 0 ? rawQ.keywords : fb.keywords,
            explanation: (rawQ.explanation || rawQ.reason || fb.explanation || '').trim()
          };
        });
        setQuestions(normalized);
      } else {
        throw new Error("Incomplete question count");
      }
    } catch (err) {
      setQuestions(buildFallback15Diagnostic(subj.trim(), finalTopic));
    }

    setIsGenerating(false);
  };

  const handleSubmitDiagnostic = async () => {
    setIsGrading(true);
    let totalPoints = 0;
    const subTopicStats = {};

    const gradedItems = questions.map((q, idx) => {
      const st = q.subTopic || quizMeta.topic;
      if (!subTopicStats[st]) subTopicStats[st] = { earned: 0, total: 0 };
      subTopicStats[st].total += 1;

      if (q.type === 'mcq') {
        const picked = mcqAnswers[idx];
        const isCorrect = picked === q.correctIndex;
        if (isCorrect) {
          totalPoints += 1;
          subTopicStats[st].earned += 1;
        }
        return {
          ...q,
          userAnswer: picked !== undefined ? q.options[picked] : 'No answer selected',
          isCorrect,
          scoreLabel: isCorrect ? '1/1' : '0/1',
          aiFeedback: isCorrect ? 'Correct!' : q.explanation
        };
      } else {
        const ans = (shortAnswers[idx] || '').trim();
        const lower = ans.toLowerCase();
        const kws = (q.keywords || []).map(k => k.toLowerCase());
        const matches = kws.filter(k => k.length > 2 && lower.includes(k));
        const isCorrect = ans.length >= 12 && (matches.length >= 1 || ans.split(' ').length >= 4);
        if (isCorrect) {
          totalPoints += 1;
          subTopicStats[st].earned += 1;
        }
        return {
          ...q,
          userAnswer: ans || '(Left blank)',
          isCorrect,
          scoreLabel: isCorrect ? '1/1' : '0/1',
          aiFeedback: isCorrect
            ? `Good explanation! Key concepts identified. Model Answer: ${q.modelAnswer}`
            : `Needs more detail. Model Answer: ${q.modelAnswer} — ${q.explanation}`
        };
      }
    });

    const pct = Math.round((totalPoints / questions.length) * 100);
    const weakTopics = Object.entries(subTopicStats)
      .map(([name, stat]) => ({
        name,
        mastery: Math.round((stat.earned / stat.total) * 100)
      }))
      .sort((a, b) => a.mastery - b.mastery);

    setResults({
      totalScore: totalPoints,
      totalQuestions: questions.length,
      pct,
      gradedItems,
      weakTopics
    });

    setQuizHistory(prev => [
      {
        id: Date.now().toString(),
        subject: quizMeta.subject,
        topic: quizMeta.topic,
        scorePct: pct,
        weakTopics: weakTopics.filter(w => w.mastery < 70).map(w => w.name),
        date: new Date().toLocaleDateString()
      },
      ...prev
    ]);

    setIsGrading(false);
    awardXP(totalPoints * 10 + 25, `Completed 15-Q Diagnostic (${totalPoints}/${questions.length})`);
  };

  return (
    <div className="space-y-6">
      <div className="bg-white rounded-3xl p-6 border border-slate-200/80 shadow-sm">
        <h1 className="text-2xl font-extrabold text-slate-900 flex items-center gap-2.5">
          <HelpCircle className="w-6 h-6 text-amber-500" />
          Know Your Subject — 15-Question Diagnostic Quiz
        </h1>
        <p className="text-xs sm:text-sm text-slate-500 mt-1">
          Test your mastery with 10 Multiple-Choice + 5 Subjective Short-Answer questions, automatic AI grading, and weak-topic diagnostics.
        </p>

        {questions.length === 0 && !isGenerating && (
          <div className="mt-6">
            <div className="grid grid-cols-1 sm:grid-cols-3 gap-2 p-1.5 bg-slate-100 rounded-2xl mb-6">
              <button
                onClick={() => setEntryMode('search')}
                className={`py-2.5 px-4 rounded-xl text-xs font-extrabold flex items-center justify-center gap-2 transition ${
                  entryMode === 'search' ? 'bg-white text-indigo-600 shadow-sm' : 'text-slate-600'
                }`}
              >
                <Search className="w-4 h-4" /> 1. Search Subject
              </button>
              <button
                onClick={() => setEntryMode('custom')}
                className={`py-2.5 px-4 rounded-xl text-xs font-extrabold flex items-center justify-center gap-2 transition ${
                  entryMode === 'custom' ? 'bg-white text-indigo-600 shadow-sm' : 'text-slate-600'
                }`}
              >
                <Edit3 className="w-4 h-4" /> 2. Add Custom Subject
              </button>
              <button
                onClick={() => setEntryMode('upload')}
                className={`py-2.5 px-4 rounded-xl text-xs font-extrabold flex items-center justify-center gap-2 transition ${
                  entryMode === 'upload' ? 'bg-white text-indigo-600 shadow-sm' : 'text-slate-600'
                }`}
              >
                <Upload className="w-4 h-4" /> 3. Upload Learning Materials
              </button>
            </div>

            {entryMode === 'search' && (
              <div className="space-y-4">
                <div className="relative">
                  <Search className="w-4 h-4 text-slate-400 absolute left-3.5 top-3" />
                  <input
                    type="text"
                    placeholder="Search your added subjects or standard syllabus (e.g., Mathematics, Science, Database)..."
                    value={searchQuery}
                    onChange={(e) => setSearchQuery(e.target.value)}
                    className="w-full pl-10 pr-4 py-2.5 rounded-xl border border-slate-200 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500"
                  />
                </div>
                <div className="grid grid-cols-1 sm:grid-cols-2 gap-3">
                  {filteredCatalog.map((item, idx) => (
                    <div
                      key={idx}
                      className="p-4 rounded-2xl border border-slate-200 hover:border-indigo-400 bg-slate-50/50 flex items-center justify-between gap-3"
                    >
                      <div>
                        <div className="text-xs font-extrabold text-indigo-600">{item.subject}</div>
                        <div className="text-sm font-bold text-slate-900">{item.topic}</div>
                      </div>
                      <button
                        onClick={() => startDiagnosticQuiz(item.subject, item.topic)}
                        className="px-3.5 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-xs font-bold shrink-0"
                      >
                        Start 15-Q Quiz
                      </button>
                    </div>
                  ))}
                </div>
              </div>
            )}

            {entryMode === 'custom' && (
              <form
                onSubmit={(e) => {
                  e.preventDefault();
                  startDiagnosticQuiz(customSubject, customTopic);
                }}
                className="max-w-xl space-y-4"
              >
                <div>
                  <label className="block text-xs font-bold text-slate-600 mb-1">Custom Subject Name *</label>
                  <input
                    type="text"
                    required
                    placeholder="e.g., 3D Animation or Information Technology Entrepreneurship"
                    value={customSubject}
                    onChange={(e) => setCustomSubject(e.target.value)}
                    className="w-full px-4 py-2.5 rounded-xl border border-slate-200 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500"
                  />
                </div>
                <div>
                  <label className="block text-xs font-bold text-slate-600 mb-1">Specific Topic / Chapter *</label>
                  <input
                    type="text"
                    required
                    placeholder="e.g., Value Proposition Canvas, Character Rigging"
                    value={customTopic}
                    onChange={(e) => setCustomTopic(e.target.value)}
                    className="w-full px-4 py-2.5 rounded-xl border border-slate-200 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500"
                  />
                </div>
                <button
                  type="submit"
                  className="px-6 py-3 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-sm font-bold flex items-center gap-2"
                >
                  <Sparkles className="w-4 h-4" /> Generate 15-Question Diagnostic
                </button>
              </form>
            )}

            {entryMode === 'upload' && (
              <form
                onSubmit={(e) => {
                  e.preventDefault();
                  const cleanTitle = uploadedName ? uploadedName.replace(/\.[^/.]+$/, '') : 'Lecture Notes Assessment';
                  startDiagnosticQuiz(
                    customSubject || cleanTitle,
                    cleanTitle,
                    uploadedNotes
                  );
                }}
                className="max-w-xl space-y-4"
              >
                <label className="flex flex-col items-center justify-center border-2 border-dashed border-indigo-200 bg-indigo-50/40 hover:bg-indigo-50 rounded-2xl p-5 cursor-pointer">
                  <FileUp className="w-7 h-7 text-indigo-600 mb-1" />
                  <span className="text-xs font-bold text-indigo-700">
                    {uploadedName ? `Loaded: ${uploadedName}` : 'Upload PDF Notes or Lecture Slides (.pdf, .txt, .md)'}
                  </span>
                  <input type="file" accept=".pdf,.txt,.md" onChange={handleMaterialUpload} className="hidden" />
                </label>

                {uploadNotice && (
                  <div className="p-3 rounded-xl bg-amber-50 border border-amber-200 text-[11px] text-amber-900 font-medium">
                    {uploadNotice}
                  </div>
                )}

                <textarea
                  rows={4}
                  placeholder="Optional: Paste your lecture slides / revision notes text here to auto-generate 10 MCQs + 5 Short-Answer questions..."
                  value={uploadedNotes}
                  onChange={(e) => setUploadedNotes(e.target.value)}
                  className="w-full px-4 py-2.5 rounded-xl border border-slate-200 text-xs focus:outline-none focus:ring-2 focus:ring-indigo-500"
                />
                <button
                  type="submit"
                  disabled={!uploadedName && !uploadedNotes.trim()}
                  className="px-6 py-3 rounded-xl bg-indigo-600 hover:bg-indigo-700 disabled:opacity-50 text-white text-sm font-bold flex items-center gap-2"
                >
                  <Sparkles className="w-4 h-4" /> Auto-Generate 15 Questions from Material
                </button>
              </form>
            )}
          </div>
        )}
      </div>

      {isGenerating && (
        <div className="bg-white rounded-3xl p-12 text-center border border-indigo-100 shadow-sm">
          <RefreshCw className="w-10 h-10 text-indigo-600 animate-spin mx-auto mb-3" />
          <h3 className="text-lg font-extrabold text-slate-900">Generating Your 15-Question Diagnostic...</h3>
          <p className="text-xs text-slate-500 mt-1">Crafting 10 Multiple-Choice + 5 Subjective Short-Answer questions tagged by sub-topic</p>
        </div>
      )}

      {questions.length > 0 && !results && !isGenerating && (
        <div className="bg-white rounded-3xl p-6 border border-slate-200/80 shadow-sm space-y-6">
          <div className="flex flex-wrap items-center justify-between gap-3 pb-4 border-b border-slate-100">
            <div>
              <span className="px-2.5 py-0.5 rounded-full bg-indigo-100 text-indigo-700 text-xs font-bold">
                {quizMeta?.subject}
              </span>
              <h2 className="text-lg font-extrabold text-slate-900 mt-1">{quizMeta?.topic} (15 Questions)</h2>
            </div>
            <button
              onClick={() => setQuestions([])}
              className="text-xs font-bold text-slate-500 hover:text-rose-600"
            >
              Cancel Quiz
            </button>
          </div>

          <div className="space-y-4">
            <h3 className="text-sm font-extrabold uppercase tracking-wider text-indigo-700">
              Section A: Multiple-Choice Questions (1–10)
            </h3>
            {questions.slice(0, 10).map((q, idx) => (
              <div key={q.id} className="p-4 rounded-2xl border border-slate-200 bg-slate-50/40">
                <div className="flex items-center justify-between text-[11px] text-slate-400 font-bold mb-1">
                  <span>Question {idx + 1} of 15</span>
                  <span>Sub-topic: {q.subTopic}</span>
                </div>
                <div className="font-bold text-sm text-slate-900 mb-3">{q.question}</div>
                <div className="grid grid-cols-1 sm:grid-cols-2 gap-2">
                  {(q.options || []).map((opt, oIdx) => (
                    <button
                      key={oIdx}
                      type="button"
                      onClick={() => setMcqAnswers(prev => ({ ...prev, [idx]: oIdx }))}
                      className={`p-3 rounded-xl border text-left text-xs transition ${
                        mcqAnswers[idx] === oIdx
                          ? 'bg-indigo-600 text-white border-indigo-600 font-bold'
                          : 'bg-white border-slate-200 hover:border-indigo-400 text-slate-700'
                      }`}
                    >
                      {opt}
                    </button>
                  ))}
                </div>
              </div>
            ))}
          </div>

          <div className="space-y-4 pt-4 border-t border-slate-200">
            <h3 className="text-sm font-extrabold uppercase tracking-wider text-violet-700">
              Section B: Subjective / Short-Answer Questions (11–15)
            </h3>
            {questions.slice(10, 15).map((q, sIdx) => {
              const realIdx = sIdx + 10;
              return (
                <div key={q.id} className="p-4 rounded-2xl border border-violet-100 bg-violet-50/30">
                  <div className="flex items-center justify-between text-[11px] text-violet-500 font-bold mb-1">
                    <span>Question {realIdx + 1} of 15 (Short Answer)</span>
                    <span>Sub-topic: {q.subTopic}</span>
                  </div>
                  <div className="font-bold text-sm text-slate-900 mb-2.5">{q.question}</div>
                  <textarea
                    rows={2}
                    placeholder="Type your clear, concise answer here..."
                    value={shortAnswers[realIdx] || ''}
                    onChange={(e) => setShortAnswers(prev => ({ ...prev, [realIdx]: e.target.value }))}
                    className="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 bg-white text-xs focus:outline-none focus:ring-2 focus:ring-violet-500"
                  />
                </div>
              );
            })}
          </div>

          <button
            onClick={handleSubmitDiagnostic}
            disabled={isGrading}
            className="w-full py-3.5 rounded-2xl bg-gradient-to-r from-indigo-600 to-violet-600 hover:from-indigo-700 hover:to-violet-700 text-white font-extrabold text-sm shadow-lg"
          >
            {isGrading ? 'AI is Checking Answers & Diagnosing Weak Topics...' : 'Submit All 15 Answers for AI Diagnostic'}
          </button>
        </div>
      )}

      {results && (
        <div className="space-y-6">
          <div className="bg-white rounded-3xl p-6 sm:p-8 border border-slate-200/80 shadow-sm">
            <div className="flex flex-col sm:flex-row sm:items-center justify-between gap-4 pb-6 border-b border-slate-100">
              <div>
                <span className="px-3 py-1 rounded-full bg-emerald-100 text-emerald-800 text-xs font-extrabold">
                  Diagnostic Complete
                </span>
                <h2 className="text-2xl font-extrabold text-slate-900 mt-2">
                  Score: {results.totalScore} / {results.totalQuestions} ({results.pct}%)
                </h2>
                <p className="text-xs text-slate-500 mt-0.5">
                  Subject: {quizMeta?.subject} • Topic: {quizMeta?.topic}
                </p>
              </div>
              <div className="flex gap-2.5">
                <button
                  onClick={() => onGoToNotes()}
                  className="px-4 py-2.5 rounded-xl bg-indigo-50 text-indigo-700 text-xs font-bold hover:bg-indigo-100"
                >
                  Review Weak Topics in Notes
                </button>
                <button
                  onClick={() => { setQuestions([]); setResults(null); }}
                  className="px-4 py-2.5 rounded-xl bg-indigo-600 text-white text-xs font-bold hover:bg-indigo-700"
                >
                  New Diagnostic Quiz
                </button>
              </div>
            </div>

            <div className="py-6 border-b border-slate-100">
              <h3 className="text-sm font-extrabold text-slate-900 mb-3 flex items-center gap-2">
                <BarChart3 className="w-4 h-4 text-indigo-600" /> Sub-Topic Mastery & Weak-Topic Diagnosis
              </h3>
              <div className="grid grid-cols-1 md:grid-cols-2 gap-3">
                {results.weakTopics.map((wt, i) => {
                  const isWeak = wt.mastery < 70;
                  return (
                    <div key={i} className="p-3.5 rounded-2xl border border-slate-200 bg-slate-50/60">
                      <div className="flex items-center justify-between text-xs font-bold mb-1.5">
                        <span className="text-slate-800">{wt.name}</span>
                        <span className={isWeak ? 'text-rose-600' : 'text-emerald-600'}>
                          {wt.mastery}% {isWeak ? '(Needs Revision)' : '(Strong)'}
                        </span>
                      </div>
                      <div className="w-full h-2 bg-slate-200 rounded-full overflow-hidden">
                        <div
                          className={`h-full rounded-full ${isWeak ? 'bg-rose-500' : 'bg-emerald-500'}`}
                          style={{ width: `${wt.mastery}%` }}
                        />
                      </div>
                    </div>
                  );
                })}
              </div>
            </div>

            <div className="pt-6 space-y-3">
              <h3 className="text-sm font-extrabold text-slate-900">Detailed Answer Review & Explanations</h3>
              {results.gradedItems.map((item, idx) => (
                <div
                  key={idx}
                  className={`p-4 rounded-2xl border text-xs ${
                    item.isCorrect ? 'bg-emerald-50/40 border-emerald-200' : 'bg-rose-50/40 border-rose-200'
                  }`}
                >
                  <div className="flex items-center justify-between font-extrabold mb-1">
                    <span className="text-slate-900">Q{idx + 1}. {item.question}</span>
                    <span className={item.isCorrect ? 'text-emerald-700' : 'text-rose-700'}>
                      {item.isCorrect ? '✓ Correct' : '✗ Incorrect'}
                    </span>
                  </div>
                  <div className="text-slate-600 mb-1">
                    <span className="font-bold">Your Answer:</span> {item.userAnswer}
                  </div>
                  <div className="text-slate-800 bg-white/80 p-2.5 rounded-xl border border-slate-200/60 mt-1.5">
                    {item.aiFeedback}
                  </div>
                </div>
              ))}
            </div>
          </div>
        </div>
      )}
    </div>
  );
}

// ============================================================================
// MODULE 5: EXAM HERO — CUSTOM TOPIC EXAM BATTLE + UPLOAD NOTES + LEADERBOARD
// ============================================================================
function ExamHeroModule({ student, sources, onSaveUploadedSource, gameHighScore, setGameHighScore, awardXP }) {
  const [battleMode, setBattleMode] = useState(sources.length > 0 ? 'saved' : 'upload');
  const [selectedSrcId, setSelectedSrcId] = useState(sources[0]?.id || '');
  const [customSubject, setCustomSubject] = useState('');
  const [customTopic, setCustomTopic] = useState('');

  // Upload Notes State
  const [uploadSubject, setUploadSubject] = useState('');
  const [uploadedFileName, setUploadedFileName] = useState('');
  const [uploadedNotesText, setUploadedNotesText] = useState('');
  const [uploadNotice, setUploadNotice] = useState('');
  const [saveToWorkspace, setSaveToWorkspace] = useState(true);

  // Battle State
  const [phase, setPhase] = useState('lobby'); // lobby | loading | playing | gameover
  const [battleQuestions, setBattleQuestions] = useState([]);
  const [qIndex, setQIndex] = useState(0);
  const [timeLeft, setTimeLeft] = useState(15);
  const [score, setScore] = useState(0);
  const [combo, setCombo] = useState(0);
  const [hp, setHp] = useState(3);
  const [shieldUsed, setShieldUsed] = useState(false);
  const [lastFeedback, setLastFeedback] = useState(null);
  const [battleTitle, setBattleTitle] = useState('');

  const isSecondary = student.category.includes('Secondary');

  useEffect(() => {
    if (sources.length > 0 && !selectedSrcId) {
      setSelectedSrcId(sources[0].id);
    }
  }, [sources, selectedSrcId]);

  useEffect(() => {
    if (phase !== 'playing' || lastFeedback) return;
    const timer = setInterval(() => {
      setTimeLeft(prev => {
        if (prev <= 1) {
          clearInterval(timer);
          handleAnswer(-1);
          return 0;
        }
        return prev - 1;
      });
    }, 1000);
    return () => clearInterval(timer);
  }, [phase, qIndex, lastFeedback]);

  const processUploadedFile = (file) => {
    if (!file) return;
    setUploadedFileName(file.name);
    if (!uploadSubject.trim()) {
      const cleanBase = file.name.replace(/\.[^/.]+$/, '').replace(/[_-]+/g, ' ');
      setUploadSubject(cleanBase);
    }
    extractReadableFileText(file, ({ text, notice }) => {
      setUploadedNotesText(text);
      setUploadNotice(notice);
    });
  };

  const canLaunchBattle = () => {
    if (battleMode === 'saved') return Boolean(selectedSrcId && sources.some(s => s.id === selectedSrcId));
    if (battleMode === 'custom') return Boolean(customSubject.trim() && customTopic.trim());
    if (battleMode === 'upload') return Boolean(uploadedFileName || uploadedNotesText.trim());
    return false;
  };

  const startBattle = async () => {
    let subj = '';
    let top = '';
    let rawNotes = '';

    if (battleMode === 'saved') {
      const found = sources.find(s => s.id === selectedSrcId);
      if (found) {
        subj = found.subject;
        top = found.topic;
        rawNotes = found.rawContent || '';
      }
    } else if (battleMode === 'custom') {
      subj = customSubject.trim();
      top = customTopic.trim();
    } else if (battleMode === 'upload') {
      const cleanTopicFromFile = uploadedFileName ? uploadedFileName.replace(/\.[^/.]+$/, '').replace(/[_-]+/g, ' ') : 'Custom Notes Exam';
      subj = uploadSubject.trim() || cleanTopicFromFile;
      top = cleanTopicFromFile;
      rawNotes = !isCorruptedBinarySnippet(uploadedNotesText) ? uploadedNotesText.trim() : '';

      if (saveToWorkspace && onSaveUploadedSource) {
        onSaveUploadedSource(subj, top, rawNotes);
      }
    }

    if (!subj || !top) return;
    setBattleTitle(`${subj}: ${top}`);
    setPhase('loading');
    setScore(0);
    setCombo(0);
    setHp(3);
    setShieldUsed(false);
    setQIndex(0);
    setLastFeedback(null);

    try {
      const schema = {
        type: "OBJECT",
        properties: {
          questions: {
            type: "ARRAY",
            items: {
              type: "OBJECT",
              properties: {
                question: { type: "STRING" },
                options: { type: "ARRAY", items: { type: "STRING" } },
                correctIndex: { type: "INTEGER" },
                explanation: { type: "STRING" }
              }
            }
          }
        }
      };

      const prompt = `Generate 8 fast-paced, exam-standard multiple-choice battle questions specifically for Subject: "${subj}", Exam Topic: "${top}" for a ${student.category}.
${rawNotes ? `Generate questions DIRECTLY from these uploaded student notes/slides:\n"""${rawNotes.slice(0, 3500)}"""` : ''}
Each question must have a clear question string, 4 distinct human-readable options, correctIndex (0-3), and a brief 1-sentence explanation.`;

      const data = await callGeminiJSON(
        prompt,
        "You are Exam Hero, an energetic educational quiz battle master creating accurate exam questions.",
        schema
      );

      if (data?.questions?.length >= 4) {
        const fallbackQs = buildFallbackBattleQuestions(subj, top, rawNotes);
        const normalized = data.questions.slice(0, 8).map((q, idx) => {
          const fb = fallbackQs[idx] || fallbackQs[0];
          const validOpts = Array.isArray(q.options)
            ? q.options.filter(o => typeof o === 'string' && o.trim() && !isCorruptedBinarySnippet(o))
            : [];
          if (!q.question || isCorruptedBinarySnippet(q.question) || validOpts.length < 4) {
            return fb;
          }
          return {
            id: idx + 1,
            question: q.question.trim(),
            options: validOpts.slice(0, 4),
            correctIndex: typeof q.correctIndex === 'number' ? q.correctIndex : 0,
            explanation: (q.explanation || fb.explanation).trim()
          };
        });
        setBattleQuestions(normalized);
      } else {
        throw new Error("Fallback");
      }
    } catch (err) {
      setBattleQuestions(buildFallbackBattleQuestions(subj, top, rawNotes));
    }

    setTimeLeft(15);
    setPhase('playing');
  };

  const handleAnswer = (pickedIdx) => {
    const current = battleQuestions[qIndex];
    if (!current) return;
    const isCorrect = pickedIdx === current.correctIndex;

    if (isCorrect) {
      const speedBonus = timeLeft * 10;
      const newCombo = combo + 1;
      const earned = 100 + speedBonus + newCombo * 20;
      setScore(prev => prev + earned);
      setCombo(newCombo);
      setLastFeedback({ correct: true, points: earned, explanation: current.explanation });
    } else {
      setCombo(0);
      setHp(prev => prev - 1);
      setLastFeedback({
        correct: false,
        points: 0,
        explanation: `${pickedIdx === -1 ? "Time's up! " : ""}${current.explanation}`
      });
    }
  };

  const activateShieldBoost = () => {
    if (shieldUsed || lastFeedback) return;
    setShieldUsed(true);
    setTimeLeft(prev => prev + 10);
  };

  const nextQuestion = () => {
    if (hp <= 0 || qIndex + 1 >= battleQuestions.length) {
      setPhase('gameover');
      const best = Math.max(gameHighScore, score);
      setGameHighScore(best);
      awardXP(Math.max(25, Math.round(score / 15)), `Exam Hero Battle Finished (${score} pts)`);
    } else {
      setQIndex(prev => prev + 1);
      setTimeLeft(15);
      setLastFeedback(null);
    }
  };

  const leaderboard = useMemo(() => {
    const peers = isSecondary
      ? [
          { name: 'Aiman (Form 5)', pts: 1240 },
          { name: 'Mei Ling (SPM)', pts: 1080 },
          { name: 'Kavitha (Form 4)', pts: 890 },
          { name: 'Zulhilmi (SPM)', pts: 720 }
        ]
      : [
          { name: 'Amalina (CS Yr 3)', pts: 1380 },
          { name: 'Revathy (IT Media)', pts: 1190 },
          { name: 'Fatiha (Engineering)', pts: 960 },
          { name: 'Huda (Business IT)', pts: 810 }
        ];

    const currentBest = Math.max(gameHighScore, score);
    const combined = [...peers, { name: `${student.name} (You)`, pts: currentBest, isYou: true }];
    return combined.sort((a, b) => b.pts - a.pts);
  }, [isSecondary, gameHighScore, score, student.name]);

  return (
    <div className="grid grid-cols-1 lg:grid-cols-3 gap-6">
      <div className="lg:col-span-2 bg-white rounded-3xl p-6 sm:p-8 border border-slate-200/80 shadow-sm">
        <div className="flex items-center justify-between mb-6">
          <div>
            <h1 className="text-2xl font-extrabold text-slate-900 flex items-center gap-2.5">
              <Gamepad2 className="w-6 h-6 text-violet-600" />
              Exam Hero — Custom Topic Battle
            </h1>
            <p className="text-xs text-slate-500 mt-0.5">
              Upload your lecture notes/slides or pick a topic to generate a custom speed-battle exam!
            </p>
          </div>
          {phase === 'playing' && (
            <div className="flex items-center gap-2 sm:gap-3">
              {!shieldUsed && !lastFeedback && (
                <button
                  onClick={activateShieldBoost}
                  title="Add +10s Time Shield once per battle"
                  className="px-2.5 py-1 rounded-full bg-sky-50 hover:bg-sky-100 text-sky-700 border border-sky-200 text-xs font-extrabold flex items-center gap-1 transition"
                >
                  <Zap className="w-3.5 h-3.5" /> +10s Boost
                </button>
              )}
              <span className="px-3 py-1 rounded-full bg-rose-50 text-rose-600 text-xs font-extrabold flex items-center gap-1">
                <Shield className="w-3.5 h-3.5" /> {hp} HP
              </span>
              <span className="px-3 py-1 rounded-full bg-amber-50 text-amber-700 text-xs font-extrabold">
                {score} pts
              </span>
            </div>
          )}
        </div>

        {/* LOBBY */}
        {phase === 'lobby' && (
          <div className="space-y-5">
            <div className="p-5 rounded-2xl bg-gradient-to-br from-violet-50 to-indigo-50 border border-indigo-100 space-y-4">
              <label className="block text-xs font-extrabold uppercase tracking-wider text-indigo-800">
                Choose How to Generate Your Exam Battle
              </label>

              <div className="grid grid-cols-1 sm:grid-cols-3 gap-2 p-1.5 bg-white/80 rounded-2xl border border-indigo-100">
                <button
                  type="button"
                  onClick={() => setBattleMode('upload')}
                  className={`py-2.5 px-3 rounded-xl text-xs font-extrabold flex items-center justify-center gap-1.5 transition ${
                    battleMode === 'upload'
                      ? 'bg-indigo-600 text-white shadow-sm'
                      : 'text-slate-600 hover:bg-indigo-50'
                  }`}
                >
                  <Upload className="w-3.5 h-3.5" /> Upload Notes / Slides
                </button>
                <button
                  type="button"
                  onClick={() => setBattleMode('saved')}
                  className={`py-2.5 px-3 rounded-xl text-xs font-extrabold flex items-center justify-center gap-1.5 transition ${
                    battleMode === 'saved'
                      ? 'bg-indigo-600 text-white shadow-sm'
                      : 'text-slate-600 hover:bg-indigo-50'
                  }`}
                >
                  <BookOpen className="w-3.5 h-3.5" /> Added Subjects ({sources.length})
                </button>
                <button
                  type="button"
                  onClick={() => setBattleMode('custom')}
                  className={`py-2.5 px-3 rounded-xl text-xs font-extrabold flex items-center justify-center gap-1.5 transition ${
                    battleMode === 'custom'
                      ? 'bg-indigo-600 text-white shadow-sm'
                      : 'text-slate-600 hover:bg-indigo-50'
                  }`}
                >
                  <Edit3 className="w-3.5 h-3.5" /> Custom Exam Topic
                </button>
              </div>

              {/* OPTION A: UPLOAD NOTES / SLIDES */}
              {battleMode === 'upload' && (
                <div className="space-y-3.5 pt-1">
                  <div>
                    <label className="block text-xs font-bold text-slate-700 mb-1">
                      Subject / Course Name (Optional)
                    </label>
                    <input
                      type="text"
                      placeholder={isSecondary ? "e.g., Biology Chapter 4, Sejarah" : "e.g., 3D Modeling, IT Entrepreneurship"}
                      value={uploadSubject}
                      onChange={(e) => setUploadSubject(e.target.value)}
                      className="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 bg-white text-xs focus:outline-none focus:ring-2 focus:ring-indigo-500"
                    />
                  </div>

                  <label
                    onDragOver={(e) => e.preventDefault()}
                    onDrop={(e) => {
                      e.preventDefault();
                      processUploadedFile(e.dataTransfer.files?.[0]);
                    }}
                    className="flex flex-col items-center justify-center border-2 border-dashed border-indigo-300 bg-white hover:bg-indigo-50/70 rounded-2xl p-5 cursor-pointer transition text-center"
                  >
                    <FileUp className="w-8 h-8 text-indigo-600 mb-1.5" />
                    {uploadedFileName ? (
                      <div className="space-y-1">
                        <span className="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-emerald-100 text-emerald-800 text-xs font-extrabold">
                          <CheckCircle2 className="w-3.5 h-3.5" /> {uploadedFileName}
                        </span>
                        <p className="text-[11px] text-slate-500">Click or drop another file to replace</p>
                      </div>
                    ) : (
                      <>
                        <span className="text-xs font-extrabold text-indigo-800">
                          Click to Upload or Drag & Drop Study Notes / Slides
                        </span>
                        <span className="text-[11px] text-slate-500 mt-0.5">
                          Supports PDF, TXT, MD, or DOCX lecture notes
                        </span>
                      </>
                    )}
                    <input
                      type="file"
                      accept=".pdf,.txt,.md,.doc,.docx"
                      onChange={(e) => processUploadedFile(e.target.files?.[0])}
                      className="hidden"
                    />
                  </label>

                  {uploadNotice && (
                    <div className="p-3 rounded-xl bg-amber-50 border border-amber-200 text-[11px] text-amber-900 font-medium">
                      {uploadNotice}
                    </div>
                  )}

                  <div>
                    <div className="flex items-center justify-between mb-1">
                      <label className="text-xs font-bold text-slate-700">
                        Paste or Edit Key Notes / Slide Text (Optional):
                      </label>
                      {uploadedNotesText && (
                        <span className="text-[10px] font-bold text-indigo-600">
                          {uploadedNotesText.length} chars ready
                        </span>
                      )}
                    </div>
                    <textarea
                      rows={3}
                      placeholder="Paste lecture notes, definitions, or summary points here—AI will generate exam battle questions directly from this content..."
                      value={uploadedNotesText}
                      onChange={(e) => setUploadedNotesText(e.target.value)}
                      className="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 bg-white text-xs focus:outline-none focus:ring-2 focus:ring-indigo-500"
                    />
                  </div>

                  <label className="flex items-center gap-2 text-xs font-semibold text-slate-700 cursor-pointer select-none">
                    <input
                      type="checkbox"
                      checked={saveToWorkspace}
                      onChange={(e) => setSaveToWorkspace(e.target.checked)}
                      className="rounded border-slate-300 text-indigo-600 focus:ring-indigo-500"
                    />
                    Also save uploaded notes into my Study Notebook workspace
                  </label>
                </div>
              )}

              {/* OPTION B: ADDED SUBJECTS */}
              {battleMode === 'saved' && (
                <div className="space-y-2 pt-1">
                  {sources.length === 0 ? (
                    <div className="p-4 rounded-2xl bg-white border border-dashed border-indigo-200 text-center space-y-2">
                      <p className="text-xs text-slate-600 font-semibold">
                        You haven't added any subjects to your workspace yet.
                      </p>
                      <button
                        type="button"
                        onClick={() => setBattleMode('upload')}
                        className="px-3.5 py-1.5 rounded-xl bg-indigo-50 text-indigo-700 text-xs font-extrabold"
                      >
                        Upload Notes Instead →
                      </button>
                    </div>
                  ) : (
                    <div className="grid grid-cols-1 sm:grid-cols-2 gap-2">
                      {sources.map((src) => (
                        <button
                          key={src.id}
                          type="button"
                          onClick={() => setSelectedSrcId(src.id)}
                          className={`p-3 rounded-xl border text-left text-xs transition ${
                            selectedSrcId === src.id
                              ? 'bg-indigo-600 text-white border-indigo-600 font-bold shadow-sm'
                              : 'bg-white border-slate-200 text-slate-800 hover:border-indigo-400'
                          }`}
                        >
                          <div className="opacity-80 text-[10px]">{src.subject}</div>
                          <div className="truncate">{src.topic}</div>
                        </button>
                      ))}
                    </div>
                  )}
                </div>
              )}

              {/* OPTION C: CUSTOM SUBJECT & TOPIC */}
              {battleMode === 'custom' && (
                <div className="grid grid-cols-1 sm:grid-cols-2 gap-3 pt-1">
                  <div>
                    <label className="block text-xs font-bold text-slate-700 mb-1">Subject Name *</label>
                    <input
                      type="text"
                      placeholder={isSecondary ? "e.g., Chemistry, Sejarah" : "e.g., Data Structures, Marketing"}
                      value={customSubject}
                      onChange={(e) => setCustomSubject(e.target.value)}
                      className="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 bg-white text-xs focus:outline-none focus:ring-2 focus:ring-indigo-500"
                    />
                  </div>
                  <div>
                    <label className="block text-xs font-bold text-slate-700 mb-1">Exam Topic *</label>
                    <input
                      type="text"
                      placeholder={isSecondary ? "e.g., Electrochemistry" : "e.g., Binary Search Trees"}
                      value={customTopic}
                      onChange={(e) => setCustomTopic(e.target.value)}
                      className="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 bg-white text-xs focus:outline-none focus:ring-2 focus:ring-indigo-500"
                    />
                  </div>
                </div>
              )}

              <button
                onClick={startBattle}
                disabled={!canLaunchBattle()}
                className="w-full py-3.5 rounded-xl bg-gradient-to-r from-violet-600 to-indigo-600 hover:from-violet-700 hover:to-indigo-700 disabled:opacity-50 text-white font-extrabold text-sm shadow-lg flex items-center justify-center gap-2 transition"
              >
                <Zap className="w-4 h-4 text-amber-300" />
                {battleMode === 'upload'
                  ? 'Generate Exam Questions from Notes & Battle!'
                  : 'Launch Speed Challenge Battle'}
              </button>
            </div>
          </div>
        )}

        {/* LOADING */}
        {phase === 'loading' && (
          <div className="py-12 text-center">
            <RefreshCw className="w-10 h-10 text-violet-600 animate-spin mx-auto mb-3" />
            <h3 className="text-lg font-extrabold text-slate-900">Analyzing Material & Generating Exam Questions...</h3>
            <p className="text-xs text-slate-500">Building custom speed-battle challenges for {battleTitle}</p>
          </div>
        )}

        {/* PLAYING */}
        {phase === 'playing' && battleQuestions[qIndex] && (
          <div className="space-y-5">
            <div className="flex items-center justify-between text-xs font-bold">
              <span className="text-indigo-600">
                Question {qIndex + 1} / {battleQuestions.length} • Combo x{combo}
              </span>
              <span className={`px-3 py-1 rounded-full font-mono font-extrabold ${
                timeLeft <= 5 ? 'bg-rose-100 text-rose-700 animate-pulse' : 'bg-slate-100 text-slate-800'
              }`}>
                ⏱ {timeLeft}s
              </span>
            </div>

            <div className="p-5 rounded-2xl bg-slate-900 text-white font-bold text-base leading-relaxed">
              {battleQuestions[qIndex].question}
            </div>

            <div className="grid grid-cols-1 sm:grid-cols-2 gap-3">
              {battleQuestions[qIndex].options.map((opt, idx) => {
                let btnClass = 'bg-slate-50 hover:bg-indigo-50 border-slate-200 hover:border-indigo-400 text-slate-800';
                if (lastFeedback) {
                  if (idx === battleQuestions[qIndex].correctIndex) {
                    btnClass = 'bg-emerald-500 text-white border-emerald-500 font-extrabold';
                  } else {
                    btnClass = 'bg-slate-100 text-slate-400 border-slate-200';
                  }
                }
                return (
                  <button
                    key={idx}
                    disabled={!!lastFeedback}
                    onClick={() => handleAnswer(idx)}
                    className={`p-4 rounded-2xl border-2 text-left text-xs font-bold transition ${btnClass}`}
                  >
                    {opt}
                  </button>
                );
              })}
            </div>

            {lastFeedback && (
              <div className={`p-4 rounded-2xl border flex flex-col sm:flex-row sm:items-center justify-between gap-3 ${
                lastFeedback.correct ? 'bg-emerald-50 border-emerald-200 text-emerald-900' : 'bg-rose-50 border-rose-200 text-rose-900'
              }`}>
                <div className="text-xs">
                  <div className="font-extrabold text-sm mb-0.5">
                    {lastFeedback.correct ? `⚡ Direct Hit! +${lastFeedback.points} pts` : '💥 Shield Damaged!'}
                  </div>
                  <p>{lastFeedback.explanation}</p>
                </div>
                <button
                  onClick={nextQuestion}
                  className="px-5 py-2.5 rounded-xl bg-slate-900 text-white text-xs font-extrabold shrink-0"
                >
                  Next →
                </button>
              </div>
            )}
          </div>
        )}

        {/* GAME OVER */}
        {phase === 'gameover' && (
          <div className="py-8 text-center space-y-4">
            <Trophy className="w-14 h-14 text-amber-500 mx-auto" />
            <h2 className="text-2xl font-extrabold text-slate-900">Battle Complete!</h2>
            <p className="text-sm text-slate-600">
              Topic: <span className="font-bold">{battleTitle}</span>
            </p>
            <div className="inline-block px-6 py-3 rounded-2xl bg-indigo-50 border border-indigo-200 text-2xl font-black text-indigo-700">
              Final Score: {score} pts
            </div>
            <div>
              <button
                onClick={() => setPhase('lobby')}
                className="px-6 py-3 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-sm font-bold"
              >
                Play Another Topic Battle
              </button>
            </div>
          </div>
        )}
      </div>

      {/* Category-Filtered Leaderboard */}
      <div className="bg-white rounded-3xl p-6 border border-slate-200/80 shadow-sm h-fit">
        <div className="flex items-center justify-between mb-1">
          <h3 className="text-base font-extrabold text-slate-900 flex items-center gap-2">
            <Trophy className="w-5 h-5 text-amber-500" /> Leaderboard
          </h3>
          <span className="px-2.5 py-0.5 rounded-full bg-indigo-50 text-indigo-700 text-[10px] font-extrabold">
            {isSecondary ? 'Secondary School' : 'University'}
          </span>
        </div>
        <p className="text-xs text-slate-500 mb-4">Filtered by your student category</p>

        <div className="space-y-2.5">
          {leaderboard.map((row, idx) => (
            <div
              key={idx}
              className={`p-3 rounded-2xl flex items-center justify-between text-xs ${
                row.isYou
                  ? 'bg-indigo-600 text-white font-extrabold shadow-md shadow-indigo-100'
                  : 'bg-slate-50 text-slate-800 font-bold'
              }`}
            >
              <div className="flex items-center gap-2.5">
                <span className={`w-6 h-6 rounded-full flex items-center justify-center text-[11px] font-black ${
                  idx === 0 ? 'bg-amber-400 text-slate-900' : row.isYou ? 'bg-white/20 text-white' : 'bg-slate-200 text-slate-600'
                }`}>
                  {idx + 1}
                </span>
                <span>{row.name}</span>
              </div>
              <span>{row.pts} pts</span>
            </div>
          ))}
        </div>
      </div>
    </div>
  );
}

// ============================================================================
// MODULE 6: SETTINGS
// ============================================================================
function SettingsModule({ student, setStudent, onResetWorkspace, onLogout, notify }) {
  const [name, setName] = useState(student.name);
  const [category, setCategory] = useState(student.category);
  const [goal, setGoal] = useState(student.dailyGoalMins || 60);

  const handleSave = (e) => {
    e.preventDefault();
    if (!name.trim()) return;
    setStudent(prev => ({
      ...prev,
      name: name.trim(),
      category,
      dailyGoalMins: Number(goal) || 60
    }));
    notify("Student profile & study preferences updated!");
  };

  return (
    <div className="max-w-2xl bg-white rounded-3xl p-6 sm:p-8 border border-slate-200/80 shadow-sm space-y-6">
      <div>
        <h1 className="text-2xl font-extrabold text-slate-900 flex items-center gap-2.5">
          <Settings className="w-6 h-6 text-indigo-600" /> Workspace Settings
        </h1>
        <p className="text-xs text-slate-500 mt-1">Customize your student profile, daily study targets, or reset your workspace.</p>
      </div>

      <form onSubmit={handleSave} className="space-y-4">
        <div>
          <label className="block text-xs font-bold text-slate-600 mb-1">Student Name</label>
          <input
            type="text"
            value={name}
            onChange={(e) => setName(e.target.value)}
            className="w-full px-4 py-2.5 rounded-xl border border-slate-200 text-sm"
          />
        </div>

        <div>
          <label className="block text-xs font-bold text-slate-600 mb-1">Education Category</label>
          <select
            value={category}
            onChange={(e) => setCategory(e.target.value)}
            className="w-full px-4 py-2.5 rounded-xl border border-slate-200 text-sm bg-white"
          >
            <option value="Secondary School Student (Ages 13–17)">Secondary School Student (Ages 13–17)</option>
            <option value="University Student (Ages 18+)">University Student (Ages 18+)</option>
          </select>
        </div>

        <div>
          <label className="block text-xs font-bold text-slate-600 mb-1">Daily Study Goal (Minutes)</label>
          <input
            type="number"
            min="15"
            max="480"
            value={goal}
            onChange={(e) => setGoal(e.target.value)}
            className="w-full px-4 py-2.5 rounded-xl border border-slate-200 text-sm"
          />
        </div>

        <button
          type="submit"
          className="px-6 py-3 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-sm font-bold"
        >
          Save Changes
        </button>
      </form>

      <div className="pt-6 border-t border-slate-100 flex flex-wrap gap-3">
        <button
          onClick={onResetWorkspace}
          className="px-4 py-2.5 rounded-xl bg-rose-50 hover:bg-rose-100 text-rose-700 border border-rose-200 text-xs font-bold flex items-center gap-1.5"
        >
          <Trash2 className="w-4 h-4" /> Clear & Reset Empty Workspace
        </button>
        <button
          onClick={onLogout}
          className="px-4 py-2.5 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs font-bold flex items-center gap-1.5"
        >
          <LogOut className="w-4 h-4" /> Switch Student Account
        </button>
      </div>
    </div>
  );
}

// ============================================================================
// ADD SOURCE / SUBJECT MODAL (TOPIC ENTRY OR SAFE FILE UPLOAD)
// ============================================================================
function AddSourceModal({ isOpen, initialMode, student, onClose, onAddSource }) {
  const [mode, setMode] = useState(initialMode || 'topic');
  const [subject, setSubject] = useState('');
  const [topic, setTopic] = useState('');
  const [deadline, setDeadline] = useState('');
  const [rawContent, setRawContent] = useState('');
  const [fileName, setFileName] = useState('');
  const [fileNotice, setFileNotice] = useState('');
  const [isGenerating, setIsGenerating] = useState(false);

  useEffect(() => {
    if (isOpen) {
      setMode(initialMode || 'topic');
      setSubject('');
      setTopic('');
      setDeadline('');
      setRawContent('');
      setFileName('');
      setFileNotice('');
    }
  }, [isOpen, initialMode]);

  if (!isOpen) return null;

  const isSecondary = student.category.includes('Secondary');

  const handleFileChange = (e) => {
    const file = e.target.files?.[0];
    if (!file) return;
    setFileName(file.name);
    if (!topic) {
      setTopic(file.name.replace(/\.[^/.]+$/, '').replace(/[_-]+/g, ' '));
    }
    extractReadableFileText(file, ({ text, notice }) => {
      setRawContent(text);
      setFileNotice(notice);
    });
  };

  const handleSubmit = async (e) => {
    e.preventDefault();
    const finalSubject = subject.trim() || (fileName ? 'Uploaded Notes' : 'General Studies');
    const finalTopic = topic.trim() || fileName.replace(/\.[^/.]+$/, '') || 'Core Concepts';
    const safeNotes = !isCorruptedBinarySnippet(rawContent) ? rawContent.trim() : '';
    setIsGenerating(true);

    let generatedPack = null;
    try {
      const schema = {
        type: "OBJECT",
        properties: {
          summary: {
            type: "OBJECT",
            properties: {
              overview: { type: "STRING" },
              keyPoints: { type: "ARRAY", items: { type: "STRING" } },
              formulasOrTerms: {
                type: "ARRAY",
                items: {
                  type: "OBJECT",
                  properties: {
                    term: { type: "STRING" },
                    definition: { type: "STRING" }
                  }
                }
              }
            }
          },
          mindMap: {
            type: "OBJECT",
            properties: {
              center: { type: "STRING" },
              branches: {
                type: "ARRAY",
                items: {
                  type: "OBJECT",
                  properties: {
                    title: { type: "STRING" },
                    children: { type: "ARRAY", items: { type: "STRING" } }
                  }
                }
              }
            }
          },
          infographic: {
            type: "OBJECT",
            properties: {
              headline: { type: "STRING" },
              stats: {
                type: "ARRAY",
                items: {
                  type: "OBJECT",
                  properties: {
                    label: { type: "STRING" },
                    value: { type: "STRING" },
                    note: { type: "STRING" }
                  }
                }
              },
              steps: {
                type: "ARRAY",
                items: {
                  type: "OBJECT",
                  properties: {
                    step: { type: "STRING" },
                    desc: { type: "STRING" }
                  }
                }
              },
              takeaway: { type: "STRING" }
            }
          },
          easyExplanation: {
            type: "OBJECT",
            properties: {
              analogyTitle: { type: "STRING" },
              analogyText: { type: "STRING" },
              hardConceptBreakdown: {
                type: "ARRAY",
                items: {
                  type: "OBJECT",
                  properties: {
                    concept: { type: "STRING" },
                    simpleTruth: { type: "STRING" }
                  }
                }
              }
            }
          },
          quickQuiz: {
            type: "ARRAY",
            items: {
              type: "OBJECT",
              properties: {
                question: { type: "STRING" },
                options: { type: "ARRAY", items: { type: "STRING" } },
                correctIndex: { type: "INTEGER" },
                explanation: { type: "STRING" }
              }
            }
          }
        }
      };

      const prompt = `Create a comprehensive interactive study pack for a ${student.category} studying Subject: "${finalSubject}", Topic: "${finalTopic}".
${safeNotes ? `Source notes:\n"""${safeNotes.slice(0, 3000)}"""` : ''}
Provide simplified summary notes, 3 key terms/formulas, a 4-branch visual mind map, an infographic overview with 3 stats & 3 steps, an easy real-world analogy, and 3 multiple-choice comprehension questions.`;

      generatedPack = await callGeminiJSON(
        prompt,
        "You are SmartStudy AI, an expert educational assistant.",
        schema
      );
    } catch (err) {
      generatedPack = null;
    }

    if (!generatedPack || !generatedPack.summary) {
      generatedPack = buildFallbackStudyPack(finalSubject, finalTopic, safeNotes, student.category);
    }

    onAddSource({
      id: 'src-' + Date.now(),
      subject: finalSubject,
      topic: finalTopic,
      deadline: deadline.trim(),
      rawContent: safeNotes,
      pack: generatedPack
    });

    setIsGenerating(false);
    onClose();
  };

  return (
    <div className="fixed inset-0 z-50 bg-slate-900/60 backdrop-blur-xs flex items-center justify-center p-4">
      <div className="bg-white rounded-3xl max-w-lg w-full p-6 sm:p-7 shadow-2xl border border-slate-200">
        <div className="flex items-center justify-between mb-4">
          <h2 className="text-lg font-extrabold text-slate-900 flex items-center gap-2">
            <Sparkles className="w-5 h-5 text-indigo-600" />
            Add Study Subject or Material
          </h2>
          <button onClick={onClose} className="text-slate-400 hover:text-slate-600 text-sm font-bold">
            ✕
          </button>
        </div>

        <div className="grid grid-cols-2 gap-2 p-1 bg-slate-100 rounded-xl mb-5">
          <button
            type="button"
            onClick={() => setMode('topic')}
            className={`py-2 rounded-lg text-xs font-extrabold transition ${
              mode === 'topic' ? 'bg-white text-indigo-600 shadow-xs' : 'text-slate-600'
            }`}
          >
            Enter Subject & Topic
          </button>
          <button
            type="button"
            onClick={() => setMode('upload')}
            className={`py-2 rounded-lg text-xs font-extrabold transition ${
              mode === 'upload' ? 'bg-white text-indigo-600 shadow-xs' : 'text-slate-600'
            }`}
          >
            Upload PDF / Lecture Slides
          </button>
        </div>

        <form onSubmit={handleSubmit} className="space-y-4">
          <div>
            <label className="block text-xs font-bold text-slate-600 mb-1">Subject / Course Name *</label>
            <input
              type="text"
              required
              placeholder={isSecondary ? "e.g., Biology, Add Math, Sejarah" : "e.g., 3D Animation, Database Systems"}
              value={subject}
              onChange={(e) => setSubject(e.target.value)}
              className="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500"
            />
          </div>

          <div>
            <label className="block text-xs font-bold text-slate-600 mb-1">Topic / Chapter Title *</label>
            <input
              type="text"
              required
              placeholder={isSecondary ? "e.g., Photosynthesis, Quadratic Equations" : "e.g., Polygon Modeling & UV Unwrapping"}
              value={topic}
              onChange={(e) => setTopic(e.target.value)}
              className="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500"
            />
          </div>

          {mode === 'upload' && (
            <div className="space-y-2.5">
              <label className="flex flex-col items-center justify-center border-2 border-dashed border-indigo-200 bg-indigo-50/40 hover:bg-indigo-50 rounded-2xl p-4 cursor-pointer">
                <FileUp className="w-6 h-6 text-indigo-600 mb-1" />
                <span className="text-xs font-bold text-indigo-700">
                  {fileName ? `Selected: ${fileName}` : 'Choose PDF Slides, TXT or Markdown Notes'}
                </span>
                <input type="file" accept=".pdf,.txt,.md,.doc,.docx" onChange={handleFileChange} className="hidden" />
              </label>

              {fileNotice && (
                <div className="p-2.5 rounded-xl bg-amber-50 border border-amber-200 text-[11px] text-amber-900 font-medium">
                  {fileNotice}
                </div>
              )}

              <textarea
                rows={3}
                placeholder="Optional: Paste lecture notes or key points here..."
                value={rawContent}
                onChange={(e) => setRawContent(e.target.value)}
                className="w-full px-3.5 py-2 rounded-xl border border-slate-200 text-xs focus:outline-none focus:ring-2 focus:ring-indigo-500"
              />
            </div>
          )}

          <div>
            <label className="block text-xs font-bold text-slate-600 mb-1">Target Exam / Deadline (Optional)</label>
            <input
              type="text"
              placeholder="e.g., Midterm Next Friday, SPM Trial"
              value={deadline}
              onChange={(e) => setDeadline(e.target.value)}
              className="w-full px-3.5 py-2 rounded-xl border border-slate-200 text-xs focus:outline-none focus:ring-2 focus:ring-indigo-500"
            />
          </div>

          <button
            type="submit"
            disabled={isGenerating}
            className="w-full py-3 rounded-xl bg-gradient-to-r from-indigo-600 to-violet-600 hover:from-indigo-700 hover:to-violet-700 text-white font-extrabold text-sm shadow-lg flex items-center justify-center gap-2"
          >
            {isGenerating ? (
              <>
                <RefreshCw className="w-4 h-4 animate-spin" /> Generating AI Study Pack...
              </>
            ) : (
              <>
                <Sparkles className="w-4 h-4" /> Generate Notes, Mind Map & Quiz
              </>
            )}
          </button>
        </form>
      </div>
    </div>
  );
}

// ============================================================================
// MAIN APPLICATION SHELL (LOGIN + SIDEBAR + 5 CORE MODULES)
// ============================================================================
export default function App() {
  const [student, setStudent] = useState(null);
  const [loginName, setLoginName] = useState('');
  const [loginCategory, setLoginCategory] = useState('University Student (Ages 18+)');

  const [activeTab, setActiveTab] = useState('home');
  const [addModalOpen, setAddModalOpen] = useState(false);
  const [addModalMode, setAddModalMode] = useState('topic');
  const [toastMsg, setToastMsg] = useState('');

  const [sources, setSources] = useState([]);
  const [selectedSourceId, setSelectedSourceId] = useState(null);
  const [tasks, setTasks] = useState([]);
  const [timetableSlots, setTimetableSlots] = useState({});
  const [focusHistory, setFocusHistory] = useState([]);
  const [quizHistory, setQuizHistory] = useState([]);
  const [gameHighScore, setGameHighScore] = useState(0);

  const notify = (msg) => {
    setToastMsg(msg);
    setTimeout(() => setToastMsg(''), 3500);
  };

  const awardXP = (amount, message) => {
    if (amount > 0) {
      setStudent(prev => prev ? { ...prev, xp: (prev.xp || 0) + amount } : prev);
    }
    if (message) notify(message);
  };

  const handleLogin = (e) => {
    e.preventDefault();
    if (!loginName.trim()) return;
    setStudent({
      name: loginName.trim(),
      category: loginCategory,
      xp: 0,
      studiedTodayMins: 0,
      dailyGoalMins: 60
    });
    setActiveTab('home');
  };

  const handleOpenAdd = (mode = 'topic') => {
    setAddModalMode(mode);
    setAddModalOpen(true);
  };

  const handleAddSource = (newSrc) => {
    setSources(prev => [newSrc, ...prev]);
    setSelectedSourceId(newSrc.id);
    setActiveTab('notes');
    awardXP(25, `Added "${newSrc.topic}" & generated AI study pack!`);
  };

  const handleResetWorkspace = () => {
    setSources([]);
    setSelectedSourceId(null);
    setTasks([]);
    setTimetableSlots({});
    setFocusHistory([]);
    setQuizHistory([]);
    setGameHighScore(0);
    setStudent(prev => prev ? { ...prev, xp: 0, studiedTodayMins: 0 } : prev);
    setActiveTab('home');
    notify("Workspace reset to clean empty state!");
  };

  if (!student) {
    return (
      <div className="min-h-screen bg-gradient-to-br from-indigo-950 via-indigo-900 to-violet-950 flex items-center justify-center p-4">
        <div className="max-w-md w-full bg-white rounded-3xl p-7 sm:p-9 shadow-2xl border border-indigo-100">
          <div className="flex items-center gap-3 mb-6">
            <div className="w-12 h-12 rounded-2xl bg-gradient-to-br from-indigo-600 to-violet-600 text-white flex items-center justify-center shadow-lg">
              <GraduationCap className="w-7 h-7" />
            </div>
            <div>
              <h1 className="text-2xl font-black text-slate-900 tracking-tight">SmartStudy AI</h1>
              <p className="text-xs font-semibold text-indigo-600">Learn Smarter, Achieve Higher!</p>
            </div>
          </div>

          <p className="text-xs text-slate-500 mb-6 leading-relaxed">
            Your all-in-one AI study notebook, timetable planner, focus tracker, and gamified exam trainer. Enter your details to open your clean workspace.
          </p>

          <form onSubmit={handleLogin} className="space-y-5">
            <div>
              <label className="block text-xs font-extrabold text-slate-700 mb-1.5">Your Name *</label>
              <input
                type="text"
                required
                placeholder="Enter your name (e.g., Amalina, Aiman)"
                value={loginName}
                onChange={(e) => setLoginName(e.target.value)}
                className="w-full px-4 py-3 rounded-xl border border-slate-200 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-600"
              />
            </div>

            <div>
              <label className="block text-xs font-extrabold text-slate-700 mb-2">Student Category *</label>
              <div className="grid grid-cols-1 gap-2.5">
                {[
                  {
                    value: 'Secondary School Student (Ages 13–17)',
                    title: 'Secondary School Student (Ages 13–17)',
                    sub: 'SPM / High School subjects, homework & exam prep',
                    icon: School
                  },
                  {
                    value: 'University Student (Ages 18+)',
                    title: 'University Student (Ages 18+)',
                    sub: 'Lectures, assignments, lab slides & final exams',
                    icon: GraduationCap
                  }
                ].map((opt) => {
                  const Icon = opt.icon;
                  const active = loginCategory === opt.value;
                  return (
                    <button
                      key={opt.value}
                      type="button"
                      onClick={() => setLoginCategory(opt.value)}
                      className={`p-3.5 rounded-2xl border-2 text-left flex items-center gap-3.5 transition ${
                        active
                          ? 'border-indigo-600 bg-indigo-50/70'
                          : 'border-slate-200 hover:border-indigo-300'
                      }`}
                    >
                      <div className={`w-10 h-10 rounded-xl flex items-center justify-center shrink-0 ${
                        active ? 'bg-indigo-600 text-white' : 'bg-slate-100 text-slate-600'
                      }`}>
                        <Icon className="w-5 h-5" />
                      </div>
                      <div>
                        <div className="text-xs font-extrabold text-slate-900">{opt.title}</div>
                        <div className="text-[11px] text-slate-500">{opt.sub}</div>
                      </div>
                    </button>
                  );
                })}
              </div>
            </div>

            <button
              type="submit"
              className="w-full py-3.5 rounded-2xl bg-gradient-to-r from-indigo-600 to-violet-600 hover:from-indigo-700 hover:to-violet-700 text-white font-extrabold text-sm shadow-lg shadow-indigo-200 flex items-center justify-center gap-2 transition"
            >
              Enter My Study Workspace <ArrowRight className="w-4 h-4" />
            </button>
          </form>
        </div>
      </div>
    );
  }

  const navItems = [
    { id: 'home', label: 'Home', icon: Home },
    { id: 'notes', label: 'Notes', icon: BookOpen, badge: sources.length || null },
    { id: 'timetable', label: 'Timetable', icon: Calendar },
    { id: 'challenge', label: 'Challenge', icon: Timer },
    { id: 'quiz', label: 'Quiz', icon: HelpCircle },
    { id: 'game', label: 'Game', icon: Gamepad2 },
    { id: 'settings', label: 'Settings', icon: Settings },
  ];

  return (
    <div className="min-h-screen bg-slate-100/80 flex flex-col md:flex-row text-slate-900">
      <aside className="w-full md:w-64 bg-indigo-950 text-white flex flex-col justify-between shrink-0">
        <div className="p-4 sm:p-5">
          <div className="flex items-center justify-between md:justify-start gap-3 mb-5">
            <div className="flex items-center gap-2.5">
              <div className="w-9 h-9 rounded-xl bg-indigo-500 flex items-center justify-center">
                <GraduationCap className="w-5 h-5 text-white" />
              </div>
              <div>
                <div className="font-black text-base tracking-tight">SmartStudy AI</div>
                <div className="text-[10px] text-indigo-300 font-semibold">
                  {student.category.includes('Secondary') ? 'Secondary School' : 'University Edition'}
                </div>
              </div>
            </div>
            <div className="md:hidden px-2.5 py-1 rounded-full bg-amber-400/20 text-amber-300 text-xs font-extrabold">
              ⚡ {student.xp} XP
            </div>
          </div>

          <button
            onClick={() => handleOpenAdd('topic')}
            className="w-full py-2.5 px-3.5 rounded-xl bg-gradient-to-r from-indigo-500 to-violet-500 hover:from-indigo-400 hover:to-violet-400 text-white text-xs font-extrabold shadow-md flex items-center justify-center gap-2 mb-5 transition"
          >
            <Plus className="w-4 h-4" /> Add Source / Subject
          </button>

          <nav className="flex md:flex-col gap-1 overflow-x-auto pb-1 md:pb-0">
            {navItems.map((item) => {
              const Icon = item.icon;
              const active = activeTab === item.id;
              return (
                <button
                  key={item.id}
                  onClick={() => setActiveTab(item.id)}
                  className={`flex items-center justify-between px-3.5 py-2.5 rounded-xl text-xs font-bold transition whitespace-nowrap ${
                    active
                      ? 'bg-indigo-600 text-white shadow-sm'
                      : 'text-indigo-200 hover:bg-indigo-900/70 hover:text-white'
                  }`}
                >
                  <span className="flex items-center gap-2.5">
                    <Icon className="w-4 h-4" />
                    {item.label}
                  </span>
                  {item.badge ? (
                    <span className="ml-2 px-2 py-0.5 rounded-full bg-white/20 text-[10px] font-extrabold">
                      {item.badge}
                    </span>
                  ) : null}
                </button>
              );
            })}
          </nav>
        </div>

        <div className="hidden md:block p-4 border-t border-indigo-900/80 space-y-3">
          <div className="p-3 rounded-2xl bg-indigo-900/60 border border-indigo-800/80">
            <div className="flex items-center justify-between text-xs font-extrabold mb-1">
              <span className="truncate">{student.name}</span>
              <span className="text-amber-300">⚡ {student.xp} XP</span>
            </div>
            <div className="text-[10px] text-indigo-300 truncate">{student.category}</div>
          </div>
          <button
            onClick={() => setStudent(null)}
            className="w-full py-2 px-3 rounded-xl text-xs font-bold text-indigo-300 hover:text-white hover:bg-indigo-900/60 flex items-center gap-2 transition"
          >
            <LogOut className="w-4 h-4" /> Log Out
          </button>
        </div>
      </aside>

      <main className="flex-1 p-4 sm:p-6 lg:p-8 max-w-7xl w-full mx-auto overflow-y-auto">
        {toastMsg && (
          <div className="fixed bottom-5 right-5 z-50 bg-slate-900 text-white px-4 py-3 rounded-2xl shadow-xl text-xs font-bold flex items-center gap-2 border border-indigo-500/40">
            <Sparkles className="w-4 h-4 text-amber-400" />
            <span>{toastMsg}</span>
          </div>
        )}

        {activeTab === 'home' && (
          <HomeDashboard
            student={student}
            sources={sources}
            tasks={tasks}
            timetableSlots={timetableSlots}
            focusHistory={focusHistory}
            quizHistory={quizHistory}
            gameHighScore={gameHighScore}
            onOpenAdd={handleOpenAdd}
            onNavigate={(tab, srcId) => {
              if (srcId) setSelectedSourceId(srcId);
              setActiveTab(tab);
            }}
          />
        )}

        {activeTab === 'notes' && (
          <NotesModule
            student={student}
            sources={sources}
            selectedSourceId={selectedSourceId}
            setSelectedSourceId={setSelectedSourceId}
            onOpenAdd={handleOpenAdd}
            awardXP={awardXP}
          />
        )}

        {activeTab === 'timetable' && (
          <TimetableModule
            sources={sources}
            tasks={tasks}
            setTasks={setTasks}
            slots={timetableSlots}
            setSlots={setTimetableSlots}
            awardXP={awardXP}
            notify={notify}
          />
        )}

        {activeTab === 'challenge' && (
          <StudyChallengeModule
            student={student}
            setStudent={setStudent}
            sources={sources}
            focusHistory={focusHistory}
            setFocusHistory={setFocusHistory}
            awardXP={awardXP}
            onOpenAdd={() => handleOpenAdd('topic')}
          />
        )}

        {activeTab === 'quiz' && (
          <DiagnosticQuizModule
            student={student}
            sources={sources}
            setQuizHistory={setQuizHistory}
            awardXP={awardXP}
            onGoToNotes={() => setActiveTab('notes')}
          />
        )}

        {activeTab === 'game' && (
          <ExamHeroModule
            student={student}
            sources={sources}
            onSaveUploadedSource={(subj, top, rawContent) => {
              const pack = buildFallbackStudyPack(subj, top, rawContent, student.category);
              const newSrc = {
                id: 'src-' + Date.now(),
                subject: subj,
                topic: top,
                deadline: '',
                rawContent,
                pack
              };
              setSources(prev => [newSrc, ...prev]);
              setSelectedSourceId(newSrc.id);
            }}
            gameHighScore={gameHighScore}
            setGameHighScore={setGameHighScore}
            awardXP={awardXP}
          />
        )}

        {activeTab === 'settings' && (
          <SettingsModule
            student={student}
            setStudent={setStudent}
            onResetWorkspace={handleResetWorkspace}
            onLogout={() => setStudent(null)}
            notify={notify}
          />
        )}
      </main>

      <AddSourceModal
        isOpen={addModalOpen}
        initialMode={addModalMode}
        student={student}
        onClose={() => setAddModalOpen(false)}
        onAddSource={handleAddSource}
      />
    </div>
  );
}