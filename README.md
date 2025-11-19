# Snowflake-AI-ML-architecture
import React, { useState } from 'react';
import { Database, Brain, Lock, Cloud, Zap, FileText, GitBranch, BarChart3, Shield, Search, Layers, Settings, Users, AlertCircle } from 'lucide-react';

const SnowflakeArchitecture = () => {
  const [selectedLayer, setSelectedLayer] = useState(null);

  const layers = [
    {
      id: 'ingestion',
      name: 'Data Ingestion Layer',
      icon: Database,
      color: 'bg-blue-500',
      components: [
        'Snowpipe (Streaming)',
        'External Stages (S3, Azure, GCS)',
        'COPY INTO commands',
        'Change Data Capture (CDC)',
        'REST APIs & Connectors',
        'Document Loading (PDF, Images)'
      ]
    },
    {
      id: 'storage',
      name: 'Storage & Data Lake',
      icon: Layers,
      color: 'bg-green-500',
      components: [
        'Raw Data Tables',
        'Structured Data (Parquet, ORC)',
        'Semi-Structured (JSON, XML)',
        'Unstructured (Documents, Images)',
        'Time Travel (90 days)',
        'Zero-Copy Cloning'
      ]
    },
    {
      id: 'processing',
      name: 'Data Processing & ETL',
      icon: Settings,
      color: 'bg-purple-500',
      components: [
        'Snowpark (Python, Scala, Java)',
        'SQL Transformations',
        'Streams & Tasks',
        'Dynamic Tables',
        'Data Quality Checks',
        'Feature Engineering'
      ]
    },
    {
      id: 'ml',
      name: 'ML/AI Core Layer',
      icon: Brain,
      color: 'bg-pink-500',
      components: [
        'Cortex LLM Functions',
        'Snowpark ML',
        'ML Model Registry',
        'Feature Store',
        'AutoML',
        'Time Series Forecasting'
      ]
    },
    {
      id: 'cortex',
      name: 'Cortex AI Services',
      icon: Zap,
      color: 'bg-yellow-500',
      components: [
        'Complete (LLM Generation)',
        'Sentiment Analysis',
        'Translation',
        'Summarization',
        'Extract Answer',
        'Parse Document (OCR)'
      ]
    },
    {
      id: 'rag',
      name: 'RAG & Search',
      icon: Search,
      color: 'bg-cyan-500',
      components: [
        'Cortex Search Service',
        'Vector Embeddings (embed_text_768)',
        'Similarity Search',
        'Hybrid Search (Keyword + Semantic)',
        'Document Chunking',
        'Context Retrieval'
      ]
    },
    {
      id: 'governance',
      name: 'Security & Governance',
      icon: Shield,
      color: 'bg-red-500',
      components: [
        'RBAC (Role-Based Access)',
        'Data Masking Policies',
        'Row-Level Security',
        'Object Tagging',
        'Audit Logging',
        'Encryption (Rest & Transit)'
      ]
    },
    {
      id: 'monitoring',
      name: 'Monitoring & Observability',
      icon: AlertCircle,
      color: 'bg-orange-500',
      components: [
        'Query History & Performance',
        'Model Drift Detection',
        'Resource Monitors',
        'Alert Notifications',
        'Cost Usage Tracking',
        'Access History'
      ]
    },
    {
      id: 'serving',
      name: 'Model Serving & APIs',
      icon: GitBranch,
      color: 'bg-indigo-500',
      components: [
        'UDFs (User Defined Functions)',
        'Stored Procedures',
        'External Functions',
        'REST APIs',
        'Streamlit Apps',
        'SQL API'
      ]
    },
    {
      id: 'analytics',
      name: 'Analytics & Visualization',
      icon: BarChart3,
      color: 'bg-teal-500',
      components: [
        'Snowflake Notebooks',
        'Cortex Analyst (NL to SQL)',
        'Dashboards',
        'Tableau/Power BI Integration',
        'Python/Pandas',
        'Custom Applications'
      ]
    }
  ];

  const connections = [
    { from: 'ingestion', to: 'storage' },
    { from: 'storage', to: 'processing' },
    { from: 'processing', to: 'ml' },
    { from: 'ml', to: 'cortex' },
    { from: 'cortex', to: 'rag' },
    { from: 'processing', to: 'rag' },
    { from: 'ml', to: 'serving' },
    { from: 'rag', to: 'serving' },
    { from: 'serving', to: 'analytics' },
  ];

  const externalSystems = [
    { name: 'AWS S3', icon: Cloud, color: 'text-orange-500' },
    { name: 'Azure Blob', icon: Cloud, color: 'text-blue-500' },
    { name: 'GCP Storage', icon: Cloud, color: 'text-green-500' },
    { name: 'MongoDB', icon: Database, color: 'text-green-600' },
    { name: 'Kafka', icon: Zap, color: 'text-purple-500' },
    { name: 'Applications', icon: Users, color: 'text-gray-600' }
  ];

  return (
    <div className="w-full h-screen bg-gradient-to-br from-slate-900 via-slate-800 to-slate-900 p-8 overflow-auto">
      <div className="max-w-7xl mx-auto">
        {/* Header */}
        <div className="text-center mb-8">
          <h1 className="text-4xl font-bold text-white mb-2 flex items-center justify-center gap-3">
            <Database className="text-blue-400" size={40} />
            Snowflake AI/ML Architecture
          </h1>
          <p className="text-gray-400">End-to-End Production AI Platform</p>
        </div>

        {/* External Systems */}
        <div className="mb-8 p-4 bg-slate-800/50 rounded-lg border border-slate-700">
          <h3 className="text-white font-semibold mb-3 flex items-center gap-2">
            <Cloud size={20} className="text-blue-400" />
            External Data Sources
          </h3>
          <div className="flex flex-wrap gap-4">
            {externalSystems.map((system, idx) => {
              const Icon = system.icon;
              return (
                <div key={idx} className="flex items-center gap-2 bg-slate-700/50 px-3 py-2 rounded">
                  <Icon size={18} className={system.color} />
                  <span className="text-gray-300 text-sm">{system.name}</span>
                </div>
              );
            })}
          </div>
        </div>

        {/* Main Architecture Layers */}
        <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4 mb-8">
          {layers.map((layer) => {
            const Icon = layer.icon;
            const isSelected = selectedLayer === layer.id;
            
            return (
              <div
                key={layer.id}
                onClick={() => setSelectedLayer(isSelected ? null : layer.id)}
                className={`
                  ${layer.color} bg-opacity-10 border-2 
                  ${isSelected ? `${layer.color.replace('bg-', 'border-')}` : 'border-transparent'}
                  rounded-lg p-4 cursor-pointer hover:bg-opacity-20 transition-all
                  transform hover:scale-105
                `}
              >
                <div className="flex items-center gap-3 mb-3">
                  <div className={`${layer.color} p-2 rounded-lg`}>
                    <Icon size={24} className="text-white" />
                  </div>
                  <h3 className="text-white font-semibold text-sm">{layer.name}</h3>
                </div>
                
                <div className="space-y-1">
                  {layer.components.map((component, idx) => (
                    <div key={idx} className="text-gray-300 text-xs bg-slate-800/50 px-2 py-1 rounded">
                      • {component}
                    </div>
                  ))}
                </div>
              </div>
            );
          })}
        </div>

        {/* Data Flow Diagram */}
        <div className="bg-slate-800/50 rounded-lg p-6 border border-slate-700 mb-8">
          <h3 className="text-white font-semibold mb-4 flex items-center gap-2">
            <GitBranch size={20} className="text-purple-400" />
            Data Flow Pipeline
          </h3>
          <div className="flex items-center justify-between flex-wrap gap-2">
            {['Ingest', 'Store', 'Process', 'ML/AI', 'Cortex', 'RAG', 'Serve', 'Analytics'].map((step, idx) => (
              <React.Fragment key={idx}>
                <div className="flex flex-col items-center">
                  <div className="bg-gradient-to-br from-blue-500 to-purple-500 text-white px-4 py-2 rounded-lg text-sm font-semibold shadow-lg">
                    {step}
                  </div>
                </div>
                {idx < 7 && (
                  <div className="text-gray-400 text-2xl">→</div>
                )}
              </React.Fragment>
            ))}
          </div>
        </div>

        {/* Key Features */}
        <div className="grid grid-cols-1 md:grid-cols-3 gap-4">
          <div className="bg-gradient-to-br from-blue-500/20 to-cyan-500/20 rounded-lg p-4 border border-blue-500/30">
            <Lock className="text-blue-400 mb-2" size={24} />
            <h4 className="text-white font-semibold mb-2">Security First</h4>
            <p className="text-gray-300 text-sm">Enterprise-grade encryption, RBAC, data masking, and compliance</p>
          </div>
          
          <div className="bg-gradient-to-br from-purple-500/20 to-pink-500/20 rounded-lg p-4 border border-purple-500/30">
            <Zap className="text-purple-400 mb-2" size={24} />
            <h4 className="text-white font-semibold mb-2">Performance</h4>
            <p className="text-gray-300 text-sm">Auto-scaling, parallel processing, and optimized query execution</p>
          </div>
          
          <div className="bg-gradient-to-br from-green-500/20 to-teal-500/20 rounded-lg p-4 border border-green-500/30">
            <Brain className="text-green-400 mb-2" size={24} />
            <h4 className="text-white font-semibold mb-2">Native AI</h4>
            <p className="text-gray-300 text-sm">Built-in LLMs, embeddings, RAG, and ML without external tools</p>
          </div>
        </div>

        {/* Use Cases */}
        <div className="mt-8 bg-slate-800/50 rounded-lg p-6 border border-slate-700">
          <h3 className="text-white font-semibold mb-4 flex items-center gap-2">
            <FileText size={20} className="text-yellow-400" />
            Common Use Cases
          </h3>
          <div className="grid grid-cols-1 md:grid-cols-2 gap-3">
            <div className="bg-slate-700/50 p-3 rounded">
              <span className="text-blue-400 font-semibold">• RAG Chatbots:</span>
              <span className="text-gray-300 text-sm"> Customer support, document Q&A</span>
            </div>
            <div className="bg-slate-700/50 p-3 rounded">
              <span className="text-green-400 font-semibold">• Predictive Analytics:</span>
              <span className="text-gray-300 text-sm"> Forecasting, churn prediction</span>
            </div>
            <div className="bg-slate-700/50 p-3 rounded">
              <span className="text-purple-400 font-semibold">• Sentiment Analysis:</span>
              <span className="text-gray-300 text-sm"> Review analysis, social monitoring</span>
            </div>
            <div className="bg-slate-700/50 p-3 rounded">
              <span className="text-pink-400 font-semibold">• Document Intelligence:</span>
              <span className="text-gray-300 text-sm"> Invoice processing, contract analysis</span>
            </div>
            <div className="bg-slate-700/50 p-3 rounded">
              <span className="text-yellow-400 font-semibold">• Recommendation Systems:</span>
              <span className="text-gray-300 text-sm"> Product recommendations, personalization</span>
            </div>
            <div className="bg-slate-700/50 p-3 rounded">
              <span className="text-cyan-400 font-semibold">• Anomaly Detection:</span>
              <span className="text-gray-300 text-sm"> Fraud detection, system monitoring</span>
            </div>
          </div>
        </div>

        {/* Footer */}
        <div className="mt-8 text-center text-gray-500 text-sm">
          <p>Click on any layer to highlight • All components run natively within Snowflake</p>
        </div>
      </div>
    </div>
  );
};

export default SnowflakeArchitecture;
